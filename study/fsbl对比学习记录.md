# 原始 Vitis FSBL（test_ucp）从 OCM 启动后的完整行为解析

> 关联工程：`/home/zhengtaohe/ku_3_0/test_ucp`（Vitis 2022.2 平台工程，XSA = `ucp4008_fsbl.xsa`，xc7z045i）
> 源码锚点：`test_ucp/zynq_fsbl/`（下文 main.c / image_mover.c / fsbl.h 行号均出自这里，fsbl.elf 已编译在）
> 结论：**BootROM 把 FSBL（≤192KB，纯 OCM 执行）从 boot 介质搬进 OCM 后，FSBL 依次做 8 件事：PS7 寄存器初始化 → SLCR 解锁 → 关 D-Cache 装异常向量 → DDR 自检 → PCAP(Devcfg) 初始化 → WDT 初始化并打"FSBL在跑"标记 → 按 boot mode 挂存储后端 → LoadBootImage 按分区表逐个搬运/校验 bitstream 和 SSBL → 关 MMU 跳 SSBL。任何一步失败：置 RebootStatus 的 FSBL_FAIL 位 + MultiBoot 寄存器 +32KB，复位回 BootROM 重来（golden image 搜索）。**

---

## 0. 前提：BootROM → FSBL 的交接面

- BootROM 硬固化：读 boot mode 引脚（SLCR 0xF800025C），从 QSPI 0x0 / NAND / NOR / SD 读 BootHeader，把第一分区（FSBL）加载到 **OCM 0x0**，跳到 `_vector_table`
- FSBL 链接脚本（lscript.ld）：代码段在 `ps7_ram_0`（0x0~0x30000，192KB OCM）+ 高端 `0xFFFF0000`；栈 0x6000/堆 0x2000/abort 0x400/svc 0x800/fiq 0x400/undef 0x400
- **FSBL 运行期间 DDR 还没有被初始化**——DDR 控制器就是它自己配的（ps7_init 第一步）

## 1. main() 主流程（main.c:214）

```
步  代码                                     做什么                                                                                                          失败动作
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
1   ps7_init() (main.c:222)                  执行 12991 行 EMIT_WRITE 寄存器表：SLCR 解锁→PLL→时钟→MIO→DDR 控制器→外设使能。这一步让 DDR 从"不存在"变"可用"  PS7_INIT_FAIL → hook 死循环
2   SlcrUnlock()                             SLCR (0xF8000008) 写解锁钥 0xDF0D                                                                               —
3   Xil_DCacheFlush() + Xil_DCacheDisable()  关数据缓存——后面要直接操作 PCAP/寄存器/DMA，避免 cache 一致性问题                                               —
4   RegisterHandlers()                       ARM 异常向量注册（uboot/kernel 未起，异常兜底打日志）                                                           —
5   banner                                   "Xilinx First Stage Boot Loader / Release 2020.x 日期"                                                          —
6   DDRInitCheck()                           写读校验：pattern 0xAA55AA55 @ DDR+0x100000（DDR_TEST_PATTERN/OFFSET，fsbl.h:460-461）                          DDR_INIT_FAIL → hook 死循环
7   InitPcap()                               初始化 Devcfg (PCAP)：PS↔PL 配置口的驱动，bitstream 必经之路                                                    PCAP_INIT_FAIL
8   GetSiliconVersion()                      读硅版本（1.0/2.0/3.0/3.1，决定 RSA 支持路径）                                                                  —
9   WDT                                      CheckWDTReset() 判断上次是否 WDT 复位；InitWatchDog() 启动——FSBL 卡死的硬件保险                                 WDT_INIT_FAIL → fallback
10  AES 判定                                 读 PcapCtrlRegVal，若 PCFG_AES_FUSE_MASK（E-Fuse AES）→ 停 WDT、禁止系统复位（安全镜像流程）                    —
11  MarkFSBLIn() (main.c:908)                REBOOT_STATUS_REG (0xF8000258) 置 FSBL_IN 位——"FSBL 正在跑"的软件心跳位                                         —
12  读 BOOT_MODE_REG (0xF800025C)            按 boot mode 分发（下表）                                                                                       ILLEGAL_BOOT_MODE → fallback
13  LoadBootImage()                          §2 详解                                                                                                         —
14  FsblHandoff(HandoffAddress)              §3 详解                                                                                                         —
```

### Boot mode 分发表（main.c:322-500）

```
模式  寄存器值  初始化                                                                                       MoveImage 后端
---------------------------------------------------------------------------------------------------------------------------
QSPI  0x1       InitQspi()（提高 BootROM 留下的低速初始化）                                                  QspiAccess
NAND  0x2       InitNand()                                                                                   NandAccess
NOR   0x3       InitNor()；NOR 是线性映射设备，LinearBootDeviceFlag=1（后续直接读地址窗口 0xFC000000 区域）  NorAccess
SD    0x4       InitSD("BOOT.BIN")——FatFs(xilffs) 文件方式                                                   SDAccess
MMC   0x6       同上（InitSD("BOOT.BIN")）                                                                   SDAccess
JTAG  0x0       若 PL 已加载（PCFG_DONE 位）则补 ps7_post_config()；停 WDT 后直接 handoff                    —
```

**陷阱**（main.c:335-343）：`#ifdef MMC_SUPPORT` 时 QSPI 模式被**强制改判为 MMC 模式**（"QSPI boot mode detection ignored"）。本项目未定义 MMC_SUPPORT，此旁路不生效；但若有人为了"从 eMMC 的 BOOT.BIN 启动"而打开这个宏，拨 QSPI boot mode 的板子会全部改道——排查启动路径时先查这个宏。

## 2. LoadBootImage——分区搬运引擎（image_mover.c:141）

### 2.1 镜像起点

```
MultiBoot 寄存器（Devcfg 0xF800702C）读出 mboot
ImageStartAddress = mboot × 0x8000        ← GOLDEN_IMAGE_OFFSET = 32KB（fsbl.h:432）
```
BootROM/FSBL 每次启动失败 +32KB 换窗口重试，mboot 就是当前窗口号。所以"golden image 搜索"不是查表，是**在 flash 里按 32KB 步长线性扫 BootROM 有效头**。

### 2.2 头表解析

- `GetPartitionHeaderInfo`（:577）：MoveImage 把头表搬进全局 `PartitionHeader[MAX_PARTITION_NUMBER]`（**上限 14 个分区**，image_mover.h:43），头个数越限即 fallback
- E-Fuse RSA 使能（`EFUSE_STATUS_REG`）→ 走 `GetNAuthImageHeader`（:744）：SHA2 对头表全体哈希 + RSA 认证头签名；**RSA_SUPPORT 未编（本项目）则直接 fallback "RSA_SUPPORT_NOT_ENABLED_FAIL"**

### 2.3 逐分区循环（:271-540）

每个分区头按序过 8 道关：

1. **跳过 Partition 0**（那是 FSBL 自己的分区描述）
2. `ValidateHeader`——头合法性（WordLen/ExecAddr 约束）
3. **Owner 检查**：`ATTRIBUTE_PARTITION_OWNER_MASK` 非 FSBL 所有 → 跳过继续
4. **类型判定**：`PL_IMAGE_MASK` → bitstream（要求在 app 之前，否则告警并终止）；`PS_IMAGE_MASK` → app
5. **加密判定**：`ImageWordLen ≠ DataWordLen`（密文比明文长，padding）→ EncryptedPartitionFlag；E-Fuse 强制加密位若置起而分区未加密 → fallback
6. **LoadAddr 边界**：PS 分区必须落 `[DDR_START, DDR_END]`（0x0~0x3FFFFFFF），LoadAddr=0 且未签名未加密 → 视为"到此为止"直接 handoff
7. **ExecAddr 捕获**：第一个 PS 分区的 ExecAddr 存为最终 handoff 地址（只捕获一次）
8. **搬移+校验**（`PartitionMove` :1081）：
   - 策略矩阵：线性设备(NOR/QSPI linear) 有地址窗口，非签名非校验和分区可不进 DDR；**签名或带校验和的分区一律先搬 DDR_TEMP_START_ADDR（=DDR_START=0x0，fsbl.h:457）**
   - PL 分区：`FsblHookBeforeBitstreamDload()` → 搬运 → `PcapLoadPartition()` 经 PCAP 写 PL（这是 bitstream 真正下载点）→ `FsblHookAfterBitstreamDload()`
   - 校验：`ValidateParition`（MD5，`CalcPartitionChecksum`/`GetPartitionChecksum`，:1258）
   - RSA：sha_256 + `AuthenticatePartition`（**校验期间开 D-Cache 加速哈希，完了立刻 flush+disable**，:462-500）
   - PS 加密分区：`DecryptPartition`（PCAP 解密，:1223）

循环结束 → 返回 `ExecAddress`。整个机制一句话：**分区表声明一切（LoadAddr/ExecAddr/属性位），FSBL 只是无脑执行者**——BootGEN 打包时决定的顺序和地址，运行时全受尊重。

## 3. FsblHandoff——最后的移交（main.c:707 + fsbl_handoff.S）

```
if (载过 bitstream 且未用 ps7_post_config)：
    写 PS_LVL_SHFTR_EN (0xF8000900) = PL→PS 方向使能    ← 电平转换器
    写 FPGA_RESET_REG (0xF8000240) = 0                  ← 解出 AXI 复位
FsblHookBeforeHandoff()
XWdtPs_Stop（停 WDT——从这一刻起 SSBL 自己喂狗）
ClearFSBLIn()                                          ← 清掉"FSBL在跑"心跳位
FsblStartAddr == 0 → SLCR 上锁 + FsblHandoffJtagExit()（wfe 死循环）
否则 → FsblHandoffExit(FsblStartAddr)
```

汇编交接（fsbl_handoff.S，`.handoff` 段）做了四件事，每件都有理由：

```asm
mov   lr, r0                  @ 目标地址进 LR
mcr   15,0,r0,cr7,cr5,0       @ 失效 I-Cache      ← 前一阶段的指令缓存不可信
mcr   15,0,r0,cr7,cr5,6       @ 失效分支预测器
dsb / isb                     @ 确保全部完成
mcr   15,0,r4,cr1,cr0,0       @ 关 I-Cache + 关 MMU  ← SSBL 以自己的页表假设接管，且 MMU 状态必须从复位语义开始
bx    lr                      @ 跳 SSBL
```

**为什么必须关 MMU**：FSBL 的 MMU 映射（BSP xil_mmu 建）对 SSBL 没有承诺；BootROM→FSBL 也是这个协议（无 MMU 交接），保持一致才可移植。

## 4. 错误处理全景

```
机制             实现
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
状态上报         OutputStatus(State)（main.c:800）：串口打错误码 + 出错即停
FSBL 内失败      FsblFallback()（main.c:617）：REBOOT_STATUS 置 FSBL_FAIL_MASK（0xF0000000）→ Update_MultiBootRegister()（mboot+1，窗口 +32KB）→ 写 PS_RST_CTRL_REG（0xF8000200）复位 PS 回 BootROM
BootROM 侧       看到 FSBL_FAIL + 新 mboot，从下一个 32KB 窗口重新加载 FSBL → 直到扫到有效镜像或失败
E-Fuse AES 特例  不复位，FabricInit() 清 PL 后在 FSBL 内就地 NextValidImageCheck() 续搜（:640-680）
无兜底兜底       FsblHookFallback()：hook 里死循环——外部 WDT（或人）救
```

**和 fleet imgInfo 状态机的本质区别**：Xilinx 方案是"**硬件寄存器驱动 + 复位回 BootROM**"，全靠 mboot/RebootStatus 两个 SLCR 寄存器，无软件状态存储；fleet 方案是"**flash 状态字驱动 + FSBL 内决策**"，状态持久在 imgInfo 里。前者的"重试深度"受 flash 里 32KB 窗口密度限制，后者有完整的 TRYING/ACTIVE/TRIED/DEAD 生命周期。

## 5. 关键地址/常量速查

```
常量                  值                              出处
----------------------------------------------------------------------
BOOT_MODE_REG         0xF800025C                      fsbl.h:397
REBOOT_STATUS_REG     0xF8000258                      fsbl.h:396
PS_RST_CTRL_REG       0xF8000200                      fsbl.h:392
FPGA_RESET_REG        0xF8000240                      fsbl.h:393
PS_LVL_SHFTR_EN       0xF8000900                      fsbl.h:398
GOLDEN_IMAGE_OFFSET   0x8000（32KB/步）               fsbl.h:432
FSBL_FAIL_MASK        0xF0000000                      fsbl.h:500
MAX_PARTITION_NUMBER  14                              image_mover.h:43
DDR_TEMP_START_ADDR   = DDR_START = 0x0               fsbl.h:457
DDR 测试              pattern 0xAA55AA55 @ +0x100000  fsbl.h:460-461
FSBL 落点             OCM 0x0（≤192KB）               lscript.ld
```

## 6. 与 fleet 自研 FSBL 对照

```
           本工程（Xilinx 标准）                    fleet（root/fsbl/z7045_mesh_plus）
----------------------------------------------------------------------------------------------
镜像格式   BootGEN 分区表                           imgInfo 4KB 私有头
选槽       mboot 寄存器 +32KB 步进，复位回 BootROM  imgInfo state 排序，FSBL 内决策
PL 加载    FSBL 经 PCAP 下载 bitstream 分区         交给 uboot（eMMC 读 .bit.gz + fpga loadb）
SSBL 加载  按分区头 LoadAddr/ExecAddr               copy_uboot() 固定地址逐字节拷到 0x04000000
ps7_init   同源（EMIT 序列 diff=0 已验证）          同源
```

## 7. 复用方式

```bash
xsct
source /home/zhengtaohe/ku_3_0/test_ucp/platform.tcl   # 重建平台+BSP（Windows 残留路径需先核对）
cd test_ucp/zynq_fsbl && make                           # 或 IDE 内 platform generate
```
Linux 下直接 make 会撞 Windows 绝对路径/残留 .o——必须先 `platform generate` 重生成。
