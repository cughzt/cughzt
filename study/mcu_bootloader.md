# QV_4382 Bootloader 移植与设计说明

> 目标平台：HK32F407RGT7（STM32F407 兼容，1MB Flash / 192KB SRAM + 64KB CCM，168MHz）
> 构建环境：Keil MDK（ARMCC V5.06），三个 target：`BL` / `APP` / `APP_DUAL`
> 相关源码：`src/bl_main.c`、`src/bl_boot.c`、`src/bl_flash.c`、`src/bl_crc.c`、
> `src/app_boot_status.c`、`src/qv_protocol.c`、`inc/bl_config.h`、`tools/make_package.cs`

---

## 0. 一句话概括

BL 常驻 `0x08000000`，上电后校验“镜像头 + APP 区 CRC”决定**跳 APP** 还是**停留升级**；
APP 通过国人协议 `0xC3` 命令把升级标志写进镜像头并复位，重启进 BL；BL 用同一串口协议
按“逻辑偏移”把「1KB 镜像头 + APP.bin」整包写入 Flash，校验通过后复位跳新 APP。

设计核心目标：**可远程串口升级** + **永不因为 APP 坏镜像/上电挂死而变砖**。

```
复位(0x08000000)
      │
      ▼
  ┌───────────────┐   看门狗连续复位达到上限 / 升级标志置位 / 镜像无效
  │  BL_Run()     │──────────────────────────────────────────┐
  │  查状态+校验   │                                            ▼
  └───────────────┘                                      ┌───────────┐
      │ 镜像有效 且 无升级请求                               │ 升级循环   │
      ▼                                                    │ 服务上位机 │
  跳 APP(0x08008000)                                       └───────────┘
      │                                                         │ 收齐+校验通过
      ▼                                                         ▼
  APP 运行 ──收到 0xC3/REQ──► 写升级标志 ─► 软复位 ─► 回到 BL       复位跳新 APP
```

---

## 1. Flash 物理布局

HK32F407（F407 同源）的 Flash **按扇区擦除**，且各扇区大小不等（这是设计最关键的约束之一）：

| 扇区 | 起始地址 | 大小 | 用途 |
|------|----------|------|------|
| S0 | `0x08000000` | 16KB | **Bootloader** |
| S1 | `0x08004000` | 16KB | **镜像头区**（只用前 1KB） |
| S2 | `0x08008000` | 16KB | APP 代码起始（向量表） |
| S3 | `0x0800C000` | 16KB | APP |
| S4 | `0x08010000` | 64KB | APP |
| S5..S11 | `0x08020000`… | 每 128KB ×7 | APP（到 `0x080FFFFF`） |

```c
// inc/bl_config.h
#define BL_FLASH_BASE          0x08000000U
#define BL_FLASH_END           0x08100000U   // 1MB
#define BL_IMAGE_HEADER_BASE   0x08004000U   // 镜像头，Sector1
#define BL_APP_BASE            0x08008000U   // APP 向量表/代码，Sector2
#define BL_APP_LIMIT           0x08100000U
#define BL_HEADER_REGION_SIZE  1024U         // 逻辑偏移“头/APP”分界
```

**为什么这样切分（设计权衡）**

- F407 最小擦除粒度是 **16KB**。BL 放在 S0 独占一个扇区，升级 APP 时**绝不触碰** BL 那个扇区 →
  升级过程就算掉电，BL 永远完好，仍可再次升级。这是「不变砖」的物理基础。
- 镜像头独占 S1。镜像头需要频繁“读-改-写”（升级标志、APP 状态字），而 Flash 只能**整扇区擦除**，
  所以给镜像头一个独立的 16KB 扇区，改一个 4 字节字时只需对 S1 做 16KB 读-改-写，
  **不连累 APP 扇区**。
- APP 从 S2 开始，容量 `0x080FFFFF - 0x08008000 + 1 = 0xF8000 = 992KB`。

> 知识点：**扇区大小不均**（S0~S3=16KB、S4=64KB、S5+=128KB）意味着擦除管理的地址算法不能简单
> “addr/size”，必须像 `bl_sector_info()` 那样分段判断（见第 10 节）。

---

## 2. 镜像头（image header）格式

升级包 = `1KB 镜像头 + APP.bin`。镜像头结构见 `bl_image_head_t`（`inc/bl_config.h`），
与打包工具 `tools/make_package.cs` **逐字节对齐**：

| 偏移 | 字段 | 含义 | 参与 header_crc？ |
|------|------|------|:---:|
| `0x000` | `upgrade_flag` | 运行期：`0x5555AAAA` 表示请求升级 | ❌ |
| `0x004` | `app_status` | 运行期：APP 存活/看门狗复位计数 | ❌ |
| `0x008` | `signature` | 固定 `0xAAAA5555` | ✅ |
| `0x00C` | `header_size` | 有效头字节数（`0x008` 起到 info 末尾） | ✅ |
| `0x010` | `header_crc` | `CRC32([0x008,0x008+header_size))`，计算时本字段置 0 | — |
| `0x014` | `image_size` | APP.bin 字节数 | ✅ |
| `0x018` | `image_crc` | APP.bin 的 CRC32 | ✅ |
| `0x01C`… | `info[]` | `version\0 build_time\0 project\0`，其后填 `0xFF` | ✅ |

```c
typedef struct {
    uint32_t upgrade_flag;   // 0x000 运行期，排除 header_crc
    uint32_t app_status;     // 0x004 运行期，排除 header_crc
    uint32_t signature;      // 0x008
    uint32_t header_size;    // 0x00C
    uint32_t header_crc;     // 0x010
    uint32_t image_size;     // 0x014
    uint32_t image_crc;      // 0x018
    char     info[BL_IMAGE_HEADER_SIZE - BL_IMAGE_INFO_OFFSET];
} bl_image_head_t;
typedef char bl_image_head_size_check[(sizeof(bl_image_head_t)==1024)?1:-1]; // 编译期断言
```

**关键设计：为什么 0x000/0x004 不参与 header_crc**

升级标志和 APP 状态字是**运行期会被改写**的。如果它们算进 header_crc，那么 APP 一确认启动、
BL 一清升级标志，header_crc 就“失效”了，下次启动校验直接失败 → 变砖。
所以：
- 头 CRC 范围是 `[0x008, 0x008+header_size)`，**跳过** `0x000~0x007` 两个运行期字；
- 计算时把 `header_crc` 字段本身当作 0（自引用问题）；
- `header_size` 只覆盖到 info 结尾；`0x01C` 之后擦除区（全 `0xFF`）不计入。

`BL_IMAGE_HEADER_MIN_SIZE / MAX_SIZE` 用来防越界：header_size 必须落在 `[23, 1016]`。

> 编译期断言 `bl_image_head_size_check` 是个小技巧：若结构体尺寸不等于 1024，
> 数组长度为 -1，编译直接报错，强制头布局与 1KB 约定一致。

---

## 3. 升级包与打包工具 make_package

构建时 Keil 的 **After Build** 调 `tools/make_package.bat <axf>`，再调 `make_package.exe`。
工具从 `..\inc\main.h` 提取 `SOFT_VERSION` / `PROJECT_NAME`，由 `.axf` 推导产物：

```
<name>.bin          升级包（1024B 头 + APP 镜像），串口升级用
<name>.hdr          镜像头（本地保留）
<name>.json         包头信息（版本/CRC，本地保留）
<name>_flash.hex    SWD 直烧用：头@0x08004000 + APP@0x08008000，中间空洞不写
```

**工具做的事**（`make_package.cs::Run`）：

1. `fromelf --bin` 已先产出 `<axf>.bin`（实际 APP 镜像）。
2. 取 `.axf` 修改时间当 `build_time`，格式对齐 `__DATE__`：`Dec  2 2026 17:41:51`。
3. 组 info 块：`version\0 build_time\0 project\0`。
4. 算 `image_crc = zlibCrc32(bin)`。
5. 建 1KB 头，先全填 `0xFF`，再写 signature/header_size/image_size/image_crc/info；
   `header_crc` 先置 0 算完再写回 → 与 BL 的 `bl_header_crc_calc()` 结果**完全一致**。
6. 生成 `_flash.hex`：Intel HEX，两段——头写 `0x08004000`、APP 写 `0x08008000`，
   中间空洞（`0x08004400~0x08007FFF`）不写，按 `04` 扩展线性地址记录切段。

> 知识点：
> - **运行时字在包里是 0xFF**（因为整头先填 0xFF 且不写 0x000/0x004）→ 烧进去后
>   `upgrade_flag=0xFFFFFFFF≠0x5555AAAA`，上电不会误进升级模式。
> - `_flash.hex` 让 BL 与镜像“一次 SWD 全部就位”：烧完断电重启也能被 BL 校验通过并跳 APP。
> - `.bat` 必须**纯 ASCII**（本工程约束），中文注释只放 `.cs`/`.h` 里。

---

## 4. 启动流程 BL_Run（决策逻辑）

`bl_main.c:main()` → `USART3_Init()` → `QV_Tick_Init()` → `BL_Run()`。
`BL_Run()`（`bl_boot.c`）按顺序决策：

```
1. bl_iwdg_start()                      // 先开狗，后续任何 hang 都会被复位
2. failed_boots = bl_boot_status_update()   // 统计连续看门狗复位
   no_fallback = (failed_boots >= 4)
3. 若 *(0x08004000)==0x5555AAAA:        // APP 请求升级
       clear flag（读改写，保留其余头内容；no_fallback 时不重复擦）
       force_upgrade = 1
4. bl_check_image()                      // 签名/头CRC/大小/APP CRC 全量校验
5. GH_Init()                             // 串口协议解析器
6. 复位会话状态（写指针/started/reboot/idle tick）
7. if (镜像无效 || force_upgrade || no_fallback)
        bl_upgrade_loop(no_fallback)     // 停留升级，不返回
   跳 APP：
       bl_jump_to_app()                  // 向量表有效则跳，不返回
       // 只有向量表不可用时才会返回 → 兜底停留升级，避免变砖
       bl_upgrade_loop(0)
```

**为什么要先开看门狗**：如果 APP 是“上电即挂死”的坏镜像，BL 跳过去后 APP 死循环也不喂狗，
IWDG 4s 后复位；连续 4 次后 `no_fallback=1`，BL 强制停留升级模式，等上位机重刷。
这就是「上电即挂死也能救回来」的闭环。

---

## 5. 镜像校验 bl_check_image

逐项 fail-fast，任一项失败记 `g_bl_error_reason` 并返回（`g_bl_image_valid=0`）：

```
signature == 0xAAAA5555 ?
header_size ∈ [MIN,MAX] ?            // MIN=0x17(23), MAX=0x3F8(1016)
header_crc == bl_header_crc_calc(header_size) ?
image_size ∈ (0, APP_LIMIT-APP_BASE] ?
APP_BASE + image_size <= APP_LIMIT ? // 防地址溢出越界
image_crc == BL_Crc32(APP_BASE, image_size) ?
→ valid
```

`bl_header_crc_calc()` 的覆盖顺序（与打包工具一致）：

```c
crc  = Crc32Update(0xFFFFFFFF, &hdr[0x08], 0x10-0x08);  // signature + header_size
crc  = Crc32Update(crc, zero[4], 4);                    // header_crc 字段按 0
crc  = Crc32Update(crc, &hdr[0x14], size-(0x14-0x08));  // image_size..info
return crc ^ 0xFFFFFFFF;
```

错误码（`bl_config.h`）：`-1 CRC`、`-2 签名`、`-3 末尾越界`、`-4 大小`、`-5 头CRC`、`-6 头大小`。

> 知识点：**两级 CRC、fail-fast**。先校验“头自身的完整性”（header_crc），确认头里的
> `image_size`/`image_crc` 可信，再花大代价算整个 APP 区 CRC——避免用被破坏的头去读超长区间。

---

## 6. 跳转到 APP（bl_jump_to_app）

跳转前对向量表做 **健壮性校验**，然后干净地移交控制权：

```c
sp = vector[0];  pc = vector[1];

// SP 必须在 SRAM1[0x20000000,0x20030000] 或 CCM[0x10000000,0x10010000]，且 4 字节对齐
// PC 必须在 [0x08008000,0x08100000)，且最低位=1（Thumb）
if (SP 不在合法 RAM || SP 非 4 对齐) return 0;   // 不跳，避免跳进乱码
if (PC 不在 APP 区   || PC 最低位==0) return 0;

bl_iwdg_start();         // 跨跳转维持看门狗，覆盖 APP 启动阶段挂死
USART3_DeInit();         // 关 BL 的串口中断，切换 VTOR 后不误入 BL ISR
SysTick->CTRL=LOAD=VAL=0;// 关掉 BL 的 1ms 节拍
SCB->VTOR = BL_APP_BASE; // 0x08008000，APP 自己的中断向量表
__set_MSP(sp);           // 手动设置主栈指针
((void(*)(void))pc)();   // 跳到 APP 的 Reset_Handler
```

**移植最易踩的坑（知识点）**

1. **向量表重定位（VTOR）**：硬件复位永远从 `0x08000000` 取向量（=BL）。APP 镜像的向量表在
   `0x08008000`，必须把 `SCB->VTOR` 改成 `0x08008000`，否则 APP 里任何中断都会跳到 BL 的中断向量，
   行为错乱。APP 的 `main.c` 开头也有一句 `SCB->VTOR = BL_APP_BASE;`（双保险）。
2. **中断必须清干净再跳**：BL 里开了 USART3 接收中断和 SysTick。跳转前 `USART3_DeInit()` + 清 SysTick，
   否则 NVIC 里残留的挂起中断会在 VTOR 切换的瞬间跑进旧向量。
3. **MSP 手动加载**：`__set_MSP(sp)` 后用函数指针调 PC。`sp` 是 APP 向量表第 0 个字（APP 的初始栈顶），
   `pc` 是第 1 个字（`Reset_Handler`，Thumb 地址最低位为 1）。
4. **SP/PC 合法性**：坏镜像往向量表里写了 0xFFFFFFFF 或乱值，直接跳会 HardFault/跑飞；
   校验 RAM 范围 + Thumb 位能挡住绝大多数坏向量，让 BL 退回升级循环。
5. **看门狗跨镜像**：IWDG 一旦使能**无法软件关闭**（只能复位）。所以 BL 开狗后，APP 必须继续喂狗，
   否则 4s 就被复位。APP 主循环里 `IWDG_ReloadCounter()` 就是为此。BL 在跳转前再 `bl_iwdg_start()`
   保证 APP 启动阶段也有狗。

---

> 上面“跳转三件套”、VTOR、Thumb 位、SP/PC 校验、看门狗跨镜像的**底层原理**（向量表排布、MSP 装载、
> NVIC 状态残留、Flash 擦写与取指冲突等）在 **[附录 A](#附录-a中断向量表--栈--中断-深度详解cortex-m4)** 里逐条展开。

## 7. 升级会话协议（0xC3）

帧层是“国人标准模块通信协议”（`gh_proto.h`）：`4E | TYPE VER DEVICE MADDR COMM FLAG |
ADDR_L ADDR_H | LEN | CONTENT[N] | CRC_L CRC_H | 4E`，CRC-16/CCITT，`4E/5E` 转义。

升级用 `COMM=0xC3`（`GH_COMM_UPGRADE`），按 `ADDR` 区分：

| ADDR | 含义 | 处理 |
|------|------|------|
| `0x0001` `GH_REG_APP` | 升级 APP，`CONTENT[0]=op` | 见下 |
| `0x0003` `GH_REG_MODE` | 查模式/版本 | 应答 `GH_MODE_BL(0x00)` + 镜像头 info |
| `0x0002` `GH_REG_BL` | 升级 BL | 本期不支持，回 `GH_ERR_CMD` |

`GH_REG_APP` 的 `op`（`CONTENT[0]`）：

| op | 名称 | 动作 |
|----|------|------|
| `0x00` | `REQ` | 写指针归零、`started=0`，回 ACK |
| `0x01` | `DATA` | `CONTENT[1..]` 通过 `bl_write_block()` 顺序写入，**每帧应答** |
| `0x02` | `END` | `bl_check_image()`；通过→回 `{00,00}` 并置 `reboot_request`；失败→回 `{00, errcode}` 并复位写指针（允许整包重发）|

**升级时序（上位机视角）**

```
主机 →BL: C3 0001 [00]                        请求
BL  →主机: C3 0001 ACK
循环:
主机 →BL: C3 0001 [01 d0 d1 ... dN]           数据块(≤241 字节)
BL  →主机: C3 0001 ACK                        (写失败回 0x07)
主机 →BL: C3 0001 [02]                        结束
BL  →主机: C3 0001 [00 00]                    校验通过
BL  复位 → 新 APP 启动
```

- 单帧 CONTENT 上限 242，去掉 op 1 字节 → 每帧数据 ≤241 字节。
- `GH_CONTENT_MAX=242`、`GH_CTRL_LEN=6`、`GH_OVERHEAD=13`（STX1+CTRL6+ADDR2+LEN1+CRC2+EOI1）。

> 知识点：**逐帧应答 + 结束帧总校验**。逐帧 ACK 让上位机可停等重传（丢帧就重发该块）；
> 结束帧做全局 CRC，兜住“每帧都对但拼起来错”的情况（例如顺序错/漏帧）。
> 失败时把写指针复位到 0 重新整包发，实现简单、鲁棒。

---

## 8. 逻辑偏移 → 物理地址映射（bl_write_block）

上位机只管“从镜像起点按顺序发字节”，BL 用**逻辑偏移** `g_bl_logic_off` 统一寻址：

```
逻辑 [0, 1024)     → 物理 0x08004000 + off      （镜像头区）
逻辑 [1024, …)     → 物理 0x08008000 + (off-1024)（APP 区）
```

`bl_write_block()` 逐段写，**跨 1KB 边界自动拆分**（一帧数据可能前半截进头区、后半截进 APP 区），
底层调 `BL_Flash_WriteSeq()`。越界直接返回 0（该帧回错）。

> 知识点：**用逻辑偏移解耦上位机与物理布局**。上位机不需要知道“头在 0x08004000、代码在 0x08008000”
> 这些扇区细节，只按 `make_package.exe` 产出的 `同名.bin` 顺序发即可；布局调整只改 BL。

---

## 9. 防变砖 / 自恢复机制

这是 BL 设计里最需要“想周全”的部分，由三块协同：

### 9.1 看门狗（IWDG）

```c
// LSI≈32kHz/64 = 500Hz，reload=2000 → 超时 4s
IWDG_SetPrescaler(IWDG_Prescaler_64);
IWDG_SetReload(2000);
```

> 知识点：IWDG 用**独立 LSI**，不依赖主时钟，主程序跑飞/时钟挂了也能复位；但一旦使能
> **不能被软件关闭**，只能靠复位。所以 BL/APP 都必须喂狗。

### 9.2 连续复位计数（app_status 字，`0x08004004`）

编码（`app_boot_status.c` + `bl_boot.c::bl_boot_status_update`）：

```
bit0     = 0 已确认正常 / 1 判定死亡
bits1..4 = 连续看门狗复位计数（最多 4），每发生一次 IWDG 复位清掉一位
```

- 擦除后 Flash=0xFFFF_FFFF → bits1..4 全 1 → count=0。
- 每次 **IWDG 复位且非上电复位**：清掉下一位并 count++；达到 4 → 置 bit0（死亡标记）。
- 到达上限后 `no_fallback=1`，**禁止回跳 APP**，强制停在升级模式。
- 只有“成功升级、擦除镜像头”后才清零这套状态。

> 知识点：利用“Flash 擦除态全 1、只能 1→0 编程”的特性，把复位计数**编码成逐位清零**，
> 避免每次计数都要擦扇区。判断复位来源用 `RCC_GetFlagStatus(RCC_FLAG_IWDGRST)` +
> `RCC_FLAG_PORRST`（区分看门狗复位 vs 上电复位），读完 `RCC_ClearFlag()` 清标志。

### 9.3 APP 启动确认（`app_boot_status.c`）

APP 主循环跑满 `APP_CONFIRM_DELAY_MS=8000ms`（≈2 个狗周期）后向 BL 确认，把
`app_status` 改写成 `0xFFFFFFFE`（bit0=0、bits1..4 全 1）：

- 快路径：若 bits1..4 已全 1，**只编程低半字**把 `0xFFFF→0xFFFE`（清 bit0），无需擦除（`FLASH_ProgramHalfWord`）。
- 慢路径：计数位里有 0 → 对 S1 做 16KB 读-改-写整字改 `0xFFFFFFFE`。
- 失败重试 `APP_CONFIRM_RETRY_MAX=5` 次后本上电放弃。

> 含义：APP 只要稳定跑满 8s 就算“活着”，清零看门狗复位计数。如果 APP 反复在 8s 内挂死，
> 计数累积到 4，BL 判定其死亡，下次上电强制升级。

---

## 10. Flash 驱动（bl_flash.c）

### 10.1 扇区定位

```c
static void bl_sector_info(uint32_t addr, uint32_t *start, uint32_t *size, uint16_t *secnum)
{
    off = addr - 0x08000000;
    if (off < 0x10000)   { idx=off>>14;  n=idx;      start=BASE+(idx<<14); size=0x4000;  } // S0..3 16KB
    else if (off<0x20000){ n=4;          start=0x08010000;               size=0x10000; } // S4 64KB
    else                 { idx=(off-0x20000)>>17; n=5+idx; start=0x08020000+(idx<<17); size=0x20000; } // S5+ 128KB
    *secnum = n * 8;     // StdPeriph FLASH_Sector_n 常量 = n*8
}
```

> 知识点：F407 的 `FLASH_Sector_0/1/2/...` 宏值正好是 `扇区号×8`（这是 FLASH_CR 里 SNB 位域偏移），
> 所以这里用 `n*8` 反推 `FLASH_EraseSector(secnum)` 的参数。扇区大小不均，必须分段。

### 10.2 顺序写 `BL_Flash_WriteSeq`

- 进入**每个新扇区边界**时先擦该扇区，再半字（16-bit）编程；
- 奇数长度尾字节补 `0xFF` 凑成一个半字；
- 全程 Unlock/Lock 包住。

### 10.3 镜像头读-改-写 `BL_Flash_WriteHeaderWord`

镜像头只有 1KB，但它独占 16KB 的 S1 —— 改一个 4 字节字必须**擦整扇区再写回**，所以：

```
memcpy(S1 全 16KB → s_hdr_buf) → 改目标4字节 → 擦 S1 → 回写非 0xFFFFFFFF 的字 → memcmp 校验
```

- 擦写期间**关中断**（保存/恢复 PRIMASK）：因为代码就在同一片 Flash 上跑，
  擦写时取指/中断向量取数会被 stall，开着 ISR 可能跑飞。
- 回写时跳过 `0xFFFFFFFF`（已擦除态），少写点。
- `s_hdr_buf[0x4000]` 是 16KB 静态缓冲（**无堆分配**，符合本工程约束）。

### 10.4 清升级标志 `BL_Flash_ClearFlag`

对 `0x08004000` 写回 `0xFFFFFFFF`。注意 Flash 只能 1→0，置回全 1 必须靠“擦除 + 回写”，
所以底层仍走 `BL_Flash_WriteHeaderWord`（读-改-写整扇区）。

> 知识点：**Flash 写入是“与”语义（只能把 1 写成 0）**。任何“把某位改回 1”都得擦除。
> 这也是为什么升级标志/状态字的更新统一走“读整扇区→改→擦→回写”这条路径。

---

## 11. CRC-32 校验（bl_crc.c）

标准 zlib CRC-32：多项式 `0xEDB88320`（反射），`init=0xFFFFFFFF`，`xorout=0xFFFFFFFF`。

```c
crc ^= byte;
for(8) crc = (crc&1) ? (crc>>1)^0xEDB88320 : (crc>>1);
// 自检：BL_Crc32("123456789",9) == 0xCBF43926
```

分块更新 `BL_Crc32Update` 用于头 CRC 的分段计算（头/零字段/尾三块拼起来）。

> 知识点：**两种 CRC 别搞混**——帧校验是 **CRC-16/CCITT**（`gh_proto`，poly 0x1021，速度快、仅传输出错检测）；
> 镜像校验是 **CRC-32**（碰撞概率低，适合大块数据完整性）。两者互不替代。
> 自检向量 `0xCBF43926` 是 CRC-32 的黄金样例，编译后跑一次即可确认实现正确。

---

## 12. APP 侧“请求升级”入口（qv_protocol.c）

APP 收到 `C3 / 0001 / op=REQ` 时：

```c
BL_Flash_WriteHeaderWord(0x08004000, 0x5555AAAA);  // 写升级标志(整S1读改写)
GH_SendAck(...);                                    // 先应答
qv_delay_ms(50);                                    // 等串口把应答发完
NVIC_SystemReset();                                 // 软复位 → 进 BL 升级
```

> 知识点：**先应答再复位**。若先复位，最后一条 ACK 可能还没从移位寄存器发出去，
> 上位机会以为丢包。延时 50ms 确保应答完整送出。`BL_FLASH` 驱动在 APP 里也参与编译
> （`bl_flash.c` 未被排除），所以 APP 能直接复用同一套头改写逻辑。

---

## 13. 移植清单（把 BL 挪到新板/新工程的要点）

按依赖顺序检查：

1. **启动文件与时钟**：`startup_hk32f4xx.s` 在进 `main` 前调 `SystemInit()`（HSE+PLL→168MHz）。
   BL/APP 共用，BL 起来时 PLL 必须已稳定（串口/Flash 时序都依赖系统时钟）。
2. **串口 + 1ms 节拍**：`USART3_Init()`（含接收中断/环形缓冲）、`QV_Tick_Init()`（SysTick 1ms）。
   BL 与 APP 共用同一套 `usart_bsp.c` / `gh_proto.c`。
3. **向量表基址**：BL target 的 ROM 从 `0x08000000`；APP/APP_DUAL 从 `0x08008000`。
   在 Keil 里由 **IROM1 Start/Size** 和（等价地）scatter 文件 `LR_IROM1/ER_IROM1` 决定。
4. **VTOR**：APP 入口 `SCB->VTOR=0x08008000`；BL 入口 `SCB->VTOR=0x08000000`（复位默认，可省）。
5. **跳转三件套**：关 USART 中断、清 SysTick、`__set_MSP`+函数指针跳 PC（见第 6 节）。
6. **IWDG 持续喂狗**：BL `bl_upgrade_loop` 与 APP 主循环都要 `IWDG_ReloadCounter()`。
7. **文件裁剪**（Keil `IncludeInBuild=0`）——**保证 BL 塞进 16KB 的 Sector0**：
   - BL **排除**：`main.c`、`adf4382_app.c`、`qv_protocol.c`、`app_boot_status.c`，
     以及所有用不到的 StdPeriph（adc/aes/can/crc/dac/dbgmcu/dcmi/dma/eth/exti/fsmc/hash/i2c/pwr/
     qspi/rtc/sdio/spi/syscfg/tim/trng/wwdg）和 no_os 驱动（spi/delay/util/print_log、adf4382）。
   - BL **保留**：`bl_main.c`、`bl_boot.c`、`bl_crc.c`、`bl_flash.c`、`usart_bsp.c`、
     `hk32f4xx_it.c`、`gh_proto.c`、`system_hk32f4xx.c` + 精简库（flash/gpio/usart/rcc/iwdg/misc）。
   - APP/APP_DUAL **排除**：`bl_main.c`、`bl_boot.c`、`bl_crc.c`（但保留 `bl_flash.c`、
     `app_boot_status.c`，因为 APP 要写升级标志/做启动确认）。
8. **Flash 地址常量**：`inc/bl_config.h` 中 `BL_APP_BASE` / 镜像头地址若改动，需同步
   `tools/make_package.cs` 的 `OffHdrFlashBase/OffAppFlashBase` 与 Keil 的 IROM1。

---

## 14. Keil 工程结构（三个 target）

| Target | ROM 起始/大小 | 输出目录/名 | 关键宏 | After-build |
|--------|---------------|-------------|--------|-------------|
| `BL`     | `0x08000000` / `0x4000` (16KB) | `Objects_BL\` / `qv_pll_bl`  | — | 仅 `fromelf --bin` |
| `APP`    | `0x08008000` / `0xF8000`       | `Objects\` / `qv_pll`        | — | `fromelf --bin` + `make_package.bat !L` |
| `APP_DUAL` | `0x08008000` / `0xF8000`     | `Objects_dual\` / `qv_pll_dual` | `QV_DUAL_BAND` | 同上 |

- 三个 target 共用大部分源文件，靠 **`IncludeInBuild=0`** 与 **target 级宏** 区分。
- `APP_DUAL` 用独立输出目录 `Objects_dual\`，避免与 `APP` 的 `.o`/中间文件互相覆盖。
- BL **不打包**：它的链接产物 `qv_pll_bl.axf` 直接烧 `0x08000000`（一次性）。

**关键 target 宏（`Cads/Define`）**

- `QV_DUAL_BAND`：`APP_DUAL` 定义 → `adf4382_app.h` 里 PLL1=4.43GHz、PLL2=16GHz，且 `main.c`
  多了 PLL2 的初始化分支；`APP` 不定义 → 只 PLL1=6.7GHz。
- 这是“一套代码、多套硬件配置”的标准做法：**用宏在编译期分叉，而非运行期判断**，
  省 Flash/RAM，且逻辑清晰。

---

## 15. 构建与烧录

### 构建（Keil CLI）

```bat
:: BL
UV4.exe -b qv_pll.uvprojx -t BL       -j0 -o build_bl.log       → Objects_BL\qv_pll_bl.axf
:: APP
UV4.exe -b qv_pll.uvprojx -t APP      -j0 -o build_app.log      → qv_pll_flash.hex
:: APP_DUAL
UV4.exe -b qv_pll.uvprojx -t APP_DUAL -j0 -o build_dual.log     → qv_pll_dual_flash.hex
```

退出码：`0`=无错无警、`1`=有告警、`2`=有错。

### 烧录

- **首次**：SWD 烧 `qv_pll_bl.axf`（→ `0x08000000`）**一次**；
  再烧 `Objects\qv_pll_flash.hex`（头@`0x08004000` + APP@`0x08008000`）。
- **日常**：走串口 `0xC3` 升级（APP 收 REQ → 复位进 BL → 数据 → END → 新 APP 跑起来）。
- ST-Link 连不上时用 `-c SWD HOTPLUG`（本板无 NRST，`-c SWD UR` 会报 “No target connected”）。
- 工具脚本：`tools\flash_stlink.bat [hex]`（默认烧 `Objects\qv_pll_flash.hex`）。

```bat
ST-LINK_CLI.exe -c SWD HOTPLUG -P <hex> -V after_programming -Rst -Run
```

---

## 16. 关键知识点速查表

| 主题 | 要点 |
|------|------|
| Flash 只能 1→0 | 任何“恢复为 1”必须整扇区擦除；改 1 个字也要擦整扇区 |
| 扇区不均 | S0~3=16KB、S4=64KB、S5+=128KB，地址→扇区必须分段算 |
| 镜像头独立扇区 | 频繁改写的运行期字独占 S1，不连累 APP |
| 运行期字不入 CRC | `0x000/0x004` 排除在 header_crc 外，否则一改写就校验失败 |
| 两级校验 | 先 header_crc 保证头可信，再算 APP 全局 CRC |
| 逻辑偏移 | 上位机按顺序发，BL 映射到头区/APP 区，跨 1KB 自动拆 |
| VTOR | APP 必须重定位向量表到 `0x08008000` |
| 跳转三件套 | 关 USART 中断 + 清 SysTick + `__set_MSP`/函数指针 |
| Thumb 位 | PC 最低位=1 才是 Thumb 指令；跳转前校验 |
| IWDG | 独立 LSI、不可软件关闭、跨镜像持续喂狗 |
| 复位分类 | `IWDGRST` vs `PORRST` 区分看门狗复位与上电 |
| 复位计数编码 | 用擦除态全 1、逐位清零来计数，免频繁擦扇区 |
| 关中断读改写 | 擦写 Flash 时指令取指受阻，必须 `__disable_irq` 保护 |
| CRC-16 vs CRC-32 | 帧用 CRC-16/CCITT（快），镜像用 CRC-32（强） |
| 逐帧 ACK | 停等重传，丢帧可重发，结束帧再总校验 |
| 纯 ASCII .bat | 中文只放 .cs/.h，.bat 保持 ASCII 防乱码 |
| 无堆分配 | 16KB 读改写缓冲用静态数组，符合 MCU 约束 |

---

## 17. 已知限制 / 后续可做

- **BL 自身不支持在线升级**（`0x0002` 本期不做）。如需升级 BL，要另设常驻 boot / 双 BL / ROM 引导，
  否则升级 BL 过程掉电会变砖。
- **无断点续传**：END 失败即整包重发，简单但不省流量。可在头里带 `image_size` 做分段校验以支持续传。
- **单备份 APP**：擦写新 APP 时旧 APP 已被覆盖，升级失败会丢旧镜像——靠“BL 不死 + 重刷”兜底；
  若要“升级失败自动回滚旧 APP”，需要 A/B 双分区（每份 ≥ 半个 Flash，需更大 Flash 或压缩）。
- **升级标志与镜像写入共用 S1**：极端情况（正在写镜像头/擦 S1 时掉电）会导致头损坏，
  BL 会判无效并停留升级——可再刷，**不会变砖**，但需要重新整包发。

---

## 附录 A：中断向量表 / 栈 / 中断 深度详解（Cortex-M4）

> 这一节把 BL↔APP 交接里最底层、最容易出错的三件事讲透：**向量表怎么排布与重定位**、
> **栈指针从哪来又怎么手工装载**、**中断为什么要在跳转前关干净**，
> 以及 Flash 擦写与中断/取指之间的冲突。

### A.1 复位瞬间，硬件到底做了什么

上电或复位后，Cortex-M4 处于 **Thread 模式 / 特权级 / 使用 MSP**。内核在复位序列里做两件事：

1. 从「向量表第 0 个字」读 **初始 MSP**（主栈顶）→ 装入 SP；
2. 从「第 1 个字」读 **复位入口地址** → 清掉最低位(Thumb 位)后装入 PC，开始执行 `Reset_Handler`。

复位那一刻 VTOR 默认是 `0x00000000`，而 STM32/HK32 的地址 `0x00000000` 会按 **BOOT 引脚**做
**存储器别名**：BOOT0 走主 Flash 时，`0x00000000` 别名到 `0x08000000`。所以复位实际是从
Flash 起始处取向量。由此得到一个硬约束：

> **镜像最前面的 8 字节必须恰好是 `{__initial_sp, Reset_Handler}`。**

这正是启动文件里 `__Vectors` 的定义：

```asm
                AREA    RESET, DATA, READONLY
__Vectors       DCD     __initial_sp      ; 第 0 字 = 初始 MSP
                DCD     Reset_Handler     ; 第 1 字 = 复位入口
                DCD     NMI_Handler       ; 系统异常 …
                DCD     HardFault_Handler
                ...
                DCD     USART3_IRQHandler ; 外设中断 …
```

`Reset_Handler` 随后依次：`SystemInit()`（配 HSE+PLL→168MHz）→ `__main`（C 库 scatter-load：
把 `.data` 从 Flash 拷到 RAM、把 `.bss` 清零）→ `main()`。

> 知识点：scatter 文件里的 `*.o (RESET, +First)` 强制把 `RESET` 段（向量表）放在镜像最前，
> 才能保证第 0/1 字是 SP/Reset。**两个镜像各自有一套 `__Vectors`**：BL 链接在 `0x08000000`、
> APP 链接在 `0x08008000`；同一份 `startup_hk32f4xx.s` 编译两次，表里每个 handler 地址都随链接基址而不同。

### A.2 向量表的结构与条目

- 每项 **4 字节**，存的是 handler 的**地址**（不是指令）。前 16 项是系统异常，之后是外设 IRQ：

  | 表项 index | 异常号 | 名称 |
  |---:|---:|---|
  | 0 | — | 初始 MSP（不是向量，是栈顶值） |
  | 1 | 1 | Reset |
  | 2 | 2 | NMI |
  | 3 | 3 | HardFault |
  | 4 | 4 | MemManage |
  | 5 | 5 | BusFault |
  | 6 | 6 | UsageFault |
  | 7–10 | — | 保留 |
  | 11 | 11 | SVCall |
  | 12 | 12 | DebugMon |
  | 13 | — | 保留 |
  | 14 | 14 | PendSV |
  | 15 | 15 | SysTick |
  | 16… | 16… | IRQ0（WWDG）… IRQ82 |

- F407 有 82 个外设中断 → 表共 `16 + 82 = 98` 项 = **392 字节**。
- **Thumb 位**：Cortex-M 只跑 Thumb，规定向量里地址的**最低位(bit0)=1**；异常进入时内核自动把
  bit0 清掉再用。编译器给 `Reset_Handler` 等符号的地址本身 bit0=1。我们手跳 APP 前检查
  `pc & 1`，就是在验证 PC 是合法 Thumb 函数地址。

### A.3 VTOR：向量表基址寄存器与重定位

- `SCB->VTOR` 决定「发生异常时去哪里查 handler」：`handler = *(VTOR + 4 × 异常号)`。
- 复位值 `VTOR = 0x00000000`（借 0x0→Flash 别名，复位向量正确）。
- **BL**：显式写 `VTOR = 0x08000000`（`bl_main.c`），不依赖别名，更清晰。
- **APP**：必须写 `VTOR = 0x08008000`（`main.c` 开头）。否则 APP 里任何中断都会按
  `0x08000000`（BL 的表）去查 → 跳到 **BL 的** handler（地址在 `0x0800xxxx`）→ 逻辑错乱/跑飞。
- **对齐要求**：VTOR 必须按「向量表字节数向上取 2 的幂」对齐（ARMv7-M 最小 128B）。
  本芯片 98 项 → 512B 对齐；`0x08008000` 天然满足。
- 改完 VTOR 建议加屏障：`__DSB(); __ISB();` —— DSB 确保写入真正落地，ISB 冲刷流水线，
  让后续的取指/异常都按新表，避免用到旧值。

```c
SCB->VTOR = BL_APP_BASE;   // 0x08008000
__DSB();
__ISB();
```

### A.4 栈（MSP / PSP）与“手工装载 MSP”

- Cortex-M 有双栈：**MSP**（主栈，Handler 模式固定用）与 **PSP**（进程栈，可选）。
  本工程无 RTOS，**全程用 MSP**。
- 初始 MSP = 向量表第 0 字 = `__initial_sp`。启动文件开辟 `Stack_Size = 0x800`（2KB）的
  `STACK` 区（`NOINIT`，不初始化），`__initial_sp` 指向它**高地址端**；栈向低地址生长。
  栈必须落在 RAM，不能压到 `.data/.bss`（链接器把它排在 `RW_IRAM1` 顶端），
  实测 `__initial_sp` 落在 `[0x20000000, 0x20030000)`（SRAM1）。
- **为什么手工跳转必须 `__set_MSP(sp)`**：硬件复位会自动用第 0 字装载 MSP，但我们是**软件跳 PC**，
  硬件不会替我们做这件事。所以必须手动把 **APP 向量表第 0 字**写进 MSP，才能“像复位一样”
  让 APP 用自己的栈顶启动：

  ```c
  uint32_t sp = ((const uint32_t *)BL_APP_BASE)[0];  // APP 的初始栈顶
  uint32_t pc = ((const uint32_t *)BL_APP_BASE)[1];  // APP 的 Reset_Handler
  __set_MSP(sp);
  ((void (*)(void))pc)();
  ```

- **为什么要校验 SP**：坏镜像往向量表里写了 `0xFFFFFFFF` 或 Flash 地址，第一次压栈就会
  BusFault/HardFault。故要求 `SP ∈ SRAM1 或 CCM`，且 **4 字节对齐**（ARM 要求 SP 低 2 位=0）。
- **CCM（`0x10000000`，64KB）** 与 SRAM 物理独立、CPU 可零等待访问，**不挂 DMA**：
  可以当栈，但 DMA 缓冲不能放这里。所以 SP 合法性同时接受 SRAM1 与 CCM 两个范围。
- **RAM 不需要清**：APP 的 C 运行时会自己 scatter-load（拷 `.data`、清 `.bss`），BL 残留的全局量
  不影响 APP；残留的栈内容是“脏的”，但栈一入栈就被覆盖，无碍。

### A.5 中断 / NVIC 状态会“跨跳转残留”（关键坑）

我们的跳转是**软件跳 PC，不是真复位**：内核寄存器、**NVIC**、**SysTick** 的状态都**不会**自动复位。

- `NVIC->ISER`（各 IRQ 的使能位）仍是 BL 打开时的样子；
- `NVIC->ISPR`（挂起位）可能还有残留；
- **SysTick 仍在按 BL 的装载值计数、在发中断**。

后果：若不清就跳，APP 还没来得及 `SCB->VTOR=APP基址`，只要有个**已使能的中断**被触发，
内核会用**旧表(BL)**去查 handler → 跑进 BL 的处理函数（地址在 `0x0800xxxx`），轻则逻辑乱，
重则对外设乱操作。所以 BL 跳转前有“三件套”：

1. `USART3_DeInit()`：关 USART3 的 RX 中断及其 NVIC 使能/挂起，避免串口 ISR 闯进来；
2. `SysTick->CTRL = LOAD = VAL = 0`：停 1ms 节拍，防止它在新 VTOR 生效前闹事；
3. 设 `VTOR = 0x08008000`，再 `__set_MSP` + 跳 PC。

APP 侧的头文件/初始化再重新建立：`SCB->VTOR=APP基址` → `USART3_Init()` → `QV_Tick_Init()`（重配 SysTick）
→ 之后才使能中断。**“谁初始化谁收尾”，BL 关掉的，APP 重新开**，交接才干净。

> 更稳妥的做法还可 `NVIC_DisableIRQ()` / 写 `NVIC->ICPR` 清掉所有 BL 用过的中断；本工程只用到
> USART3 与 SysTick，上述清理已足够。

### A.6 为什么 Flash 擦写期间必须关中断（F4 关键特性）

- 本芯片**单 bank 就地执行（XIP）**：代码在 Flash 上，**取指也走 Flash**。
- 擦除/编程期间 Flash 控制器忙，**对同一 bank 的任何读（包括取指、取向量）都会被 stall**，
  直到该操作完成。
- 若此时来中断：内核要取 ISR 代码 → 也在忙的 Flash 上 → 卡住；更糟的是 ISR 里若再碰 Flash，
  会与正在进行的擦写冲突，导致错误。
- 所以 `BL_Flash_WriteHeaderWord` 用 `PRIMASK` 把中断**全域关掉**再擦写：

  ```c
  primask = __get_PRIMASK();
  __disable_irq();          // 关全局中断
  ... FLASH_EraseSector / FLASH_ProgramWord ...
  __set_PRIMASK(primask);   // 原样恢复调用者之前的中断屏蔽状态
  ```

  用**保存/恢复**而非直接 `__enable_irq()`，是为了不破坏调用者原本可能已关中断的上下文（可重入安全）。

> 主线程本身在擦除期间也会被 stall（它在等 Flash），这是允许的：擦除在硬件里**独立完成**，
> 完成后主线程继续。关键是**别让 ISR 闯进来**在内核忙 Flash 时去取指令/取向量。

### A.7 SysTick 与 1ms 节拍

- `QV_Tick_Init()` = `SysTick_Config(SystemCoreClock/1000)` → 168MHz/1000 = **168000 个周期一次 = 1ms**。
- `SysTick_Handler` 里 `volatile uint32_t s_ms_tick++`，`QV_GetTick()` 读它。
- 用途：BL 空闲 30s 回跳判定、升级收尾 50ms 延时；APP 的 8s 启动确认也靠它。
- SysTick 是**内核系统异常（异常号 15）**，属于 NVIC。所以跳转前必须显式关（见 A.5）。
- `volatile` 修饰 `s_ms_tick`：它在中断里改、在主循环里读，`volatile` 防止编译器把它缓存进寄存器
  导致读到旧值。

### A.8 USART3 接收：中断 + 环形缓冲

- `USART3_IRQHandler`：先读 DR 清 ORE（溢出错误，否则中断会卡死）；RXNE 置位时把字节写进
  `600B` 环形缓冲，写指针追读指针，满了丢新数据。
- 主循环 `GH_Poll()` 从环形缓冲取字节做协议解析。**中断只负责尽快搬字节、不做重活**，
  把耗时的解析放主循环，缩短中断驻留时间、降低丢字节风险。
- BL/APP 共用这套收包机制；跳转前 BL `USART3_DeInit()` 关掉它，APP 重新初始化。
- 缓冲区大小 `600` 的依据：国人协议单帧线上最长 `GH_WIRE_MAX = 508B`，留余量可容纳一整帧待处理。

### A.9 小结：一次“干净跳转”要保证的不变量

| 不变量 | 取值/保证 |
|--------|-----------|
| **SP** | 取 APP 向量表第 0 字；落在 SRAM1 或 CCM；4 字节对齐 |
| **PC** | 取 APP 向量表第 1 字；落在 `[0x08008000,0x08100000)`；bit0=1（Thumb） |
| **VTOR** | = `0x08008000`；且此前所有可能触发的中断源已停/已清 |
| **SysTick** | CTRL/LOAD/VAL = 0（停） |
| **USART3** | DeInit（关 RX 中断 + NVIC） |
| **IWDG** | 仍在运行且已 reload；APP 主循环继续喂狗 |
| **NVIC** | BL 用过的使能/挂起位已清 |

满足以上，APP 才能像“刚复位”一样干净启动；任一不满足，轻则行为诡异、重则 HardFault 跑飞。
这正是 `bl_jump_to_app()` 里每一步的由来。
