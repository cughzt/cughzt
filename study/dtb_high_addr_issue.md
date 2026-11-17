# z7045_ku_v3 启动内核前静默/崩溃分析：U-Boot 把 DTB 放到高地址

> 关联工程：`z7045_ku_v3`（全新 P1 板，首次烧录）
> 日期：2026-09-08 定位，2026-09-10 整理
> 结论：**U-Boot 把设备树（DTB）重定位到物理地址 ~0x3DB92000（约 989MB，DRAM 顶端）；内核 3.14 开启 HIGHMEM 后线性映射只覆盖物理内存前 ~760MB，超出部分开机瞬间无映射。内核在 `setup_arch` 解析 DTB 头时访问未映射虚拟地址 `0xFDB92000`，触发 page fault 崩溃；又因为 U-Boot 覆盖的 bootargs 里没有 `earlyprintk`，表现为"解压完就静默"。**

---

## 1. 现象（原始串口日志摘录）

```
Starting kernel ...

Uncompressing Linux... done, booting the kernel.
[    0.000000] Booting Linux on physical CPU 0x0
...
[    0.000000] Unable to handle kernel paging request at virtual address fdb92000
[    0.000000] pgd = c0104000
[    0.000000] [fdb92000] *pgd=00000000
[    0.000000] Internal error: Oops: 5 [#1] PREEMPT ARM
[    0.000000] PC is at __unflatten_device_tree+0xc4/0x274
[    0.000000] LR is at unflatten_device_tree+0x1c/0x34
[    0.000000] pc : [<c0371860>]    lr : [<c052b630>]    psr: 600001d3
...
[    0.000000] Kernel panic - not syncing: Attempted to kill the idle task!
```

关键两行：
- `Loading Device Tree to 3db92000, end 3db97336` —— U-Boot 把 DTB 放到了 **0x3DB92000**
- `Unable to handle kernel paging request at virtual address fdb92000`，`*pgd=00000000` —— 内核读该地址失败

`0x3db92000 + 0xC0000000 = 0xFDB92000`，说明内核把物理地址 `0x3db92000` 当成"线性映射虚拟地址"来看，但这个虚拟地址**没有建立页表**。

> 注意：未加 `earlyprintk` 之前，这里输出为空。因为 `console=ttyPS0` 要等内核 `console_init()` 才生效，而崩溃发生在更早的 `setup_arch`，所有 `printk` 都积在缓冲区里没有冲刷，所以现象是"解压完一行都不出"。

---

## 2. U-Boot 是如何把 DTB 放到高地址的（接口/函数调用链）

### 2.1 入口：`bootm` 命令 + FIT 启动状态机

`do_bootm()` 依次执行一组状态位（`common/cmd_bootm.c:816`）：

```c
return do_bootm_states(cmdtp, flag, argc, argv, BOOTM_STATE_START |
        BOOTM_STATE_FINDOS | BOOTM_STATE_FINDOTHER |
        BOOTM_STATE_LOADOS |
        BOOTM_STATE_OS_PREP | BOOTM_STATE_OS_GO | ...);
```

`do_bootm_states()`（`common/cmd_bootm.c:619`）按位依次执行：

| 状态位 | 调用函数 | 作用 |
|--------|----------|------|
| `BOOTM_STATE_START` | `bootm_start()` (cmd_bootm.c:208) | 初始化 LMB 内存管理 |
| `BOOTM_STATE_FINDOS` | `bootm_find_os()` (cmd_bootm.c:221) | 定位 kernel 子镜像 |
| `BOOTM_STATE_FINDOTHER` | `bootm_find_other()` (cmd_bootm.c:138) | 定位 fdt / ramdisk |
| `BOOTM_STATE_LOADOS` | `bootm_load_os()` | 加载/解压内核 |
| `BOOTM_STATE_FDT` | `boot_relocate_fdt()` | **重定位 DTB（关键）** |
| `BOOTM_STATE_OS_PREP` / `OS_GO` | `boot_prep_linux()` / `boot_jump_linux()` | 传参并跳转 |

### 2.2 `bootm_start()` 建立 LMB 内存区

`boot_start_lmb()`（`common/cmd_bootm.c:188`）：

```c
static void boot_start_lmb(bootm_headers_t *images) {
    lmb_init(&images->lmb);
    mem_start = getenv_bootm_low();
    mem_size  = getenv_bootm_size();
    lmb_add(&images->lmb, (phys_addr_t)mem_start, mem_size);
    arch_lmb_reserve(&images->lmb);
    board_lmb_reserve(&images->lmb);
}
```

- `getenv_bootm_low()`（`common/image.c:417`）：ARM 下返回 `gd->bd->bi_dram[0].start` = **0x0**
- `getenv_bootm_size()`（`common/image.c:434`）：ARM 下返回 `gd->bd->bi_dram[0].size` = **0x3E000000（992MB）**

所以 LMB 的可用内存区是 `[0x0, 0x3E000000)`。

### 2.3 `bootm_find_other()` → `bootm_find_fdt()` → `boot_get_fdt()`

`bootm_find_other()`（cmd_bootm.c:138）调用 `bootm_find_fdt()`（cmd_bootm.c:120）：

```c
static int bootm_find_fdt(int flag, int argc, char * const argv[]) {
    ret = boot_get_fdt(flag, argc, argv, IH_ARCH_DEFAULT, &images,
                       &images.ft_addr, &images.ft_len);
    ...
}
```

`boot_get_fdt()`（`common/image-fdt.c:220`）针对 FIT，用 `fit_get_node_from_config()` 找到 `fdt@1` 子节点，再经 `fit_image_load()` 取出 DTB 在 **FIT blob（bootImage）内部**的地址。日志里：

```
## Loading fdt from FIT Image at 08000000 ...
Data Start: 0x0865a948
```

即此刻 DTB 原始位置在 `0x0865a948`（仍在 bootImage 缓冲内），`of_flat_tree` 先指向这里。**此时还没到高地址。**

### 2.4 真正的罪魁：`BOOTM_STATE_FDT` → `boot_relocate_fdt()`

`do_bootm_states()`（cmd_bootm.c:677）：

```c
#if defined(CONFIG_OF_LIBFDT) && defined(CONFIG_LMB)
    if (!ret && (states & BOOTM_STATE_FDT)) {
        boot_fdt_add_mem_rsv_regions(&images->lmb, images->ft_addr);
        ret = boot_relocate_fdt(&images->lmb, &images->ft_addr,
                                &images->ft_len);
    }
#endif
```

`boot_relocate_fdt()`（`common/image-fdt.c:109`）里决定落点的代码：

```c
of_len = *of_size + CONFIG_SYS_FDT_PAD;   // DTB 长度 + 填充

fdt_high = getenv("fdt_high");
if (fdt_high) { ... }                      // 若设了 fdt_high 环境变量则走它
else {
    of_start =
        (void *)(ulong) lmb_alloc_base(lmb, of_len, 0x1000,
                        getenv_bootm_mapsize() + getenv_bootm_low());
}
...
printf("   Loading Device Tree to %p, end %p ... ", of_start, of_start + of_len - 1);
fdt_open_into(fdt_blob, of_start, of_len);   // 把 DTB 拷贝到 of_start
```

落点上限 `max_addr = getenv_bootm_mapsize() + getenv_bootm_low()`。

`getenv_bootm_mapsize()`（`common/image.c:456`）：

```c
phys_size_t getenv_bootm_mapsize(void) {
    char *s = getenv("bootm_mapsize");
    if (s) return simple_strtoull(...);
#if defined(CONFIG_SYS_BOOTMAPSZ)
    return CONFIG_SYS_BOOTMAPSZ;      // 没定义 → 走 else
#else
    return getenv_bootm_size();       // = bi_dram[0].size = 992MB
#endif
}
```

本项目**没有定义 `CONFIG_SYS_BOOTMAPSZ`**，所以：
```
mapsize = getenv_bootm_size() = 992MB
max_addr = 992MB + 0x0 = 0x3E000000
```

### 2.5 `lmb_alloc_base()` 为什么就落在顶端

`lmb_alloc_base()`（`lib/lmb.c:260`）→ `__lmb_alloc_base()`（`lib/lmb.c:283`）：

```c
phys_addr_t __lmb_alloc_base(struct lmb *lmb, phys_size_t size, ulong align, phys_addr_t max_addr) {
    for (i = lmb->memory.cnt - 1; i >= 0; i--) {        /* 从最后一个内存区往上找 */
        ...
        base = min(lmbbase + lmbsize, max_addr);        /* 取允许区间的顶 */
        base = lmb_align_down(base - size, align);      /* 从顶往下扣掉 size */
        ...
    }
}
```

`lmb` 内存区是 `[0, 0x3E000000)`，`max_addr = 0x3E000000`，于是：
```
base ≈ 0x3E000000 - of_len ≈ 0x3DB92000
```

这正是日志里的 `Loading Device Tree to 3db92000`。**U-Boot 选择这个地址完全是"合法"的**：它在 DRAM 内、LMB 允许区间内、不与内核镜像/预留区冲突。问题只在它违反了内核侧对"DTB 必须落在低内存线性区"的隐含约定。

### 2.6 调用链小结（一图流）

```
do_bootm()  (cmd_bootm.c:777)
  └─ do_bootm_states(BOOTM_STATE_START|FINDOS|FINDOTHER|LOADOS|FDT|OS_PREP|OS_GO)  (619)
       ├─ bootm_start()   → boot_start_lmb()  → lmb_init/lmb_add  [0, bi_dram.size)  (208/188)
       ├─ bootm_find_os() → boot_get_kernel()                                   (221)
       ├─ bootm_find_other() → bootm_find_fdt() → boot_get_fdt() 提取 FIT 内 DTB (138/120)
       └─ [BOOTM_STATE_FDT] → boot_relocate_fdt()                               (677→109)
             ├─ getenv_bootm_mapsize()  → 无 CONFIG_SYS_BOOTMAPSZ → bi_dram.size (992MB) (image.c:456)
             ├─ getenv_bootm_low()      → bi_dram.start = 0                    (image.c:417)
             ├─ lmb_alloc_base(of_len, 0x1000, 0x3E000000)  → 0x3DB92000        (lmb.c:260)
             └─ fdt_open_into(原DTB, 0x3DB92000)  → 输出 Loading Device Tree to 3db92000
```

---

## 3. 内核侧为什么访问 `0xFDB92000` 就崩

### 3.1 物理地址 → 线性映射虚拟地址

`arch/arm/include/asm/memory.h:254`：

```c
static inline unsigned long __phys_to_virt(phys_addr_t x) {
    return x - PHYS_OFFSET + PAGE_OFFSET;
}
```

- `PHYS_OFFSET = 0`（Zynq DDR 从 0 开始）
- `PAGE_OFFSET = 0xC0000000`（`CONFIG_VMSPLIT_3G=y`，memory.h:34）

```
__phys_to_virt(0x3DB92000) = 0x3DB92000 - 0 + 0xC0000000 = 0xFDB92000
```

即内核认为 DTB 的虚拟地址是 `0xFDB92000`，与日志里的崩溃地址完全一致。

### 3.2 线性映射只覆盖物理内存前 ~760MB

`arch/arm/include/asm/pgtable.h`：
```c
#define VMALLOC_OFFSET (8 * 1024 * 1024)   // 8MB        (line 44)
#define VMALLOC_END    0xff000000UL                       (line 46)
```

`arch/arm/mm/mmu.c:1018`：
```c
static void *__initdata vmalloc_min =
    (void *)(VMALLOC_END - (240 << 20) - VMALLOC_OFFSET);
// = 0xff000000 - 240MB - 8MB = 0xEF800000
```

`arch/arm/mm/mmu.c:1050` `sanity_check_meminfo()`：
```c
phys_addr_t vmalloc_limit = __pa(vmalloc_min - 1) + 1;
// __pa(0xEF800000) = 0xEF800000 - 0xC0000000 = 0x2F800000 ≈ 760MB
...
arm_lowmem_limit = bank_end;   // 线性映射物理上限
```

内核在 `paging_init()` 里只会对 `[0, arm_lowmem_limit ≈ 0x2F800000]` 这段物理内存建立**线性映射**（`create_mapping`）。**超过 760MB 的部分在 `CONFIG_HIGHMEM=y`（kernel_config-3.14 第 414 行）下被标记为 highmem，只能靠 kmap 按需映射，开机早期没有映射。**

### 3.3 崩溃点：解析 DTB 头

`arch/arm/kernel/devtree.c` 的 `__unflatten_device_tree()` 一开始就要读 `initial_boot_params` 指向的 DTB 头（`fdt_magic`、`totalsize` 等）。

- DTB 物理地址 `0x3DB92000`（989MB）`> arm_lowmem_limit (0x2F800000)`
- 对应虚拟地址 `0xFDB92000` **没有被 `create_mapping` 建立过**，PGD 项为空
- 首次解引用 → `Unable to handle kernel paging request at virtual address fdb92000` + `*pgd=00000000`

甚至在 `devtree.c:47` 的 `memblock_reserve(virt_to_phys(initial_boot_params), ...)` 之前就挂了 —— 连"预留给 DTB 的内存"这步都没执行到。

### 3.4 为什么 `z7045_ku`（旧板）从没出过事

| 项目 | bi_dram.size | mapsize | DTB 落点 | 是否 < 760MB |
|------|--------------|---------|----------|--------------|
| `z7045_ku`（256MB DDR） | 0xDC00000 (220MB) | 220MB | ~0x0DB92000 | ✅ 是 |
| `z7045_ku_v3`（1GB DDR） | 0x3E000000 (992MB) | 992MB | ~0x3DB92000 | ❌ 否，落入 highmem |

U-Boot 与内核的**代码都没变**，只是新板 DDR 容量翻倍，DTB 落点越过了 `0x2F800000` 这条"隐性边界"。

---

## 4. 根因与修复

### 根因
U-Boot `boot_relocate_fdt()` 在未定义 `CONFIG_SYS_BOOTMAPSZ` 时，以 `bi_dram[0].size`（992MB）为上限**自顶向下**分配 DTB，把它放到了 DRAM 顶端（~989MB）。内核 3.14 + `CONFIG_HIGHMEM=y` 的线性映射只覆盖前 ~760MB，DTB 落在 highmem 区，启动早期无映射 → 解析 DTB 时 page fault。

### 修复（已实施）
在板级头文件 `root/uboot/z7045_ku_v3/include/configs/z7045_ku_v3.h` 增加：

```c
/* kernel 3.14 linear-maps only the low part of RAM (highmem above ~896MB);
 * keep bootm relocations (esp. the DTB) inside that region */
#define CONFIG_SYS_BOOTMAPSZ (256 << 20)
```

效果：
```
mapsize = 256MB
max_addr = 0x10000000
lmb_alloc_base → DTB 落在 ~0x0FFFxxxx（< 0x2F800000）→ 在线性映射内
```

### 备选方案（未采用）
- 在环境变量里设 `fdt_high=0x10000000`（`boot_relocate_fdt` 优先读它）
- 内核侧减小 vmalloc 保留区，如 `vmalloc=16M`，可把 linear map 上限从 ~760MB 抬到 ~880MB，但治标不治本

### 附带提醒
U-Boot 的 `RRU_BUILDKCL_COMMAND`（`z7045_ku_v3.h:36`）会整体覆盖 DTS 的 bootargs，且该宏不含 `earlyprintk`。调试早期崩溃时务必把它加进去，否则 console 未初始化前的 panic 一律表现为"静默"。

---

## 5. 关键文件/行号索引

### U-Boot 侧
| 位置 | 内容 |
|------|------|
| `common/cmd_bootm.c:619` | `do_bootm_states()` 状态机 |
| `common/cmd_bootm.c:677` | `BOOTM_STATE_FDT` 分支调用 `boot_relocate_fdt()` |
| `common/cmd_bootm.c:188` | `boot_start_lmb()` 建立 LMB 内存区 |
| `common/image-fdt.c:109` | `boot_relocate_fdt()`，`lmb_alloc_base(…, mapsize+low)` |
| `common/image-fdt.c:220` | `boot_get_fdt()` 从 FIT 取 DTB |
| `common/image.c:417` | `getenv_bootm_low()` = bi_dram.start = 0 |
| `common/image.c:434` | `getenv_bootm_size()` = bi_dram.size = 992MB |
| `common/image.c:456` | `getenv_bootm_mapsize()`，无 `CONFIG_SYS_BOOTMAPSZ` 时用 size |
| `lib/lmb.c:260` | `lmb_alloc_base()` → 自顶向下分配 |

### 内核侧
| 位置 | 内容 |
|------|------|
| `arch/arm/include/asm/memory.h:34` | `PAGE_OFFSET = 0xC0000000` |
| `arch/arm/include/asm/memory.h:254` | `__phys_to_virt()` |
| `arch/arm/include/asm/pgtable.h:44/46` | `VMALLOC_OFFSET=8MB` / `VMALLOC_END=0xff000000` |
| `arch/arm/mm/mmu.c:1018` | `vmalloc_min` 默认值 |
| `arch/arm/mm/mmu.c:1050` | `sanity_check_meminfo()` 计算 `arm_lowmem_limit` |
| `arch/arm/kernel/devtree.c:47` | `memblock_reserve(virt_to_phys(initial_boot_params), …)`（未能执行到） |
| `kernel_config-3.14:389` | `CONFIG_VMSPLIT_3G=y` |
| `kernel_config-3.14:414` | `CONFIG_HIGHMEM=y` |
| `kernel_config-3.14:2214` | `CONFIG_EARLY_PRINTK=y` |

---
