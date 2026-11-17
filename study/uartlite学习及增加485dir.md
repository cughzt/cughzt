# uartlite 驱动解析(含 RS485 dir 控制移植)

对象文件: `root/kernel/z7012s_ku_iot/kernel-3.14/drivers/tty/serial/uartlite.c`(862 行)
参考来源: `root/kernel/fmql45_mesh_plus/kernel-4.14/drivers/tty/serial/uartlite.c`(RS485 方案 A 移植)
本文日期: 2026-09-21

---

## 1. 驱动在内核中的位置

uartlite 是 Xilinx PL 侧 AXI UART Lite IP 的字符驱动,自身不做任何 read/write 系统调用逻辑,只实现一套 `uart_ops` 回调,夹在 serial_core 与硬件之间:

```
应用层 read()/write()
   │
   │  tty 层(n_tty 行规程):缓冲、回显、行规则
   │
   │  serial_core(drivers/tty/serial/serial_core.c):
   │      uart_write/uart_start/uart_startup/uart_shutdown/uart_set_termios
   │      —— 通用框架,管理 xmit 环形缓冲、port->lock、termios、超时
   │
   │  uartlite.c 的 ulite_ops 表(L476-497)
   │      —— 本文件:只翻译硬件寄存器
   ▼
AXI uartlite IP(4 个寄存器)
```

serial_core 这一层的对象、调用链与锁契约详析见 §6。

uartlite IP 的关键硬件事实:

| 事实 | 后果 |
|---|---|
| 寄存器只有 RX/TX/STATUS/CONTROL 四个 | 没有 divisor,波特率由 FPGA 综合 IP 时固定 |
| TX FIFO 16 深 | `port->fifosize = 16`(L663) |
| `STATUS.TXEMPTY`(bit2)= TX FIFO 空 | **不等于发送完成**,最后 1 字节可能还在移位寄存器;IP 无"发送完成"位/中断 |
| 中断条件:RX FIFO 非空 或 TX FIFO 空 | 电平型,驱动不写中断使能寄存器位序 |
| 无 RTS/CTS 硬件流控引脚 | `get_mctrl` 恒回 CTS\|DSR\|CAR,`set_mctrl`/`stop_tx` 空操作 |

---

## 2. 头部与寄存器定义

```c
#define ULITE_NAME      "ttyUL"
#define ULITE_MAJOR     204
#define ULITE_MINOR     187
#define ULITE_NR_UARTS  16          /* 本树由 4 改为 16 */
```

寄存器偏移与 STATUS/CONTROL 位(L42-60):

| 寄存器 | 偏移 | 说明 |
|---|---|---|
| ULITE_RX | 0x00 | 收数据(读) |
| ULITE_TX | 0x04 | 发数据(写) |
| ULITE_STATUS | 0x08 | 状态(读) |
| ULITE_CONTROL | 0x0c | 控制位:RST_TX/RST_RX 复位 FIFO,IE 开中断 |

| STATUS 位 | 值 | 含义 |
|---|---|---|
| RXVALID | 0x01 | RX FIFO 有数据 |
| RXFULL | 0x02 | RX FIFO 满 |
| TXEMPTY | 0x04 | TX FIFO 空(RS485 守候锚点用) |
| TXFULL | 0x08 | TX FIFO 满(16) |
| IE | 0x10 | 中断使能状态 |
| OVERRUN/FRAME/PARITY | 0x20/0x40/0x80 | 收错标志 |

---

## 3. 数据结构

### 3.1 uartlite_reg_ops(L62-65)—— 大小端抽象

```c
struct uartlite_reg_ops {
    u32 (*in)(void __iomem *addr);
    void (*out)(u32 val, void __iomem *addr);
};
```

PL 侧 IP 综合成大端还是小端取决于 FPGA 配置,驱动无法事先知道。两套实现:

```c
uartlite_be = { .in = ioread32be,  .out = iowrite32be };   /* 大端 */
uartlite_le = { .in = ioread32,    .out = iowrite32   };   /* 小端 */
```

### 3.2 uartlite_data(L67-76)—— per-port 私有数据(移植引入)

3.14 上游原版**没有**这个结构体,它把 `reg_ops` 指针直接塞进 `port->private_data`。移植 RS485 需要更多 per-port 状态,于是引入精简版 `uartlite_data`(对比 fmql45 4.14 版去掉了 clk、PM 相关字段):

```c
struct uartlite_data {
    struct uartlite_reg_ops *reg_ops;  /* 大小端读写函数 */
    /* RS485 direction control (optional, enabled via DT rs485-dir-reg) */
    void __iomem *dir_base;   /* 非 NULL = RS485 使能;FPGA 方向寄存器映射 */
    u32 dir_mask;             /* 置位=TX,清零=RX 的位 */
    u32 dir_guard_ns;         /* 守候时间(2 字符时间,@460800 = 43403ns) */
    bool dir_tx_active;       /* "处于 TX 事务"标志 */
    struct hrtimer dir_timer; /* 守候定时器 */
    struct uart_port *port;   /* 反向指针:回调里取 port->lock / xmit */
};
```

链接关系是双向的:

- `port->private_data = pdata`(L675)—— 正向,uart_in32/out32 等经它取 reg_ops;
- `pdata->port = port`(L676)—— 反向,hrtimer 回调没有别的途径拿到 port。

### 3.3 uart_in32 / uart_out32(L108-120)—— 统一入口

```c
static inline u32 uart_in32(u32 offset, struct uart_port *port)
{
    struct uartlite_data *pdata = port->private_data;
    return pdata->reg_ops->in(port->membase + offset);
}
```

原来 3.14 版这里取的是 `struct uartlite_reg_ops * = port->private_data`,移植改为经 pdata 转一手。这是 private_data 语义切换的核心点,全文件共 7 处使用点全部随之适配。

---

## 4. RS485 dir 控制代码(新增部分)

### 4.1 设计动机

PA RS485 这类半双工总线的方向(DE/RE)由 FPGA 寄存器控制,原方案在用户态切换,有三个致命问题:

1. **write() 返回 ≠ 发送完成**。uartlite 驱动没有实现 `chars_in_buffer` ops,`TIOCOUTQ` 拿不到 FIFO 真实状态,用户态只能按"整帧时间 × 波特率"盲等 nanosleep;
2. **两次 UIO RMW 抖动毫秒级**。用户态切方向走 mmap + read-modify-write,受调度器/FPGA 访问停顿影响,实测从盲等结束到首字节可读 ~15ms;
3. **切回 RX 太晚,应答帧头被吃**。对端在帧尾出线后 10~15ms 即开始应答,响应帧头丢失(z7045 板已实测确认:响应帧头 9 字节被吃,解析函数找不到帧头报错)。

内核接管方案:

```
start_tx 拉方向(先于首字节进 FIFO,时序确定)
      │
ISR 检测 TXEMPTY(末字节出 FIFO)→ 起 hrtimer 守候
      │                            │
      │              到期后锁内复查:确认发完 → 清方向回 RX
      ▼
应答直接进 RX FIFO
```

守候的存在原因:TXEMPTY 只说明 FIFO 空,**最后 1 字节还在移位寄存器**。IP 没有发送完成信号,只能按波特率算移位时间(10 bit/字符),守候取 2 字符时间 = 20 bit 移位时间作为安全余量。

### 4.2 ulite_rs485_set_dir(L131-140)—— RMW 原语

```c
static void ulite_rs485_set_dir(struct uartlite_data *pdata, bool tx)
{
    u32 val = ioread32(pdata->dir_base);

    if (tx)
        val |= pdata->dir_mask;      /* 置位 → TX */
    else
        val &= ~pdata->dir_mask;     /* 清零 → RX */
    iowrite32(val, pdata->dir_base);
}
```

读-改-写:只动 dir_mask 覆盖的位,不破坏寄存器里其它口的位(如 PA 方向寄存器 bit0=PA1/bit1=PA2)。z7012s 的寄存器是 0x60000020、mask 0x1,单 bit。

### 4.3 ulite_rs485_timer(L142-163)—— 守候回调(正确性核心)

```c
static enum hrtimer_restart ulite_rs485_timer(struct hrtimer *timer)
{
    struct uartlite_data *pdata =
        container_of(timer, struct uartlite_data, dir_timer);
    struct uart_port *port = pdata->port;
    unsigned long flags;
    u32 stat;

    spin_lock_irqsave(&port->lock, flags);
    pdata->dir_tx_active = false;
    stat = uart_in32(ULITE_STATUS, port);
    if (!(stat & ULITE_STATUS_TXEMPTY) ||
        !uart_circ_empty(&port->state->xmit)) {
        /* a new write raced with the guard timer */
        pdata->dir_tx_active = true;
        ulite_rs485_set_dir(pdata, true);      /* 保持 TX */
    } else {
        ulite_rs485_set_dir(pdata, false);     /* 确认发完 → 切回 RX */
    }
    spin_unlock_irqrestore(&port->lock, flags);
    return HRTIMER_NORESTART;
}
```

要点:

- **锁内复查**:定时器到期可能与 start_tx 竞态,必须拿 port->lock 后重读 STATUS 和 xmit,**以决策时刻重读到的状态作判断**,不能沿用启动定时器时的旧快照;
- **先清 flag 再判**:无论走哪个分支,`dir_tx_active` 与方向寄存器保持同步(不变式,见 §7);
- **HRTIMER_NORESTART**:单次触发;若竞态分支保持 TX,下一个 TXEMPTY 中断会重新锚定新的守候。

### 4.4 ulite_start_tx 修改(L307-320)

```c
static void ulite_start_tx(struct uart_port *port)
{
    struct uartlite_data *pdata = port->private_data;

    if (pdata->dir_base) {
        /* assert TX direction before the first byte hits the FIFO;
         * called with port->lock held by the serial core */
        hrtimer_try_to_cancel(&pdata->dir_timer);
        pdata->dir_tx_active = true;
        ulite_rs485_set_dir(pdata, true);
    }

    ulite_transmit(port, uart_in32(ULITE_STATUS, port));
}
```

三件事的顺序有讲究:

1. **hrtimer_try_to_cancel(非阻塞)**:上一帧的守候还没到期又来新数据(背靠背写)时,先把旧定时器撤掉。用 try_ 版本而不是 `hrtimer_cancel` 是**死锁规避**——start_tx 是 serial core 持着 port->lock 调进来的(serial_core 调用链见 §6.3),若此刻回调正在另一核上跑,回调要拿这把锁才能干活;`hrtimer_cancel` 会自旋等回调结束,回调在自旋等锁,互等死锁。try_ 版本立即返回(回调在跑则取消失败);
2. **置标志、拉方向**:先于任何字节进 FIFO。方向比特在 FPGA 侧翻转有延迟,首字节上线前 DE 必须已稳定——这正是必须在 start_tx(而非 ISR)做的原因;
3. 取消失败的情况由回调的锁内复查兜底(回调拿到锁后看到新数据 → 保持 TX),正确性不受影响。

### 4.5 ulite_isr 锚点(L249-278)

ISR 主体是 3.14 上游原样的 do-while 循环(收发每轮各 1 字节),新增部分在循环退出之后:

```c
do {
    stat = uart_in32(ULITE_STATUS, port);
    busy  = ulite_receive(port, stat);
    busy |= ulite_transmit(port, stat);
    n++;
} while (busy);

/* RS485: the last byte left the TX FIFO (it is still being
 * shifted out); arm the guard timer to switch back to RX */
if (pdata->dir_base && pdata->dir_tx_active &&
    (stat & ULITE_STATUS_TXEMPTY))
    hrtimer_start(&pdata->dir_timer,
                  ns_to_ktime(pdata->dir_guard_ns),
                  HRTIMER_MODE_REL);
```

- 触发条件三个同时成立:RS485 使能 + 正在 TX 事务 + TXEMPTY(循环最后一次读到的状态,说明 FIFO 已排空);
- `hrtimer_start` 对已挂起/正在运行的定时器都是重排新到期时间,安全;
- 此处读 `stat` 是**无锁**的(3.14 上游 ISR 本来就不持 port->lock),最坏情况是读到旧值让守候晚一拍启动,由回调复查自愈;
- 返回值语义不变:干过活 `n > 1` → push flip 缓冲 + IRQ_HANDLED,否则 IRQ_NONE。

### 4.6 ulite_shutdown 修改(L354-367)

```c
static void ulite_shutdown(struct uart_port *port)
{
    struct uartlite_data *pdata = port->private_data;

    if (pdata->dir_base) {
        pdata->dir_tx_active = false;
        hrtimer_cancel(&pdata->dir_timer);
        ulite_rs485_set_dir(pdata, false);
    }

    uart_out32(0, ULITE_CONTROL, port);
    uart_in32(ULITE_CONTROL, port); /* dummy */
    free_irq(port->irq, port);
}
```

- 这里用**阻塞版** `hrtimer_cancel` 是安全的:串行 core 调 shutdown 时不持 port->lock,自旋等回调结束不会死锁(调用点证据见 §6.8);
- 收尾把方向强制归 RX:即 app 没做 tcdrain 就 close,方向也不会悬空在 TX 挡住总线;
- 之后才是普通 UART 收尾(关中断、dummy 读、free_irq)。

### 4.7 ulite_probe 的 DT 解析块(L744-793)

```c
#ifdef CONFIG_OF
    if (pdev->dev.of_node) {
        u32 dir_addr, baud = 0;
        unsigned int guard;

        ret = of_property_read_u32(pdev->dev.of_node, "rs485-dir-reg", &dir_addr);
        if (!ret) {
            pdata->dir_base = devm_ioremap(&pdev->dev, dir_addr, 4);
            if (!pdata->dir_base) {
                dev_err(&pdev->dev, "Failed to map RS485 dir reg 0x%x\n", dir_addr);
                return -ENOMEM;
            }

            if (of_property_read_u32(pdev->dev.of_node, "rs485-dir-mask",
                                     &pdata->dir_mask))
                pdata->dir_mask = 0x1;

            /* guard time: default 2 char times (20 bits) from
             * xlnx,baudrate, overridable via rs485-guard-ns */
            if (of_property_read_u32(pdev->dev.of_node, "rs485-guard-ns", &guard)) {
                if (!of_property_read_u32(pdev->dev.of_node, "xlnx,baudrate", &baud))
                    guard = DIV_ROUND_UP_ULL(20ULL * NSEC_PER_SEC, baud);
                else
                    guard = 2000000;
            }
            pdata->dir_guard_ns = guard;

            /* start in RX direction */
            ulite_rs485_set_dir(pdata, false);
            pdata->dir_tx_active = false;

            hrtimer_init(&pdata->dir_timer, CLOCK_MONOTONIC, HRTIMER_MODE_REL);
            pdata->dir_timer.function = ulite_rs485_timer;

            dev_info(&pdev->dev,
                     "RS485: dir reg 0x%08x mask 0x%02x guard %uns\n",
                     dir_addr, pdata->dir_mask, pdata->dir_guard_ns);
        }
    }
#endif
```

DT 属性语义:

| 属性 | 必选 | 含义 | 缺省 |
|---|---|---|---|
| rs485-dir-reg | 开 RS485 必填 | FPGA 方向寄存器绝对地址 | 无(不带此属性 = 普通 UART) |
| rs485-dir-mask | 可选 | TX 置位/RX 清零的位 | 0x1(bit0) |
| rs485-guard-ns | 可选 | 显式指定守候时间 | 按 xlnx,baudrate 算 2 字符时间;再无则 2ms |
| xlnx,baudrate | 可选 | 仅用于 guard 计算 | 无 |

设计决定:

- 寄存器用 `devm_ioremap` 而非 `devm_request_mem_region`:0x60000000 区域已被 UIO(generic-uio)占用,request 会 -EBUSY;
- 映射失败 probe 直接失败(返回 -ENOMEM):宁可应用 open 报错,不静默丢发送能力;
- 属性名不带厂商前缀,本产品树内部使用;
- probe 成功即把方向初始化为 RX 并打印生效参数——开机方向确定,dmesg 可核查。

z7012s 当前节点(z7012s_ku_iot.dts):

```dts
uartlite_0@42c20000 {
    compatible = "xlnx,xps-uartlite-1.00.a";
    reg = <0x42c20000 0x10000>;
    interrupt-parent = <&ps7_scugic_0>;
    interrupts = <0 30 1>;
    clock = <100000000>;
    xlnx,baudrate = <460800>;        /* guard = 20bit/460800 = 43403ns */
    rs485-dir-reg = <0x60000020>;
    rs485-dir-mask = <0x1>;
};
```

上板核查点:dmesg 应出现 `RS485: dir reg 0x60000020 mask 0x01 guard 43403ns`。

---

## 5. 原始驱动代码逐段解析

### 5.1 uart_ops 全表(L476-497)

| ops | 实现 | 说明 |
|---|---|---|
| tx_empty | ulite_tx_empty (L280) | 读 STATUS.TXEMPTY;供 tcdrain/等发送用 |
| get_mctrl | ulite_get_mctrl (L292) | 恒回 CTS\|DSR\|CAR(IP 无 modem 线) |
| set_mctrl | ulite_set_mctrl (L297) | N/A |
| stop_tx | ulite_stop_tx (L302) | N/A(uartlite 挂起发送无硬件手段) |
| start_tx | ulite_start_tx (L307) | **RS485 置 TX 方向点** |
| stop_rx | ulite_stop_rx (L322) | 置 ignore_status_mask 丢后续数据(仿 !CREAD) |
| enable_ms | ulite_enable_ms (L329) | N/A;**3.14 serial_core 无条件调用,必须保留**(删了会 oops) |
| break_ctl | ulite_break_ctl (L334) | N/A |
| startup | ulite_startup (L339) | 见 §5.3 |
| shutdown | ulite_shutdown (L354) | 见 §4.6 |
| set_termios | ulite_set_termios (L369) | 见 §5.4 |
| type | ulite_type (L402) | 返回 "uartlite" |
| request_port / release_port / config_port / verify_port | L414-455 | 见 §5.5 |
| poll_get_char / poll_put_char | L457-474 | kgdb 轮询,CONFIG_CONSOLE_POLL 下编译 |

### 5.2 ulite_receive(L171-219)与 ulite_transmit(L221-247)

接收:一次读 1 字节。统计 icount.rx/parity/overrun/frame → 按 read_status_mask / ignore_status_mask 过滤 → `tty_insert_flip_char` 塞进 flip 缓冲,错误以独立 TTY_FRAME/TTY_OVERRUN 字符插入。返回 1 表示本轮干了活。

发送:同样一次只写 1 字节:

```c
static int ulite_transmit(struct uart_port *port, int stat)
{
    struct circ_buf *xmit = &port->state->xmit;

    if (stat & ULITE_STATUS_TXFULL)      /* FIFO 满,本轮停 */
        return 0;
    if (port->x_char) {                  /* SEND_CHAR 高优先级 */
        uart_out32(port->x_char, ULITE_TX, port);
        port->x_char = 0;
        port->icount.tx++;
        return 1;
    }
    if (uart_circ_empty(xmit) || uart_tx_stopped(port))
        return 0;

    uart_out32(xmit->buf[xmit->tail], ULITE_TX, port);
    xmit->tail = (xmit->tail + 1) & (UART_XMIT_SIZE-1);
    port->icount.tx++;

    /* wake up */
    if (uart_circ_chars_pending(xmit) < WAKEUP_CHARS)
        uart_write_wakeup(port);         /* 缓冲快空了,唤醒等写的进程 */
    return 1;
}
```

`uart_write_wakeup` 的作用:串行 core 用它协调写缓冲与写者——缓冲使用量低于 WAKEUP_CHARS 时唤醒可能在 sleep 等空间的写路径。

### 5.3 ulite_isr(L249-278)与 ulite_startup(L339-352)

```c
static irqreturn_t ulite_isr(int irq, void *dev_id)
{
    ...
    do {
        stat = uart_in32(ULITE_STATUS, port);
        busy  = ulite_receive(port, stat);
        busy |= ulite_transmit(port, stat);
        n++;
    } while (busy);
    /* [RS485 锚点,见 §4.5] */
    if (n > 1) {
        tty_flip_buffer_push(&port->state->port);
        return IRQ_HANDLED;
    } else {
        return IRQ_NONE;
    }
}
```

- 循环每轮重读 STATUS:收 1 字节或发 1 字节都算 busy,继续转;直到某轮既没收着也没发着(FIFO 满到收不进、或 xmit 空)退出。一次中断最多搬 ~16 字节(TXFULL 挡住);
- **ISR 不持 port->lock**(3.14 上游形态;主线上游后来才加锁修复),收发操作与用户上下文的串行化靠中断上下文本身 + 硬件 FIFO 状态自洽。RS485 锚点的无锁读即沿用此风格,风险见 §6.3;
- `IRQF_SHARED`(L343)要求"没干活就回 IRQ_NONE",内核据此统计幽灵中断;
- startup:请求中断 → `RST_RX|RST_TX` 复位双 FIFO → `CONTROL_IE` 开中断。波特率/格式不在 startup 配,IP 由 FPGA 综合固定。

### 5.4 ulite_set_termios(L369-400)

uartlite 硬件参数固定,termios 能配的只有错误过滤与超时:

- `read_status_mask`:决定哪些错误进 icount 统计(INPCK 时纳入 PARITY/FRAME);
- `ignore_status_mask`:决定哪些直接丢弃(IGNPAR、!CREAD);
- `uart_get_baud_rate(port, termios, old, 0, 460800)` + `uart_update_timeout`:只用来算读/写超时,不真改波特率。

### 5.5 端口资源四个 ops(L407-455)

| ops | 行为 |
|---|---|
| request_port (L414) | request_mem_region(16 字节) → ioremap → **大小端探测**:先按大端读 CONTROL、写 RST_TX、读 STATUS;TXEMPTY 读不到(TX FIFO 本应空)则换小端,把 `pdata->reg_ops` 从 `&uartlite_be` 改指 `&uartlite_le` |
| release_port (L407) | 逆操作 |
| config_port (L445) | 调 request_port 成功则 port->type = PORT_UARTLITE |
| verify_port (L451) | 恒 -EINVAL:禁止用户态改端口参数 |

大小端探测的顺序敏感性:探测代码第一件事就是设 `pdata->reg_ops`(L434),此后 uart_in32 才能用——这依赖 `port->private_data` 在 probe 的 assign 阶段就已指向 pdata。

### 5.6 ulite_assign(L637-691)与 ulite_release(L697-709)

assign 把一个硬件实例装进全局 `ulite_ports[ULITE_NR_UARTS]` 数组槽位:

```
id < 0          → 扫描找 mapbase==0 的空槽
槽被同地址复用   → 允许(重复 probe 同一实例)
槽被别的地址占   → -EBUSY
填 port 字段     → fifosize=16 / iotype=UPIO_MEM / ops=ulite_ops /
                  UPF_BOOT_AUTOCONF / private_data=pdata / pdata->port=port
uart_add_one_port → serial core 接管;失败则清 mapbase、private_data 恢复 NULL
```

`uart_add_one_port` 时因 UPF_BOOT_AUTOCONF 串行 core 会立刻调 config_port→request_port 做探测——**大小端探测发生在 add 期间**,这是 probe 里必须先分好 pdata 的原因。

release 是对称的 remove 路径:uart_remove_one_port → 清 mapbase。

### 5.7 console 部分(L503-610)

`CONFIG_SERIAL_UARTLITE_CONSOLE` 下提供 ttyUL 控制台:early 写走 `ulite_console_write`(关中断直写 FIFO),setup 用 mapbase 守卫判断设备是否已初始化,未初始化则临时 request_port。本板 bootargs 是 `console=ttyPS0`,此段不参与;且 console 写路径**不经过 dir 控制**(残留暴露,见 §6.4)。

### 5.8 模块装载(L814-858)

```
ulite_init:
    uart_register_driver(&ulite_uart_driver)    ← 注册 ttyUL 主设备号 204/187、nr=16
    platform_driver_register(&ulite_platform_driver) ← 匹配 of_match:
        "xlnx,opb-uartlite-1.00.b" / "xlnx,xps-uartlite-1.00.a"
→ 每个匹配的 DTS 节点触发一次 ulite_probe → 一个 ttyULn
```

---

## 6. serial_core 层解析(对象、调用链与锁契约)

以下行号来自 `build/zhengtaohe_ku_3_0_z7045_ku_v3/linux-3.14/drivers/tty/serial/serial_core.c`(z7045 与 z7012s 同为 3.14 内核,是同一份文件;z7012s overlay 树未改它)。

### 6.1 对象关系:uart_driver → uart_state → uart_port

```
uart_driver = ulite_uart_driver(uartlite.c:612)
   owner / driver_name="uartlite" / dev_name="ttyUL" / major=204 / minor=187 / nr=16
   │
   ├─ state[nr]:每个 ttyULn 一份 uart_state
   │     ├─ uart_port      ← ulite_ports[n](驱动填:fifosize/ops/irq/private_data)
   │     │     └─ private_data → uartlite_data(RS485 状态挂这里)
   │     ├─ xmit           ← TX 环形缓冲(open 时才分配一页 4KB)
   │     ├─ tty_port       ← port->mutex(open/close 串行化)、port->count、tty 指针
   │     └─ delta_msr_wait ← 等 modem 状态变化的等待队列
   └─ uart_register_driver → tty_register_driver → 生成 /dev/ttyULn
```

两个反向指针:`port->state` 反指 uart_state——所以 ulite_transmit 里写的是 `port->state->xmit` 而不是 `port->xmit`;`port->dev` 指向平台设备。

### 6.2 open/close 链路

```
open("/dev/ttyUL0")
  → uart_open(:1526)
      mutex_lock(port->mutex)          ← open/close/hangup 串行化的睡眠锁
      port->count++
      uart_startup(:193)
          ASYNC_INITIALIZED 已置 → 直接返回(多次 open 只初始化一次)
          uart_port_startup(:129)
              首次分配 xmit 缓冲页(get_zeroed_page,UART_XMIT_SIZE=PAGE_SIZE)
              ops->startup(:154)       ← 无 port->lock!
      mutex_unlock
      tty_port_block_til_ready         ← 等 DCD;ulite_get_mctrl 恒回 CAR,
                                          所以这一步不会阻塞
close()
  → uart_close(:1309) → uart_shutdown(:223)
      HUPCL 时 uart_clear_mctrl(DTR|RTS)(uartlite 无 modem 线,空转)
      uart_port_shutdown(:1466)
          ops->shutdown(:1483)         ← 无 port->lock(ulite_shutdown 用
                                          阻塞 hrtimer_cancel 因此安全)
          synchronize_irq(:1488)       ← 等 ISR 在所有 CPU 上跑完
      释放 xmit 页
```

port->mutex 是关系锁,由 serial_core 持有;ulite_startup / ulite_shutdown 内不自旋,是契约要求(见 §6.8)。

### 6.3 write 链路:两次进锁

```c
/* uart_write :490-531 —— 生产者:成块拷贝 */
spin_lock_irqsave(&port->lock, flags);            /* :514 第一次进锁 */
while (1) {
    c = CIRC_SPACE_TO_END(head, tail, UART_XMIT_SIZE);
    ...memcpy(circ->buf + head, buf, c)...        /* 用户数据成块拷入 xmit */
}
spin_unlock_irqrestore(&port->lock, flags);       /* :527 */

uart_start(tty);                                  /* :529 */
/* uart_start :97-106 —— 触发者:锁内调 start_tx */
spin_lock_irqsave(&port->lock, flags);            /* 第二次进锁 */
__uart_start(tty);
    /* __uart_start :92-94 */
    if (!uart_circ_empty(&state->xmit) && ... && !tty->stopped)
        port->ops->start_tx(port);                /* ulite_start_tx */
spin_unlock_irqrestore(&port->lock, flags);
```

拆成两段的意图:拷贝量可能很大(最多 4KB),持锁时间应尽量短;"碰硬件"的 start_tx 单独持锁做。对 uartlite 的实际效果:start_tx 每次只发 1 字节(uartlite.c:319),write 的数据主体由后续 TXEMPTY 中断在 ISR 里续传搬运。

x_char 高优先级旁路:uart_send_xchar(:587)置 `port->x_char` 后同样**持锁**调 start_tx(:598-599)。ulite_transmit(uartlite.c:228)里 x_char 优先于 xmit 数据,对应的就是这条流控字符通道。

### 6.4 read 链路

ISR → ulite_receive → tty_insert_flip_char → 循环退出后 tty_flip_buffer_push(uartlite.c:273)→ 行规程(n_tty)→ read() 从行规程队列取数据。read() 全程不回硬件、不碰 port->lock——读侧的同步由 flip 缓冲承担。

### 6.5 唤醒与流控

- **WAKEUP_CHARS = 256**(include/linux/serial_core.h:243):xmit 积压低于它时,ulite_transmit 调 uart_write_wakeup(uartlite.c:243-244)→ tty_wakeup(serial_core.c:65-74)唤醒在 write() 里等空间的进程——环形缓冲回收驱动写者推进的机制;
- throttle:uart_throttle(:605)优先调 ops->throttle(uartlite 没实现该 ops),退化路径是发 STOP_CHAR(走 x_char 通道)或清 RTS(uartlite 无 RTS,无效)。uartlite 口基本不参与流控。

### 6.6 TIOCOUTQ / tcdrain 的盲区(用户态盲等的根源)

```
TIOCOUTQ      → uart_chars_in_buffer(:545) = uart_circ_chars_pending(xmit)
tcdrain       → uart_wait_until_sent(:1424) 轮询 ops->tx_empty
TIOCSERGETLSR → uart_get_lsr_info(:924) = tx_empty + 软件修正
```

三者都只覆盖软件层:xmit 环形缓冲、TX FIFO(TXEMPTY),**看不到移位寄存器**;uartlite 又没实现 chars_in_buffer ops。所以 write 返回后即使用户态轮询 TIOCOUTQ 到 0,硬件仍可能还在发最后 ~17 字节(FIFO 16 + 移位 1)。§4.1 动机第 1 条"只能盲等整帧时间"的机制根源就在这——serial_core 没有给用户态提供"硬件真正发完"的观测通道。

### 6.7 超时计算:uart_update_timeout

ulite_set_termios(uartlite.c:396-397)调 uart_get_baud_rate + uart_update_timeout(serial_core.c:261-308):

```c
bits = 每字符位数(CS8 → 10)+ 停止位 + 校验位;
port->timeout = (HZ * bits * port->fifosize) / baud + HZ/50;   /* +20ms 余量 */
```

它只决定 tty 层读/写等待的超时,与硬件波特率无关(uartlite 波特率由 FPGA 综合固定)。

### 6.8 锁契约总表(行号证据)

| uart_ops | serial_core 调用点 | 调入时锁状态 | uartlite 对应实现 |
|---|---|---|---|
| start_tx | uart_start:104 / uart_send_xchar:599 / uart_stop:83 | **port->lock 持有** | ulite_start_tx 不再拿锁 |
| stop_tx | uart_stop:83 | **port->lock 持有** | ulite_stop_tx 空 |
| get_mctrl | uart_tiocmget(:946,锁内) | **port->lock 持有** | ulite_get_mctrl 恒常量 |
| tx_empty | uart_get_lsr_info:930 / uart_wait_until_sent:1424 | 无锁,驱动自持 | ulite_tx_empty:285 自带 spin_lock |
| set_termios | uart_change_speed(:427,无锁调) | 无锁,驱动自持 | ulite_set_termios:375 自带 spin_lock |
| startup | uart_port_startup:154 | 仅 port->mutex | ulite_startup 不持锁 |
| shutdown | uart_port_shutdown:1483 | 仅 port->mutex | ulite_shutdown:360 阻塞 hrtimer_cancel |

规则:**持锁调入的 ops,驱动内再拿锁 = 自旋死锁**(spin 不可递归);**无锁调入的 ops,驱动必须自己拿**,否则 xmit/寄存器访问失去串行化。同一个文件里 tx_empty 自持锁而 start_tx 不持锁,不是风格不统一,是契约差异。

### 6.9 ISR 无锁循环在本板为何安全

3.14 上游的 ulite_isr 收发循环不持 port->lock(4.14 参考版已有 ISR 持锁修复,3.14 还没有)。UP 配置下,持锁路径全部 spin_lock_irqsave 关中断,ISR 与进程上下文天然互斥,无锁循环成立。本板 DTS 把 CPU1 注释掉了(z7012s_ku_iot.dts "remove SMP"),单核满足前提;若将来开 SMP,ISR 与 write 路径的 transmit 会成为真竞态,届时应对齐 4.14 的做法(ISR 循环加锁)。

---

## 7. dir 控制的并发与不变式分析

### 7.1 两条不变式

1. **方向寄存器的 mask 位 == dir_tx_active 的影子**:凡修改其一,必在 port->lock 下同时修改其二(probe 时序除外,那时中断未注册、无并发方);
2. **锚点无锁读是唯一例外**:ISR 读的 `stat` 可能是循环中最后一次读的旧值。最坏结果是守候晚一拍启动(多占 TX 几个字符时间),由回调锁内复查自愈,不会反向出错。

### 7.2 竞态场景逐个分析

| 场景 | 时序 | 结果 |
|---|---|---|
| 背靠背 write,旧守候未到期 | start_tx 先于定时器到期,try_to_cancel 成功 | 旧定时器消失,干净重来 |
| 回调正在跑(另一核),start_tx 进来 | try_to_cancel 失败返回;回调随后拿锁复查,看到 TXEMPTY=0 或 xmit 非空 | 保持 TX,tx_active 置回 true,不出错 |
| 回调已清完方向,start_tx 才拿锁 | start_tx 重新置 TX | 正常,响应等下一轮 |
| 新帧发送期间旧定时器到期 | 回调锁内复查:TXEMPTY=0(FIFO 在填)或 xmit 非空 | 保持 TX;该帧的 TXEMPTY 中断会重新锚定守候 |
| ISR 锚点与 hrtimer_start 竞态 | hrtimer_start 对运行中定时器重排到期 | 安全,由 hrtimer 框架保证 |
| close 与回调竞态 | shutdown 不持锁,用阻塞 hrtimer_cancel 等回调结束后再清方向 | 方向归 RX,不悬空 |

hrtimer 与 port->lock 无 AB-BA 死锁:3.14 hrtimer 框架执行回调前会先释放 base 锁,回调内部只拿 port->lock;反向的 start_tx 持锁只用非阻塞 try_。两个方向都不会互等。

### 7.3 残留暴露(继承自参考实现,评估为理论窗口)

1. **单字节移位窗口**:start_tx 与"即将到期的回调"在守候瞬间竞态,可能存在清方向后立即重置 TX 的短暂抖动——最坏是方向比特闪一拍,不丢字节;
2. **console/kgdb 写绕过 dir**:console=ttyUL 的板上会挂;本板 console=ttyPS0,不可达。

### 7.4 与 fmql45 参考实现的一个差异(修正)

fmql45 4.14 版的 `ulite_rs485_timer` **确认发完分支只清了 dir_tx_active 标志,没有写寄存器清方向**——它靠用户态 `pa_set_rs485_dir(RX)`(~52ms 后)兜底才没暴露,但设计文档的验收项"发送后 2~3ms 内寄存器回 0"实际过不了。z7012s 没有用户态兜底,若照抄会导致 DE 永停 TX、端口聋。移植时补了 `else { ulite_rs485_set_dir(pdata, false); }` 分支。fmql45 树同位置存在同样问题,待修。

---

## 8. 数据流全景

### 8.1 一次 RS485 事务(写 + 读应答)

```
应用 write()                          内核                                FPGA 0x60000020
────────────                        ────                                ──────────────
write() ─────► uart_write 拷入 xmit
               uart_start(持 port->lock)
               start_tx:
                 try_to_cancel ─┐
                 tx_active=true │
                 set_dir(TX) ───┼──────────────────────────────► bit0 置 1 (TX)
                 transmit 塞首字节
ISR(续传循环,至 xmit 空)
               TXEMPTY → 锚点:起 hrtimer(43403ns)
                              │ 末字节出 FIFO(移位寄存器 ~21.7µs)
                              │ 守候到期,锁内复查:TXEMPTY ✓ xmit 空 ✓
               回调: set_dir(RX) ─────────────────────────────► bit0 清 0 (RX)
应用 read() ◄── RXVALID 中断 ← 应答进 RX FIFO ← ulite_receive → flip 缓冲 → 行规程
```

### 8.2 上下文与锁分布

| 执行点 | 上下文 | port->lock | dir 操作 |
|---|---|---|---|
| probe DT 初始化 | 进程 | 无 | 置 RX(开机方向) |
| start_tx (L307) | 进程(write 系统调用) | 持有(串行 core) | try_cancel + 置 TX |
| ulite_isr (L249) | 硬中断 | 不持有(3.14 上游形态) | 无锁锚点 |
| hrtimer 回调 (L142) | hrtimer 软上下文 | 持有 | 复查后置 TX 或清 RX |
| shutdown (L354) | 进程(close) | 不持有 | 阻塞 cancel + 置 RX |

### 8.3 无属性退化为普通 UART

`dir_base == NULL` 时,start_tx/ISR/shutdown 的 dir 块全部被 `if (pdata->dir_base)` 短路,hrtimer 从未初始化也从未启动。对其它 uartlite 口的唯一可见变化是 reg_ops 从"private_data 直接存函数指针"变成"经 pdata 转一手"——行为完全一致。

---

## 9. 移植适配点备忘(4.14 → 3.14)

| 项 | 处理 |
|---|---|
| uartlite_data | 引入精简版:去掉 clk/PM 字段,reg_ops 非 const |
| private_data 语义 | 原存 reg_ops 指针 → 改存整个 pdata;7 处使用点(uart_in32/out32、request_port 端探测、assign、isr、start_tx、shutdown、probe)全适配 |
| ISR 锁 | 保留 3.14 无锁循环风格(4.14 参考版有 ISR spinlock 修复,3.14 上游没有,不引入) |
| enable_ms | 保留空实现(3.14 serial_core L1068/L1497 无条件调用,NULL 会 oops) |
| earlycon | 3.15+ 才有,不移植 |
| IRQF_TRIGGER_RISING | 用 3.14 原版 IRQF_SHARED,DT 的 interrupts 三元组不变 |
| 守候回调 | 补 else 分支写寄存器清方向(§7.4) |

## 10. 验证与回归

```
静态:   交叉编译零告警(借 z7045 同版本 3.14 build 树单文件验证)
上板:   dmesg 出现 "RS485: dir reg 0x60000020 mask 0x01 guard 43403ns"
        devmem 0x60000020:发送后 ~43µs+移位时间内回 0
        回归:无属性的其它 uartlite 口行为不变
```
