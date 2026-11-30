-----

| Title     | PARA OpenMP OffloadData                            |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:48:48Z`                             |
| Updated @ | `2026-11-30T10:48:48Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/176) |

-----

# OpenMP target data 映射

OpenMP 4.0 起支持**设备卸载（offload）**：用 **`#pragma omp target`** 把代码块放到 GPU
等加速器上执行。卸载的**最大性能陷阱是数据传输**：主机与设备内存通常是分离的，数据要**映射（map）**
到设备。**`target data`** 等指令让你**精确控制数据在设备上的生命周期**，避免每次内核都重复拷贝，是
OpenMP 卸载性能优化的核心。卸载基础见《[OpenMP Offload](/0024_PARA_OpenMP_Offload)》。

## map 子句

``` cpp
float *a, *b, *c;   // 主机数组，大小 n
#pragma omp target map(to: a[0:n], b[0:n]) map(from: c[0:n])
#pragma omp teams distribute parallel for
for (int i = 0; i < n; ++i) c[i] = a[i] + b[i];
```

| map 类型                   | 含义                | 传输            |
| ------------------------ | ----------------- | ------------- |
| **`to`**                 | 区域**入口**把主机数据拷到设备 | 主机 → 设备（入口一次） |
| **`from`**               | 区域**出口**把设备数据拷回主机 | 设备 → 主机（出口一次） |
| **`tofrom`**（默认）         | 入口拷入，出口拷回         | 双向            |
| **`alloc`**              | 只在设备上**分配**，不拷贝   | 无（用于设备端临时数组）  |
| **`release` / `delete`** | 减少引用计数 / 强制释放     | 无             |

表中三列：「map 类型」，「含义」，「传输」。数组要用**数组节** `a[start:length]` 指明范围。标量默认
`firstprivate`（按值拷入），**指针/数组必须显式 map**，否则设备端访问非法。

### 默认行为的代价

不写 `map` 时，被引用的数组默认 **`tofrom`**：**入口与出口各完整拷贝一次**，哪怕你只读它。对只读数据应写
`to`，只写数据写 `from`，临时数据 `alloc`——**避免无谓的传输**。

## 反复调用内核的问题

``` cpp
for (int iter = 0; iter < 1000; ++iter) {
    #pragma omp target teams distribute parallel for map(to: a[0:n]) map(tofrom: b[0:n])
    for (int i = 0; i < n; ++i) b[i] += a[i];          // 每次迭代都重新拷贝 a 和 b！
}
```

每次进入 `target` 区域都拷贝一次，1000 次迭代就是 1000 次往返传输，**传输时间远超计算**（PCIe 带宽几十
GB/s，远低于显存带宽）。

## target data：让数据驻留设备

``` cpp
#pragma omp target data map(to: a[0:n]) map(tofrom: b[0:n])      // 数据区域：入口拷入一次
{
    for (int iter = 0; iter < 1000; ++iter) {
        #pragma omp target teams distribute parallel for          // 内部已映射的数据直接使用（引用计数 +1，不再拷贝）
        for (int i = 0; i < n; ++i) b[i] += a[i];
    }
}                                                                  // 区域出口：b 拷回，释放设备内存
```

``` mermaid
flowchart LR
    A["target data 入口：<br/>a、b 拷到设备（一次）"] --> B["内核 1（设备上操作 a、b）"] --> C["内核 2 …"] --> D["内核 N"] --> E["target data 出口：<br/>b 拷回主机，释放"]
```

图中：`target data` 创建一个**数据区域**，区域内数据**一直驻留设备**，内部的多个 `target`
内核**复用**，只在入口/出口传输。

## 非结构化数据管理

`target data` 是**结构化**（块作用域）；当数据生命周期**跨函数/不对称**（如在构造函数中分配、析构中释放）时，用：

``` cpp
#pragma omp target enter data map(to: a[0:n]) map(alloc: tmp[0:n])    // 进入：映射到设备
// ... 多个 target 区域 ...
#pragma omp target update from(b[0:n])                                 // 主机↔设备同步（不改变映射）
#pragma omp target update to(params[0:k])
// ...
#pragma omp target exit data map(from: b[0:n]) map(release: a[0:n], tmp[0:n])   // 退出：拷回并释放
```

| 指令                      | 作用                                      |
| ----------------------- | --------------------------------------- |
| `target data`           | 结构化数据区域（块作用域）                           |
| `target enter data`     | **非结构化**进入：映射数据到设备（`to`/`alloc`）        |
| `target exit data`      | 非结构化退出：`from`/`release`/`delete`        |
| `target update to/from` | 在已映射数据上做**显式同步**拷贝（如 CPU 修改了某部分数据后更新设备） |
| `declare target`        | 声明函数/全局变量**在设备上也可用**（设备端调用的函数需要这个）      |

表中两列：「指令」，「作用」。

## 引用计数

OpenMP 对每个映射的变量维护**引用计数**：

  - 进入含 `map` 的区域时计数 +1，**第一次映射**（计数 0→1）才真正分配并拷贝（`to`）；
  - 退出时计数 −1，**降到 0**才拷回（`from`）并释放；
  - 因此**嵌套区域里重复 map 同一数据**不会重复传输（内层看到已映射）；
  - `always` 修饰符（`map(always, to: x)`）**强制每次传输**，即使已映射。

这让你可以在外层 `target data` 一次映射，内层各个内核照常写 `map(...)`（可省略）而不产生额外拷贝。

## 其他优化手段

| 手段                                     | 说明                                                                                                                                            |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **只映射需要的部分**                           | 数组节 `a[lo:len]` 只传一部分                                                                                                                         |
| **共享/统一内存**                            | `#pragma omp requires unified_shared_memory`：主机与设备共享地址空间（如集成 GPU、支持 USM 的设备），**可省去 map**，但仍需关注性能与迁移，见《[USM 与 Buffer](/0173_PARA_SYCL_Memory)》 |
| **`use_device_ptr` / `is_device_ptr`** | 与设备库（cuBLAS、oneMKL GPU、SYCL USM 指针）互操作，传入设备指针                                                                                                 |
| **异步卸载**                               | `nowait` + `depend`：不阻塞主机，重叠传输与计算，类似 SYCL 的事件依赖，见《[Queue 与 Event](/0174_PARA_SYCL_Queue)》                                                     |
| **减少 teams 启动与同步**                     | 合并小内核（多个循环放在一个 `target` 区域内）                                                                                                                  |
| **避免在循环内 map**                         | 就是上面的核心                                                                                                                                       |
| **结构体/嵌套数据**                           | 深拷贝复杂（含指针的结构需逐成员 map，OpenMP 5.0 有 `declare mapper` 自定义映射）                                                                                     |

表中两列：「手段」，「说明」。

## 调试与剖析

``` bash
export LIBOMPTARGET_INFO=4        # 打印映射/传输信息（LLVM/Intel OpenMP offload 运行时）
export LIBOMPTARGET_DEBUG=1
```

  - 看是否有**重复的 H2D/D2H**传输：Intel VTune 的 GPU Offload/XPU
    分析、`onetrace`/`unitrace`，见《[Vtune XPU
    Offload](/0068_Tools_Vtune_AT_XPU)》《[Vtune GPU
    Hotspots](/0069_Tools_Vtune_AT_GPUHotspots)》；
  - 评估传输占比：传输时间 ≈ 数据量 / PCIe 带宽，见《[Advisor Offload
    Modeling](/0109_Tools_Advisor_Offload)》与硬件系列《[板级互连](https://junxnone.github.io/xwiki/#/0444_Hardware_Board_Interconnect)》；
  - 对比"数据驻留"前后的耗时，见《[基线](/0084_OPT_Method_Baseline)》。

## 小结

  - `map(to/from/tofrom/alloc)` 控制**数据方向**；默认 `tofrom` 会**无谓双向拷贝**；
  - **`target data`**（结构化）与 **`enter/exit
    data`**（非结构化）让数据**驻留设备**，多个内核复用；
  - **`target update`** 在已映射数据上显式同步；映射有**引用计数**；
  - 核心原则：**减少主机-设备传输，让数据待在设备上**；可用统一共享内存、异步 `nowait` 进一步优化。

## Reference

  - [OpenMP Specification: Device Data
    Environments](https://www.openmp.org/specifications/)
