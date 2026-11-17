## 📂 必读源码清单

| 文件路径(相对 kernel-5.10) | 行数 | 作用 |
|---|---|---|
| `Documentation/filesystems/sysfs.rst` | 415 | 官方文档,属性文件规范的第一手出处 |
| `include/linux/kobject.h` | 263 | kobject/kset/ktype 定义与接口(按 §5 分档查阅) |
| `include/linux/kref.h` | 113 | 引用计数原语 kref |
| `lib/kobject.c` | 1148 | kobject 核心实现、`dynamic_kobj_ktype`、`kobj_sysfs_ops` |
| `include/linux/sysfs.h` | 636 | `struct attribute`、`__ATTR` 系宏 |
| `include/linux/device.h` | 965 | `struct device_attribute`、`DEVICE_ATTR` 系宏(当字典查) |
| `drivers/base/core.c` | 4679 | `device_add()`、`dev_attr_show` 派发、`device_release`(选读) |
| `drivers/base/bus.c` | 1201 | `bus_register()`(§11 选读) |
| `drivers/base/class.c` | 592 | `class_register()`(§11 选读) |
| `samples/kobject/kobject-example.c` | 144 | 独立 kobject 官方示例(§5 路径 C 的样板) |
| `samples/kobject/kset-example.c` | 288 | 子系统作者模板:自定义 ktype + kset(§2/§4) |
| `drivers/misc/isl29020.c` | 228 | 真实驱动走读实例:I2C 光照传感器(§9) |
| `drivers/xen/xen-balloon.c` | 270 | `dev_ext_attribute` 零回调实例(§6) |
| `drivers/thermal/thermal_sysfs.c` | 1015 | 动态属性实例:运行期组装属性组(§6) |
| `drivers/gpio/gpiolib-sysfs.c` | 849 | gpio 子系统 /sys/class/gpio 实现(§13 案例精读) |
| `fs/sysfs/file.c` | 764 | show/store 调用链(§10 排障用) |

---

# 第一部分:核心概念——目录从哪来、行为谁定义

§1~§4 四个概念各占一节,每节固定节奏:**概念讲解 → 用哪些接口(带代码) → 用户态怎么交互**;§5 把三条创建路径与接口分档汇总。

## §1 kobject:对象在 /sys 的户口

`struct kobject` 定义于 `include/linux/kobject.h`。先看清字段——后面创建与使用代码里的每个参数,填的就是这些字段。

```c
struct kobject {
    const char        *name;
    struct list_head  entry;
    struct kobject    *parent;
    struct kset       *kset;
    struct kobj_type  *ktype;
    struct kernfs_node *sd;
    struct kref       kref;
    unsigned int state_initialized:1;
    unsigned int state_in_sysfs:1;
    unsigned int state_add_uevent_sent:1;
    unsigned int state_remove_uevent_sent:1;
    unsigned int uevent_suppress:1;
};
```

| 字段 | 作用 |
|---|---|
| `name` | 目录名 |
| `entry` | 挂进所属 kset 链表的节点(对应 `kset.list`) |
| `parent` | 父 kobject——目录挂载位置的决定者之一 |
| `kset` | 所属集合——决定默认父目录与 uevent 口径(§2) |
| `ktype` | 行为表指针——释放方式、回调派发、默认属性全在这(§4) |
| `sd` | 指向 sysfs 中本对象的目录节点(内核注释:sysfs directory entry),通向文件系统的把手 |
| `kref` | 引用计数(生灭模型见下文) |
| `state_*` 位 | 是否已初始化 / 已上树 / 已发过 add、remove 事件;`uevent_suppress` 可抑制事件 |

一句话:`parent`/`kset` 决定**目录在哪**,`ktype` 决定**行为如何**,`sd` 接通文件系统,`kref` 管生死。

### 引用计数:对象的生灭模型

一句话:**内核对象没有"删除"操作,只有"最后一个引用释放时销毁"。** 驱动开发中处处依赖这一模型:

- 设备结构体在 `open()` 持有文件描述符期间不允许释放——fd 即引用;
- 模块卸载报 "Module xxx is in use"——存在未归还的引用。

驱动作者使用引用计数只需要三个接口(include/linux/kref.h):

```c
/* kref_init —— 初始化引用计数
 * 入参:kref 嵌入自有结构体的 kref 成员
 * 出参:无(void)
 * 作用:计数置 1,代表创建者持有的那份引用
 */
void kref_init(struct kref *kref);

/* kref_get —— 引用计数加 1
 * 入参/出参:同上
 * 作用:长期持有对象时调用(open、启动在途操作);只要 get 过就必须配对 put
 */
void kref_get(struct kref *kref);

/* kref_put —— 引用计数减 1
 * 入参:kref    目标 kref
 *      release 计数归零时执行的释放回调,负责 kfree 整个外层结构体
 * 出参:归零并调用了 release 返回 1,否则 0
 * 作用:用完归还;最后一次 put 触发对象销毁
 */
int kref_put(struct kref *kref, void (*release)(struct kref *kref));
```

使用:

```c
struct my_dev {
    struct kref ref;          /* ① 嵌入自己的结构体 */
    ...
};

/* ② 归零时被调用,负责释放 */
static void my_dev_release(struct kref *ref)
{
    struct my_dev *dev = container_of(ref, struct my_dev, ref);
    kfree(dev);
}

kref_init(&dev->ref);                     /* 初始化为 1 */
kref_get(&dev->ref);                      /* 长期持有时获取(open、在途操作) */
kref_put(&dev->ref, my_dev_release);      /* 用完归还;最后一次 put 触发 release */
```

设备模型提供了现成包装 `get_device(dev)` / `put_device(dev)`,内部对 `dev->kobj` 做引用操作。release 回调如何被派发属于内核核心实现,不在本篇范围。

### 创建和使用:一个独立目录

不依附任何设备的场景(模块级配置、调试接口),用 `kobject_create_and_add` 建独立目录。

接口(include/linux/kobject.h,实现于 lib/kobject.c):

```c
/* kobject_create_and_add —— 创建动态 kobject 并挂入 sysfs
 * 入参:name   目录名,即 /sys 下出现的目录名
 *      parent 父 kobject,决定挂载位置;常用 kernel_kobj(/sys/kernel)等,见下文要点
 * 出参:成功返回已上树的 kobject(引用计数为 1);失败返回 NULL
 * 作用:kzalloc + kobject_init(挂内置 dynamic_kobj_ktype)+ kobject_add 三步合一,
 *      返回时目录已出现在 /sys;释放由 kobject_put 归还引用
 */
struct kobject *kobject_create_and_add(const char *name, struct kobject *parent);

/* kobject_put —— 归还一个 kobject 的引用
 * 入参:kobj 目标 kobject
 * 出参:无(void)
 * 作用:引用计数减 1,归零时调 ktype->release 销毁对象、目录从 /sys 消失;
 *      与 kobject_create_and_add 配对调用
 */
void kobject_put(struct kobject *kobj);
```

使用:

```c
static struct kobject *example_kobj;

/* 模块 init:创建目录,parent 参数决定挂载位置 → /sys/kernel/kobject_example/ */
example_kobj = kobject_create_and_add("kobject_example", kernel_kobj);
if (!example_kobj)
    return -ENOMEM;

/* 目录当前是空的;往里建属性文件见 §5 路径 C */

/* 模块 exit:归还创建时持有的引用;归零后目录消失 */
kobject_put(example_kobj);
```

要点:

1. `parent` 参数决定目录挂载位置;常用父节点 `kernel_kobj`(/sys/kernel)、`mm_kobj`、`power_kobj`、`firmware_kobj`,均定义于 `include/linux/kobject.h`;
2. `kobject_create_and_add` 内部挂好内置的 `dynamic_kobj_ktype`(§4"由谁挂上"),故 put 归零后内存会被正确释放——引用计数模型的落点;
3. **遗漏 `kobject_put` 会导致模块卸载后目录残留、内存泄漏**;
4. 真实用户:`drivers/hid/wacom_sys.c`(/sys/kernel/wacom/)、`drivers/block/rnbd/`(模块级配置)。

用户态视角(insmod 后):

```text
# ls -d /sys/kernel/kobject_example
/sys/kernel/kobject_example
# rmmod 后,目录随 kobject_put 引用归零而消失
```

## §2 kset:同类 kobject 的集合

```c
struct kset {
    struct list_head list;       /* 收纳所有子 kobject(经 kobject.entry 挂入) */
    spinlock_t       list_lock;
    struct kobject   kobj;       /* 自身也是一个 kobject,故也是一个目录 */
    const struct kset_uevent_ops *uevent_ops;  /* 子对象 uevent 的统一口径(§12) */
};
```

kset 对子 kobject 的两个作用:

1. **归属**:kobject 初始化时不指定 parent、只指定 kset,目录自动挂到 kset 之下(`samples/kobject/kset-example.c` 注释:"will be placed beneath that kset automatically");
2. **uevent 口径**:kobject 发 uevent 时沿所属 kset 的 `uevent_ops` 统一过滤、补充环境变量(§12 展开)。

### 创建和使用:子对象自动挂靠

接口(include/linux/kobject.h,实现于 lib/kobject.c):

```c
/* kset_create_and_add —— 创建 kset 并注册(内嵌 kobj 随之上树)
 * 入参:name        集合目录名
 *      u           子对象 uevent 的过滤/环境变量口径(uevent_ops),可为 NULL
 *      parent_kobj 集合目录的挂载位置
 * 出参:成功返回 kset;失败返回 NULL
 * 作用:创建集合目录;子 kobject 指定 .kset 后自动挂到该目录之下
 */
struct kset *kset_create_and_add(const char *name,
                                 const struct kset_uevent_ops *u,
                                 struct kobject *parent_kobj);

/* kobject_init_and_add —— 初始化自有结构体内嵌的 kobject 并上树
 * 入参:kobj   嵌入自有结构体的 kobject 成员
 *      ktype  行为表(release/sysfs_ops/default_groups),此路线必须自备
 *      parent 父对象;传 NULL 时挂靠位置由 kobj->kset 决定
 *      fmt    目录名格式串(printf 风格)
 * 出参:成功 0;失败负错误码
 * 作用:"静态嵌入 + 自定义 ktype"路线的上树接口,§4 模板的核心调用
 */
int kobject_init_and_add(struct kobject *kobj, struct kobj_type *ktype,
                         struct kobject *parent, const char *fmt, ...);
```

使用:

```c
/* 创建:在 /sys/kernel/ 下出现目录 kset_example */
static struct kset *example_kset;

example_kset = kset_create_and_add("kset_example", NULL, kernel_kobj);

/* 使用:子 kobject 初始化前把 kset 成员指过去;
   parent 传 NULL,目录自动挂到该 kset 之下 */
foo->kobj.kset = example_kset;
retval = kobject_init_and_add(&foo->kobj, &foo_ktype, NULL, "%s", name);
```

`kobject_init_and_add` 是"静态嵌入自有结构体 + 自定义 ktype"路线的底层接口,完整模板在 §4。驱动作者日常不碰 kset——需要给一批同源对象一个统一目录、统一事件口径时才用,一般是子系统核心的活。

用户态视角:

```text
# ls /sys/kernel/kset_example/
bar  baz            ← 每个 foo_obj 一个子目录,自动挂靠到 kset 下
```

## §3 属性结构与宏体系

从下往上看三层,各管一件事:

```c
/* include/linux/sysfs.h — struct attribute */
struct attribute {
    const char *name;
    umode_t     mode;        /* 0444 / 0644 ... */
};

/* include/linux/device.h — struct device_attribute */
struct device_attribute {
    struct attribute attr;
    ssize_t (*show)(struct device *dev, struct device_attribute *attr, char *buf);
    ssize_t (*store)(struct device *dev, struct device_attribute *attr,
                     const char *buf, size_t count);
};

/* include/linux/kobject.h — struct kobj_attribute */
struct kobj_attribute {
    struct attribute attr;
    ssize_t (*show)(struct kobject *kobj, struct kobj_attribute *attr, char *buf);
    ssize_t (*store)(struct kobject *kobj, struct kobj_attribute *attr,
                     const char *buf, size_t count);
};
```

- `struct attribute`:只有名字和权限,是所有属性文件的最小描述;
- `struct device_attribute`:在 `attribute` 基础上增加带 `dev` 参数的回调,属性挂在设备目录下时使用;
- `struct kobj_attribute`:与 `device_attribute` 同构,回调第一个参数换为 `kobject`,属性挂在独立 kobject 目录下时使用(§5 路径 C);
- 中间层 `struct sysfs_ops`(通用 show/store 签名)是内核内部的派发接口,驱动作者不直接接触,§4 派发链会看到它的位置。

### DEVICE_ATTR 系宏:结构体初始化的语法糖

手写一个 `struct device_attribute` 并填好四个成员完全可行;宏只是把重复劳动包掉(`include/linux/device.h`):

```c
#define DEVICE_ATTR(_name, _mode, _show, _store) \
    struct device_attribute dev_attr_##_name = __ATTR(_name, _mode, _show, _store)

/* 展开到最底层(include/linux/sysfs.h — __ATTR) */
#define __ATTR(_name, _mode, _show, _store) {    \
    .attr = { .name = __stringify(_name), .mode = _mode }, \
    .show = _show, .store = _store, }
```

一段典型使用:

```c
static DEVICE_ATTR_RW(threshold);
/* 展开为:
   struct device_attribute dev_attr_threshold = {
       .attr  = { .name = "threshold", .mode = 0644 },
       .show  = threshold_show,
       .store = threshold_store,
   }; */
static DEVICE_ATTR_RW(enable);
```

后续 §4 派发链中内核持有的 `&dev_attr_threshold.attr`,即这个宏生成的全局变量。

要点:

1. 宏声明了一个**全局变量** `dev_attr_xxx`,创建属性时把该变量地址传给 API;
2. 文件名即宏参数本身(`__stringify` 仅做参数字符串化);
3. 常用变体采用**命名约定**:回调函数名固定为 `xxx_show` / `xxx_store`;
4. `__ATTR` 对 `device_attribute` 与 `kobj_attribute` 通用——两者的 `.attr/.show/.store` 字段名对齐,故 §5 路径 C 直接用它声明 `kobj_attribute`。

| 宏 | 权限 | 回调约定 |
|---|---|---|
| `DEVICE_ATTR_RO(xxx)` | 0444 | 仅 `xxx_show` |
| `DEVICE_ATTR_WO(xxx)` | 0200 | 仅 `xxx_store` |
| `DEVICE_ATTR_RW(xxx)` | 0644 | `xxx_show` + `xxx_store` |
| `DEVICE_ATTR(name, mode, show, store)` | 自定义 | 自定义(旧代码风格) |

用户态对应关系:宏参数名 = 文件名;`cat` 该文件触发 `xxx_show`,`echo` 写入触发 `xxx_store`——以上面的 `dev_attr_threshold` 为例,`cat .../threshold` 触发 `threshold_show`,`echo 200 > .../threshold` 触发 `threshold_store`。

## §4 kobj_type:一类对象的行为表

```c
struct kobj_type {
    void (*release)(struct kobject *kobj);          /* 引用归零时怎么释放 */
    const struct sysfs_ops *sysfs_ops;              /* show/store 怎么派发 */
    struct attribute **default_attrs;               /* 已废弃,用 default_groups */
    const struct attribute_group **default_groups;  /* 自动创建的默认属性组 */
    ...
};
```

ktype 不占目录,是一张行为表:对象的释放方式(release)、show/store 的派发(sysfs_ops)、目录下自动出现的文件(default_groups)全在这里。§3 已看过两种属性结构,本节把 ktype 一次讲清:行为表由谁挂上、`release` 如何决定释放、`sysfs_ops` 如何把一次 cat 送到驱动回调、何时需要自定义。

### 由谁挂上

驱动作者**从不手写 ktype**——所走的每条创建路径都由内核预先挂好:

| 创建路径 | 挂上的 ktype | 出处 |
|---|---|---|
| `device_register()` / `DEVICE_ATTR` | `device_ktype`(release=`device_release`,ops=`dev_sysfs_ops`) | drivers/base/core.c |
| `kobject_create_and_add()` | `dynamic_kobj_ktype`(release=`dynamic_kobj_release` 即 `kfree(kobj)`,ops=`kobj_sysfs_ops`) | lib/kobject.c |

`kobject_put()` 之后内存能被正确释放,释放方式就写在 ktype 的 `release` 字段中。

### 派发链:一次 cat 如何到达驱动的 show

sysfs 核心只认通用签名 `sysfs_ops->show(kobj, attr, buf)`,不认识 `device_attribute`。桥接由设备模型的胶水函数完成(drivers/base/core.c — `dev_attr_show`):

```c
static ssize_t dev_attr_show(struct kobject *kobj, struct attribute *attr,
                 char *buf)
{
    struct device_attribute *dev_attr = to_dev_attr(attr);  /* container_of 还原外层结构体 */
    struct device *dev = kobj_to_dev(kobj);                 /* kobject 反查 device */
    ssize_t ret = -EIO;

    if (dev_attr->show)
        ret = dev_attr->show(dev, dev_attr, buf);           /* 调用驱动作者的 show */
    if (ret >= (ssize_t)PAGE_SIZE)
        printk("dev_attr_show: %pS returned bad count\n", dev_attr->show);
    return ret;
}
```

以 `cat` 一个设备属性 `threshold` 为例走一遍:

```
cat /sys/devices/<拓扑>/xxx/threshold
  → sysfs 核心: ktype->sysfs_ops->show(kobj, attr, buf)        通用签名
      → dev_attr_show: container_of(attr) 还原 dev_attr_threshold  §3 宏生成的全局变量
      → dev_attr->show(dev, dev_attr, buf)                     函数指针即驱动回调
          → threshold_show(dev, attr, buf)                     驱动作者的回调代码
```

派发机制即 `container_of`:创建属性组时传入的 `&dev_attr_threshold.attr` 被内核原样持有,cat 时原样归还,`container_of` 从 `.attr` 成员倒推出外层的 `device_attribute`,其中的 `.show` 指针即驱动作者的回调。独立 kobject 路线相同(lib/kobject.c — `kobj_attr_show` 对 `struct kobj_attribute` 做 `container_of`)——这也是 §3 两种属性类型必须同构的原因。

排障价值:函数调用栈中出现 `dev_attr_show`,即处于"sysfs 核心 → 驱动回调"的过渡点。

用户态对应关系:一次完整的 cat 触发一次 show、一次 echo 触发一次 store;缓冲与长度的细节规则见 §10。

### 何时需要自定义:子系统核心的完整模板

仅子系统核心开发(把 kobject 嵌入自有结构体的框架代码)需要自定义 ktype,官方模板 `samples/kobject/kset-example.c`:

```c
struct foo_obj {
    struct kobject kobj;      /* ① kobject 静态嵌入自有结构体 */
    int foo;
    ...
};

/* ② 自定义 ktype:释放方式 + 派发 ops + 默认属性 */
static struct kobj_type foo_ktype = {
    .sysfs_ops      = &foo_sysfs_ops,      /* 自写 show/store 派发 */
    .release        = foo_release,         /* kfree 整个 foo_obj */
    .default_groups = foo_default_groups,  /* 目录下自动出现的文件 */
};

static struct foo_obj *create_foo_obj(const char *name)
{
    struct foo_obj *foo;
    int retval;

    foo = kzalloc(sizeof(*foo), GFP_KERNEL);
    /* ③ 初始化并上树:parent 传 NULL,kset 成员已在 §2 指好,目录自动挂到 kset 下 */
    foo->kobj.kset = example_kset;
    retval = kobject_init_and_add(&foo->kobj, &foo_ktype, NULL, "%s", name);
    /* ④ 子系统作者必须自己发 ADD 事件——场景一 device_register 会替设备作者发,这里没人替你发 */
    kobject_uevent(&foo->kobj, KOBJ_ADD);
    return foo;
}
```

设备驱动作者手写 ktype 的次数为 0。

相关报错:若设备未设置 release,`device_release()`(drivers/base/core.c)会打印警告 `Device 'xxx' does not have a release() function, it is broken and must be fixed`——该警告属于框架使用者的 bug,无需设备驱动作者编写 ktype。

至此三个结构接成一体:

```
kset  (也是目录;list 收纳子对象;uevent_ops 统一事件口径)
 └─ kobject (目录 + 引用计数;parent/kset 定位置,ktype 定行为,sd 接 sysfs)
     └─ ktype (不占目录:release + sysfs_ops + default_groups)
```

## §5 三种创建路径与 kobject.h 接口分档

前四节把对象(kobject/kset)与行为(ktype)分别讲透;写驱动时首先要选的是**属性文件挂到哪种目录上**。三条路径,对应 kobject 的三种来路。

### 路径 A/B:设备属性——挂在已注册设备的目录下(最常见)

前提是设备已注册:`device_register(dev)` 内部完成 kobject 初始化上树,目录挂到 `/sys/devices/...` 真实拓扑,ktype 挂内置 `device_ktype`,add/remove uevent 自动发送(§12)。驱动作者的 probe 在这条线末端运行,在设备目录下建属性文件。

**路径 A:单文件,逐个创建/删除**

| 接口 | 作用 |
|---|---|
| `device_create_file(dev, attr)` | 在设备目录创建一个属性文件 |
| `device_remove_file(dev, attr)` | 删除属性文件 |

接口(include/linux/device.h):

```c
/* device_create_file —— 在设备目录下创建一个属性文件
 * 入参:device 目标设备,文件出现在它的 /sys 目录下
 *      entry  DEVICE_ATTR 系宏生成的 device_attribute 地址(&dev_attr_xxx)
 * 出参:成功 0;失败负错误码
 * 作用:单个属性文件的创建
 */
int device_create_file(struct device *device,
                       const struct device_attribute *entry);

/* device_remove_file —— 删除一个属性文件
 * 入参:dev/attr 同上,必须与创建时一致
 * 出参:无(void)
 * 作用:与 device_create_file 配对,remove 路径调用
 */
void device_remove_file(struct device *dev,
                        const struct device_attribute *attr);
```

使用:

```c
static int my_probe(struct platform_device *pdev)
{
    int ret = device_create_file(&pdev->dev, &dev_attr_threshold);
    if (ret)
        return ret;
    ret = device_create_file(&pdev->dev, &dev_attr_enable);
    if (ret) {
        device_remove_file(&pdev->dev, &dev_attr_threshold);  /* 失败必须回滚 */
        return ret;
    }
    return 0;
}
```

缺点:多属性时逐个调用,probe 失败回滚需逐个删除,容易遗漏——实际项目首选路径 B。

**路径 B:属性组,一行建全(实际项目首选)**

接口(include/linux/sysfs.h):

```c
/* sysfs_create_group —— 把一个属性组整组建成文件
 * 入参:kobj 目标目录的 kobject;设备属性场景传 &dev->kobj
 *      grp  attribute_group,其 .attrs 指针数组以 NULL 结尾
 * 出参:成功 0;失败负错误码
 * 作用:一行建全组内所有文件;组内任一文件建失败整体回滚
 */
int sysfs_create_group(struct kobject *kobj,
                       const struct attribute_group *grp);

/* sysfs_remove_group —— 删除整组文件
 * 入参:同上,必须传创建时的同一个 grp
 * 出参:无(void)
 * 作用:与 sysfs_create_group 配对,remove 路径一行删全
 */
void sysfs_remove_group(struct kobject *kobj,
                        const struct attribute_group *grp);
```

使用:

```c
static struct attribute *my_attrs[] = {
    &dev_attr_threshold.attr,
    &dev_attr_enable.attr,
    NULL                                    /* 必须以 NULL 结尾 */
};
static const struct attribute_group my_group = {
    .attrs = my_attrs,
};

sysfs_create_group(&pdev->dev.kobj, &my_group);   /* probe 中一行建全 */
sysfs_remove_group(&pdev->dev.kobj, &my_group);   /* remove 中一行删全 */
```

注意第一个参数:目标是设备的 kobject(`dev.kobj`),这是驱动作者少数直接接触 `kobj` 字段的场合。

属性组的进阶用法:`device_create_with_groups()` 或设备类型的 `.dev_groups` 字段可以把属性组挂到设备注册流程中,`device_add()` 时自动创建、注销时自动删除,probe 中无需任何调用。gpio 子系统即采用此方式(§13 见)。

```c
/* include/linux/device.h
 * device_create_with_groups —— 创建设备并同时挂属性组
 * 入参:cls     设备所属 class;parent 父设备;devt 设备号(无字符设备传 0)
 *      drvdata 私有数据,回调里 dev_get_drvdata 取回
 *      groups  属性组数组(以 NULL 结尾)
 *      fmt     设备名格式串
 * 出参:成功返回 device 指针;失败 ERR_PTR(用 IS_ERR 判)
 * 作用:device_create + 挂组一步到位,文件随设备生灭自动管理
 */
struct device *device_create_with_groups(struct class *cls,
                        struct device *parent, dev_t devt, void *drvdata,
                        const struct attribute_group **groups,
                        const char *fmt, ...);
```

### 路径 C:独立 kobject——不依附设备

目录的创建与释放已在 §1 演示;此路径特有的部分是属性类型与建文件(`samples/kobject/kobject-example.c`):

```c
/* ① 属性类型换为 kobj_attribute(回调第一个参数是 kobject,不是 device) */
static struct kobj_attribute foo_attribute =
    __ATTR(foo, 0664, foo_show, foo_store);

/* ② 往 §1 创建的目录里建文件 */
retval = sysfs_create_group(example_kobj, &attr_group);
if (retval)
    kobject_put(example_kobj);      /* 建文件失败,归还目录引用 */
```

示例源码注释值得记住:sysfs 属性禁止 world-writable——mode 含 other-writable 位(如 0666)会触发内核 WARN。

### 场景三:静态嵌入 + 自定义 ktype + kset(子系统核心专用)

把 kobject 嵌入自有结构体、`kobject_init_and_add` 上树——§2 的 kset 挂靠 + §4 的完整模板,写总线/子系统框架时才用,普通驱动作者不接触。

### 三条路径对比

| | 路径 A/B(设备属性) | 路径 C(独立 kobject) |
|---|---|---|
| 属性类型 | `struct device_attribute` + `DEVICE_ATTR*` 宏 | `struct kobj_attribute` + `__ATTR` |
| 回调入口 | `struct device *dev` | `struct kobject *kobj` |
| 生命周期 | 随设备(device_add/remove 自动管理) | 手动:`kobject_create_and_add` / `kobject_put` |
| 出现位置 | 设备目录 | 由 parent 参数指定,常见 `/sys/kernel/xxx` |

用户态完整交互(编译加载 `samples/kobject/kobject-example.c` 后):

```text
# cat /sys/kernel/kobject_example/foo        ← 触发 foo_show
42
# echo 42 > /sys/kernel/kobject_example/foo  ← 触发 foo_store;返回负错误码时 shell 报写错误
```

### kobject.h 接口分档

`include/linux/kobject.h` 的接口按使用频率分三档:

**第一档:驱动开发会直接调用**

| 接口 | 用途 |
|---|---|
| `kobject_create_and_add(name, parent)` | 独立 kobject 路径(路径 C) |
| `kobject_put(kobj)` | 归还其创建的 kobject |
| `kernel_kobj` 等父节点宏 | 指定目录挂载位置 |
| `kobject_uevent()` / `kobject_uevent_env()` | 主动发送 uevent(§12) |
| `kobj_sysfs_ops` | 极少用:自定义 ktype 时借用现成派发 ops |

**第二档:不直接调用——设备模型已提供包装**

| kobject.h 原始接口 | 驱动中实际调用的包装 |
|---|---|
| `kobject_init` / `kobject_add` / `kobject_init_and_add` | `device_register()` 内部完成 |
| `kobject_del` | `device_unregister()` 内部完成 |
| `kobject_get` / `kobject_put` | `get_device()` / `put_device()` |
| `kobject_set_name` | `dev_set_name()` |
| `kobject_rename` / `kobject_move` | 排障时在调用栈中辨认即可 |

**第三档:总线/子系统核心开发者专用**

`kset_register` / `kset_create_and_add` / `kset_find_obj`、`kobject_namespace`、`kobject_get_ownership`——编写总线框架(如 i2c、platform 的核心)时才使用,普通设备驱动作者不会接触。

结论:设备驱动开发中约 95% 的场景只使用 `device.h` 一层的接口(`DEVICE_ATTR*` + `attribute_group` + `get_device/put_device`),kobject.h 仅在独立 kobject 路径中直接接触(第一档)。

---

# 第二部分:文件怎么建、回调怎么写

§6 多属性的三种形态、§7 同族接口速查、§8 show/store 写作规范,每条知识点讲完紧贴代码;§9 用真实驱动 isl29020 验证以上全部套路。

## §6 多属性的三种形态

**形态一:数量固定、逻辑各异 → 属性组**(§5 路径 B 已覆盖)

补充属性组面向多属性的两个能力:

```c
static const struct attribute_group my_group = {
    .name  = "ctrl",       /* ① 加 .name → 建子目录,文件落在 <设备>/ctrl/ 下 */
    .attrs = my_attrs,
};

static umode_t my_is_visible(struct kobject *kobj, struct attribute *attr, int idx)
{
    /* ② 返回 0 隐藏该属性;按硬件能力动态调整权限 */
    return attr->mode;
}
static const struct attribute_group my_group2 = {
    .attrs      = my_attrs2,
    .is_visible = my_is_visible,
};
```

属性组还能整组批发:`sysfs_create_groups(kobj, groups[])`(复数)/ `.dev_groups` 接受"组的数组",一次挂多组。

**形态二:数量固定、逻辑雷同 → 共用一对回调**

典型场景:多个通道各暴露一个"阈值"属性,show/store 逻辑完全一样,只是操作对象不同。两种做法:

做法 a——现成工具,零回调。`dev_ext_attribute`(include/linux/device.h)即"属性+变量指针"的打包,内核配好通用读写函数:

```c
struct dev_ext_attribute {
    struct device_attribute attr;
    void *var;                        /* 指向要暴露的变量 */
};

/* 一行宏直接把全局变量暴露成 sysfs 文件 */
static DEVICE_ULONG_ATTR(max_schedule_delay, 0644, balloon_stats.max_schedule_delay);
static DEVICE_ULONG_ATTR(max_retry_count,    0644, balloon_stats.max_retry_count);
```

真实用户:`drivers/xen/xen-balloon.c`,五行宏暴露五个统计变量,一个回调都不用写(`device_show_ulong`/`device_store_ulong` 内部用 `container_of` 取回 `var` 直接读写)。

做法 b——自定义属性结构体,携带更复杂的附加数据(下标、寄存器地址):

```c
struct my_attr {
    struct device_attribute attr;
    int index;                        /* 附加数据:通道号/寄存器偏移 */
};

static ssize_t threshold_show(struct device *dev,
                struct device_attribute *dattr, char *buf)
{
    struct my_attr *a = container_of(dattr, struct my_attr, attr);
    /* 用 a->index 决定读哪个通道,一套代码服务全部属性 */
    return sprintf(buf, "%d\n", read_thresh(dev, a->index));
}
```

这是 §4 派发链的直接应用:内核用 `container_of` 区分"哪个文件被 cat",驱动作者用同一技巧在回调里区分"这次操作的是哪个对象"。

**形态三:数量运行期才知道 → 动态分配组装**

典型场景:thermal 的 trip point 数量来自设备树,写驱动时未知。真实实现:`drivers/thermal/thermal_sysfs.c`。

```c
/* 按运行期得知的 trips 数分配属性结构体和 attrs 指针数组 */
tz->trip_type_attrs = kcalloc(tz->trips, sizeof(*tz->trip_type_attrs), GFP_KERNEL);
tz->trip_temp_attrs = kcalloc(tz->trips, sizeof(*tz->trip_temp_attrs), GFP_KERNEL);
attrs = kcalloc(tz->trips * 3 + 1, sizeof(*attrs), GFP_KERNEL);   /* 3 属性/trip + NULL 结尾 */

/* 循环填充:每个 trip_point_%d_type/temp/hyst 属性初始化后挂进 attrs[] */
...
/* 组装成 attribute_group 后 sysfs_create_group() 一次性创建 */
```

要点:结构体数组、`attrs[]` 指针数组都从堆上分配;卸载路径必须配对 kfree,且 `sysfs_remove_group` 要在 kfree 之前。

选择速查:

| 场景 | 方案 |
|---|---|
| 几个固定属性、逻辑不同 | `attribute_group` |
| 整理进子目录 / 按条件隐藏 | group 的 `.name` / `.is_visible` |
| 一批同构属性、纯变量 | `DEVICE_ULONG/INT/BOOL_ATTR`(零回调) |
| 一批同构属性、带自定义数据 | 自定义 attr 结构体 + `container_of` |
| 数量运行期才知道 | kcalloc + 组装 group,卸载配对释放 |

## §7 同族接口速查

套路完全相同,仅对象类型不同:

| 宏 | 文件位置 | 常见用途 |
|---|---|---|
| `DEVICE_ATTR*` | 设备目录 | 硬件状态/控制 |
| `DRIVER_ATTR*` | `/sys/bus/<bus>/drivers/<驱动名>/` | 驱动级配置(所有设备共享) |
| `BUS_ATTR*` | `/sys/bus/<bus>/` | 总线级参数 |
| `module_param(name, type, perm)` | `/sys/module/<模块名>/parameters/name` | 模块参数;perm 非 0 才生成文件 |

`module_param` 日常使用频率最高:

```c
static int debug;
module_param(debug, int, 0644);       /* 生成 /sys/module/<模块名>/parameters/debug */
```

```text
# echo 1 > /sys/module/<模块名>/parameters/debug
                                     ← 运行时打开调试开关,无需重新编译
```

## §8 show/store 写作规范

### 返回值语义

| 回调 | 成功 | 失败 |
|---|---|---|
| show | 返回写入 buf 的字节数 | 返回负错误码 |
| store | 返回 count(表示全部接收) | 返回负错误码 |

show 返回值达到 PAGE_SIZE 会被内核打 "bad count" 警告并截断(§10);store 不可返回 0 或小于 count 的正数——用户态 write 会看到短写并报错。

### 写 buf:用 sysfs_emit 代替 sprintf

接口(include/linux/sysfs.h):

```c
/* sysfs_emit —— 把格式化输出写进 show 回调的 buf
 * 入参:buf    show 回调收到的页缓冲;fmt... printf 风格参数
 * 出参:写入的字节数,直接作为 show 的返回值
 * 作用:sysfs 专用 sprintf,校验 buf 合法性并防越界;5.10 引入,新代码一律用它
 */
int sysfs_emit(char *buf, const char *fmt, ...);
```

```c
return sysfs_emit(buf, "%d\n", val);    /* 5.10 引入,自带 buf 边界检查 */
```

### 解析输入:kstrtox 家族 + sysfs_streq

kernfs 层已把写入内容 NUL 结尾(§10),但 `echo` 会追加 '\n',解析必须容错。

接口(include/linux/kstrtox.h、include/linux/string.h):

```c
/* kstrtoul / kstrtoint —— 解析整数字符串
 * 入参:s    NUL 结尾的输入串(即 store 收到的 buf)
 *      base 进制:10 十进制;0 按前缀自动识别(0x 十六进制)
 *      res  解析结果输出指针
 * 出参:成功 0;失败负错误码——可直接作为 store 的返回值
 * 作用:取代 obsolete 的 strict_strtoul/simple_strtoul,自带范围检查
 */
int kstrtoul(const char *s, unsigned int base, unsigned long *res);
int kstrtoint(const char *s, unsigned int base, int *res);

/* kstrtobool —— 解析布尔字符串
 * 入参:s 输入串;res 结果指针
 * 出参:同上
 * 作用:"0"/"1"/"y"/"n"/"on"/"off" 等都认,使能类属性专用
 */
int kstrtobool(const char *s, bool *res);

/* sysfs_streq —— 忽略尾部 '\n' 的字符串比较
 * 入参:s1 用户态写入内容;s2 期望的命令串
 * 出参:忽略 '\n' 后相等返回 true
 * 作用:store 里解析字符串命令专用;直接 strcmp 会因 echo 追加的 '\n' 匹配失败
 */
bool sysfs_streq(const char *s1, const char *s2);
```

使用:

```c
ret = kstrtoul(buf, 10, &val);      /* 数字;忽略尾部 '\n',非法输入返回负错误码 */
ret = kstrtobool(buf, &enable);     /* "0"/"1"/"y"/"n" 都认 */

if (sysfs_streq(buf, "high"))       /* 字符串命令;忽略 '\n'。用 strcmp 会匹配失败 */
    ...
```

真实范例:gpiolib-sysfs.c 的 direction_store 解析 "in"/"out"/"high"/"low"(§13)。

### 并发与副作用

- 同一属性可能被多个进程同时读写,show/store 内部自备锁(gpiod_data.mutex,§13);
- show 可能因用户态 lseek 被再次调用,不要在 show 里做有副作用的动作。

### 一个文件一个值

sysfs 规范:一个属性文件只暴露一个值,不做 scanf 风格的多字段输入。二进制/超长数据用 bin_attribute(read/write 回调带 offset/size 参数,EEPROM、固件镜像类使用),本篇不展开。

### poll 支持:sysfs_notify + POLLPRI

属性值变化时内核可主动唤醒用户态。

接口(include/linux/sysfs.h):

```c
/* sysfs_notify —— 通知用户态某属性值已变化
 * 入参:kobj 属性所在目录;设备属性场景传 &dev->kobj
 *      dir  属性所在子目录名,通常 NULL
 *      attr 属性文件名
 * 出参:无(void)
 * 作用:唤醒阻塞在该文件 POLLPRI 上的 poll/select
 */
void sysfs_notify(struct kobject *kobj, const char *dir, const char *attr);
```

内核侧:

```c
/* 数据更新后调用 */
sysfs_notify(&dev->kobj, NULL, "value");
```

```c
/* 用户侧:阻塞等待变化 */
struct pollfd pfd = { .fd = open("/sys/.../value", O_RDONLY),
                      .events = POLLPRI | POLLERR };
poll(&pfd, 1, -1);                 /* 值变化时返回 */
lseek(pfd.fd, 0, SEEK_SET);        /* 必须先回到文件头再 read */
read(pfd.fd, buf, sizeof(buf));
```

真实范例:gpio 的 value/edge(§13)。

### 用户态读写惯用法(C)

```c
int fd = open("/sys/kernel/kobject_example/foo", O_RDWR);
char buf[64];
ssize_t n;

n = read(fd, buf, sizeof(buf) - 1);    /* 一次 read 读走 show 的全部输出 */
buf[n] = '\0';

/* 读完再读得 EOF;重新取值需 lseek(fd, 0, SEEK_SET) 或重新 open */

if (write(fd, "42", 2) != 2)           /* 一次 write 写完整命令,勿分多次 */
    perror("write");                   /* store 返回负错误码 → write 失败,errno 携带该错误码 */
close(fd);
```

### 坑:在 store 里注销对象

store 执行期间,当前文件的 kernfs 节点持有活跃引用;若 store 删除的是**这个属性文件自身**,会触发内核 WARN。删除**别的**对象则安全——gpio 的 unexport 在 store 里注销 gpioN 设备(§13),安全性由 §1 的引用计数保证:应用持有的 fd 未关闭,对象引用就不归零。

## §9 真实驱动走读:`drivers/misc/isl29020.c`

§5~§8 的套路在真实驱动里一模一样。I2C 光照传感器驱动,228 行,涵盖"回调 → 宏声明 → 属性组 → probe 创建"的完整流程。

**① 回调实现**(isl29020.c — `als_sensing_range_show` / `als_sensing_range_store`):

```c
static ssize_t als_sensing_range_show(struct device *dev,
                    struct device_attribute *attr, char *buf)
{
    struct i2c_client *client = to_i2c_client(dev);   /* dev → 私有结构体 */
    int val = i2c_smbus_read_byte_data(client, 0x00);
    if (val < 0)
        return val;
    return sprintf(buf, "%d000\n", 1 << (2 * (val & 3)));  /* 写 buf,返回实际长度 */
}

static ssize_t als_sensing_range_store(struct device *dev,
        struct device_attribute *attr, const char *buf, size_t count)
{
    struct i2c_client *client = to_i2c_client(dev);
    unsigned long val;
    int ret_val = kstrtoul(buf, 10, &val);   /* 解析用户输入 */
    if (ret_val)
        return ret_val;                      /* 解析失败返回负错误码 */
    ...写寄存器...
    return count;                            /* 成功返回 count,表示全部接收 */
}
```

**② 宏声明与属性组**(isl29020.c — `mid_att` / `m_als_gr`):

```c
static DEVICE_ATTR(lux0_sensor_range, S_IRUGO | S_IWUSR,
                   als_sensing_range_show, als_sensing_range_store);
static DEVICE_ATTR(lux0_input, S_IRUGO, als_lux_input_data_show, NULL);

static struct attribute *mid_att[] = {
    &dev_attr_lux0_sensor_range.attr,   /* 宏生成的全局变量在此被引用 */
    &dev_attr_lux0_input.attr,
    NULL
};
static const struct attribute_group m_als_gr = { .attrs = mid_att };
```

**③ probe 中创建**(isl29020.c — probe 尾部):

```c
res = sysfs_create_group(&client->dev.kobj, &m_als_gr);
```

加载效果:设备目录(`.../i2c-adapter/.../.../`)下出现 `lux0_sensor_range` 与 `lux0_input` 两个文件,`cat` 触发 show,`echo` 触发 store。

用户态使用(设备地址按实际枚举):

```text
# cat /sys/bus/i2c/devices/0-0044/lux0_input            ← 一次读走 show 的全部输出
135
# echo 64000 > /sys/bus/i2c/devices/0-0044/lux0_sensor_range
```

回调实现、宏声明、属性组、probe 创建——与 §5 路径 B 的模板一一对应。该实例同时示范了 §8 两条规范的落地:

- 回调中没有私有指针参数,`dev` 是唯一入口,经 `to_i2c_client(dev)` 一路 `container_of` 取回私有结构体;
- store 的返回值具有语义:成功返回 `count`(全部接收),失败返回负错误码,不可随意返回。

---

# 第三部分:进阶与排障

§10 cat/echo 的内核调用链、§11 /sys 全景布局、§12 uevent 链路;§13 gpio 案例把全篇知识点串成一条线。

## §10 cat/echo 的内核调用链(排障用)

源码:`fs/sysfs/file.c`。驱动回调的缓冲来源、长度上限、触发时机全在这层定。

### 读路径:seq_file 缓冲,一次完整 cat = show 一次

```c
/* fs/sysfs/file.c — sysfs_kf_seq_show(seq_file 缓冲为空时调用) */
static int sysfs_kf_seq_show(struct seq_file *sf, void *v)
{
    ...
    count = seq_get_buf(sf, &buf);        /* 取缓冲,保证 >= PAGE_SIZE */
    memset(buf, 0, PAGE_SIZE);
    if (ops->show)
        count = ops->show(kobj, of->kn->priv, buf);   /* §4 派发链的入口 */
    if (count >= (ssize_t)PAGE_SIZE) {
        printk("fill_read_buffer: %pS returned bad count\n", ops->show);
        count = PAGE_SIZE - 1;            /* 打警告并截断 */
    }
    seq_commit(sf, count);
    ...
}
```

流程:VFS read → seq_read → 缓冲为空时调 show 填满一次 → 后续 read 直接从缓冲拷贝。一次完整 cat 只触发一次 show;读完再读得 EOF,lseek(0) 或重新 open 才会再次触发——§8 用户态惯用法的根源。

`DEVICE_ATTR_PREALLOC` 变体(gpio 的 value 用,§13):打开文件时预分配缓冲,每次 read 都调 show,读到的永远是最新值。

### 写路径:整页缓冲,一次 write = store 一次

```c
/* fs/sysfs/file.c — sysfs_kf_write */
static ssize_t sysfs_kf_write(struct kernfs_open_file *of, char *buf,
                              size_t count, loff_t pos)
{
    const struct sysfs_ops *ops = sysfs_file_ops(of->kn);
    struct kobject *kobj = of->kn->parent->priv;

    if (!count)
        return 0;
    return ops->store(kobj, of->kn->priv, buf, count);   /* §4 派发链入口 */
}
```

上游 kernfs 层(fs/kernfs/file.c — `kernfs_fop_write_iter`)负责:把写入内容拷入一页缓冲并 NUL 结尾(超过一页的写入被截断到一页),store 拿到的即这段字符串,count 为实际长度。

### 排障:调用栈三层定位

```
VFS 层        kernfs_fop_read / kernfs_fop_write_iter
sysfs 核心    sysfs_kf_seq_show / sysfs_kf_write      ← 缓冲与长度在这层
设备模型胶水  dev_attr_show / kobj_attr_show(§4)      ← container_of 类型还原在这层
驱动回调      xxx_show / xxx_store                    ← 你的代码
```

栈里出现 `sysfs_kf_*` 说明还在 sysfs 核心层;出现 `dev_attr_show` 说明已到"核心 → 驱动"过渡点。

## §11 /sys 全景布局与三条注册线

| 目录 | 是什么 | 谁创建的 |
|---|---|---|
| `/sys/devices` | **唯一真实拓扑**:每个设备有且只有一个目录,路径即物理层级 | `device_register()` |
| `/sys/class` | **功能视图**:按"是什么设备"归类(tty/net/gpio/i2c-adapter…),全是软链接 | 子系统 `class_register()` |
| `/sys/bus` | **总线视图**:每条总线三个内容——`devices/`、`drivers/`、总线级属性(uevent/drivers_probe/modalias) | 子系统 `bus_register()` |
| `/sys/dev` | **按设备号视图**:`char/`、`block/` 下以 `major:minor` 命名的软链接——/dev 节点和 sysfs 的桥梁 | 设备号注册时 |
| `/sys/module` | 已加载模块及 `parameters/` | 模块加载器 |
| `/sys/firmware` | 固件接口,含 `devicetree/`(DTB 的原样映射) | 各固件子系统 |
| `/sys/kernel` | 内核级杂项(uevent_helper、独立 kobject 都挂这) | `kernel_kobj` |
| `/sys/fs`、`/sys/power`、`/sys/block`(旧) | 文件系统挂载点、电源管理、块设备旧视图 | — |

三条铁律:

1. **真实目录只在 /sys/devices**,class/bus/dev 下的全是软链接,`readlink` 一穿就回真身;
2. **真实路径自带拓扑信息**(如 `fed00000.usb/usb1/1-1/1-1.2/1-1.2:1.3`),视图路径只有分类意义;
3. 同一个设备在 class、bus、dev 里各有一个链接——**一处实体、多处视图**。

```text
# readlink /sys/class/gpio/gpiochip0          ← 软链接一穿回真身
../../devices/platform/<拓扑路径>/gpiochip0
```

三条注册线与目录的对应关系:

```
device_register(dev)  →  /sys/devices/<拓扑>/xxx/           (真实目录)
                           ├─ /sys/class/<类别>/xxx  ─── 软链接 (dev 有 class 时)
                           ├─ /sys/bus/<bus>/devices/xxx ─ 软链接 (dev 有 bus 时)
                           └─ /sys/dev/char/MAJ:MIN ──── 软链接 (有设备号时)

bus_register(&my_bus)  →  /sys/bus/my_bus/{devices,drivers}/ + 总线属性
class_register(&cls)   →  /sys/class/<cls 名>/
```

设备驱动作者填的两个字段决定视图挂哪:`dev->class`(进哪个 class 视图)、`dev->bus`(进哪条总线的 devices)。

以 gpio 为例串一遍(§13 逐行走源码):

```
/sys/class/gpio            ← class_register(&gpio_class)  (gpiolib-sysfs.c)
/sys/class/gpio/gpiochip0/ ← device_create_with_groups()   (每颗芯片一个设备+属性组)
/sys/class/gpio/gpio20/    ← echo 20 > export 之后 device_create_with_groups() 现造的
/sys/class/gpio/export     ← class 级属性(属性也能挂在 class 本身上)
    value/direction/edge/active_low ← 设备上的 DEVICE_ATTR_RW
```

一条 "echo 20 > export" 横跨本篇全部知识点:class 属性的 store → 设备创建(带属性组)→ uevent → 新目录新文件出现。

## §12 热插拔链路:uevent 与模块自动加载

### uevent 是什么

kobject 上树/下树时,内核向用户态广播的事件,即 §1 的 `state_add_uevent_sent` 位。设备驱动作者**不需要主动发**——`device_register` / `device_unregister` 自动发 KOBJ_ADD / KOBJ_REMOVE;只有 §4 场景三(自建 kobject)需要手动 `kobject_uevent()`。

手动发送的接口(include/linux/kobject.h,实现于 lib/kobject_uevent.c):

```c
/* kobject_uevent —— 向用户态广播一个 uevent
 * 入参:kobj    事件主体
 *      action  事件类型:KOBJ_ADD / KOBJ_REMOVE 等
 * 出参:成功 0;失败负错误码(如 CONFIG_NETLINK 未配置 uevent 组播)
 * 作用:沿所属 kset 的 uevent_ops 组装环境变量后,经 netlink/helper 两路分发(见下文链路)
 */
int kobject_uevent(struct kobject *kobj, enum kobject_action action);
```

### 事件链路(lib/kobject_uevent.c)

```
device_add()(drivers/base/core.c)
  → kobject_uevent(&dev->kobj, KOBJ_ADD)
      → 沿所属 kset 找 uevent_ops(§2),组装环境变量:
          ACTION=add
          DEVPATH=/devices/<拓扑>/xxx      ← 即 /sys 下的真实路径(§11)
          SUBSYSTEM=<子系统>
          MODALIAS=<设备匹配串>            ← 由总线核心填写
      → 两路分发:
          ① netlink 组播(NETLINK_KOBJECT_UEVENT)→ udev/mdev 监听
          ② 调用 /sys/kernel/uevent_helper 指定的用户态程序(嵌入式常见 "mdev -s")
```

### MODALIAS 与模块自动加载

驱动里的 `MODULE_DEVICE_TABLE(<bus>, xxx_ids)` 把匹配表导出为模块别名(modinfo 中的 alias 列表)。uevent 携带 MODALIAS 后,udev/mdev 执行 `modprobe <MODALIAS>`,内核在已注册模块的别名表中匹配,命中则加载该模块并触发 probe——这就是"插上设备,驱动自动出现"的机制。

### 用户态观察

```text
# udevadm monitor --kernel                  # 实时看 uevent 流
KERNEL[...]: add /devices/<拓扑>/xxx (子系统)
# udevadm info -a -n /dev/xxx               # 沿拓扑向上列出设备的全部属性
# cat /sys/kernel/uevent_helper             # 是否配置了 helper(空 = 未使用)
```

无 udev 的精简 rootfs(嵌入式常见)依赖启动脚本触发 mdev,或由应用直接扫描 /sys。此时设备路径的稳定性依赖真实拓扑:定位设备应按拓扑路径/接口特征,而不是视图里的序号。

## §13 案例精读:gpio 子系统的 /sys/class/gpio

文件:`drivers/gpio/gpiolib-sysfs.c`。本案例把 §1~§12 的知识点串成一条线。

### ① class 注册:class 本身上也能挂属性

```c
static struct class gpio_class = {
    .name         = "gpio",
    .class_groups = gpio_class_groups,    /* export/unexport 挂在 class 目录 */
};
/* gpiolib_sysfs_init()(postcore_initcall)中 */
class_register(&gpio_class);
```

gpio_class_groups 内含两个 `CLASS_ATTR_WO` 属性:export、unexport——§7 同族接口的实践,属性不一定挂在设备上。

```text
# ls /sys/class/gpio/
export  unexport  gpiochip0 ...
```

### ② chip 注册:device_create_with_groups(§5 路径 B 的进阶用法)

```c
dev = device_create_with_groups(&gpio_class, parent, MKDEV(0, 0), chip,
                                gpiochip_groups, "gpiochip%d", chip->base);
```

gpiochip 组是 base/label/ngpio 三个只读属性,`ATTRIBUTE_GROUPS(gpiochip)` 宏一行生成(§6 整组批发的便捷写法)。

```text
# cat /sys/class/gpio/gpiochip0/ngpio
32
```

### ③ export:一次 echo 触发的完整链路

```c
static ssize_t export_store(struct class *class, struct class_attribute *attr,
                            const char *buf, size_t len)
{
    status = kstrtol(buf, 0, &gpio);        /* "20\n" → 20(§8 解析规范) */
    desc = gpio_to_desc(gpio);
    status = gpiod_request(desc, "sysfs");  /* 以 "sysfs" 名义占用引脚 */
    status = gpiod_export(desc, true);
    return status ? : len;
}
static CLASS_ATTR_WO(export);
```

gpiod_export 内部创建 gpioN 设备:

```c
data = kzalloc(sizeof(*data), GFP_KERNEL);  /* 私有数据,回调里 dev_get_drvdata 取回 */
dev = device_create_with_groups(&gpio_class, &gdev->dev, MKDEV(0, 0),
                                data, gpio_groups, "gpio%u", desc_to_gpio(desc));
```

gpio_group 带 `.is_visible = gpio_is_visible`:direction 仅在允许改向时出现、edge 仅在引脚可中断时出现——§6 条件隐藏的真实应用。

```text
# echo 20 > /sys/class/gpio/export
# ls /sys/class/gpio/gpio20/
active_low  direction  edge  value
```

### ④ 四个属性:§8 规范的完整体现

direction_store 用 `sysfs_streq` 解析 "in"/"out"/"high"/"low";value 的 show/store 全程持 `gpiod_data.mutex`;value 用 `DEVICE_ATTR_PREALLOC` 声明,每次 read 都调 show(§10 的 prealloc 路径):

```c
static ssize_t value_show(struct device *dev, struct device_attribute *attr,
                          char *buf)
{
    struct gpiod_data *data = dev_get_drvdata(dev);
    struct gpio_desc *desc = data->desc;
    ssize_t status;

    mutex_lock(&data->mutex);
    status = gpiod_get_value_cansleep(desc);   /* 读引脚当前电平 */
    if (status < 0)
        goto err;
    buf[0] = '0' + status;
    buf[1] = '\n';
    status = 2;
err:
    mutex_unlock(&data->mutex);
    return status;
}
static DEVICE_ATTR_PREALLOC(value, S_IWUSR | S_IRUGO, value_show, value_store);
```

### ⑤ poll 等待电平跳变(edge 的实现)

edge_store 里 `request_any_context_irq` 申请中断;引脚跳变时:

```c
static irqreturn_t gpio_sysfs_irq(int irq, void *priv)
{
    struct gpiod_data *data = priv;

    sysfs_notify_dirent(data->value_kn);       /* 唤醒阻塞在 poll 的进程(§8) */
    return IRQ_HANDLED;
}
```

用户态完整流程(C):

```c
system("echo rising > /sys/class/gpio/gpio20/edge");
int fd = open("/sys/class/gpio/gpio20/value", O_RDONLY);
struct pollfd pfd = { .fd = fd, .events = POLLPRI | POLLERR };
for (;;) {
    poll(&pfd, 1, -1);                     /* 电平上升沿唤醒 */
    lseek(fd, 0, SEEK_SET);
    read(fd, buf, sizeof(buf));            /* 读到 "1\n" */
}
```

### ⑥ unexport:store 里注销对象

```c
static ssize_t unexport_store(struct class *class, struct class_attribute *attr,
                              const char *buf, size_t len)
{
    ...
    if (test_and_clear_bit(FLAG_SYSFS, &desc->flags)) {
        status = 0;
        gpiod_free(desc);                  /* 释放引脚 → gpioN 设备注销 */
    }
    return status ? : len;
}
static CLASS_ATTR_WO(unexport);
```

在 store 里注销**别的**设备是安全的(§8):应用持有的 fd 未关闭则引用不归零,目录在最后一次 close 后才真正消失。

### 小结:一条 echo 20 > export 串起全篇

class 属性 store(§3/§7)→ kstrtol 解析(§8)→ device_create_with_groups(§5)→ is_visible(§6)→ uevent(§12)→ 新目录 gpio20 出现(§11 视图)。
