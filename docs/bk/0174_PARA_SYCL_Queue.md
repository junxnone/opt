-----

| Title     | PARA SYCL Queue                                    |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:48:42Z`                             |
| Updated @ | `2026-11-30T10:48:42Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/174) |

-----

# Queue 与 Event

在 SYCL 里，**`queue`（队列）** 是向设备**提交命令**（内核、拷贝）的入口；每个提交返回一个
**`event`（事件）**，代表这个命令的完成状态。命令是**异步**提交、**在设备上按依赖关系执行**的——这既是并发与重叠的来源，也是**错误与误解**的来源。本文说明队列类型、事件与依赖、同步方式、性能剖析。数据模型见《[USM
与 Buffer](/0173_PARA_SYCL_Memory)》，层次见《[Work-Group 与
Sub-Group](/0171_PARA_SYCL_WorkGroup)》。

## 队列

``` cpp
sycl::queue q;                                                // 默认设备（运行时选择）
sycl::queue q1{sycl::gpu_selector_v};                         // 选择 GPU
sycl::queue q2{sycl::default_selector_v,
               sycl::property_list{sycl::property::queue::in_order(),         // 顺序队列
                                   sycl::property::queue::enable_profiling()}}; // 允许事件计时
```

| 队列类型                 | 行为                                                             |
| -------------------- | -------------------------------------------------------------- |
| **乱序队列（默认）**         | 提交的命令**只要依赖满足就可以并发/乱序执行**，依赖由 accessor（buffer 模型）或事件（USM 模型）表达 |
| **顺序队列（`in_order`）** | 命令按提交顺序**依次执行**，每个命令隐式依赖前一个；**USM 编程最简单**                      |
| **多个队列**             | 同一设备上多个队列的命令**可以并发**，用于**重叠拷贝与计算**；队列间依赖用事件表达                  |

表中两列：「队列类型」，「行为」。

## 提交与事件

``` cpp
sycl::event e1 = q.parallel_for(N, [=](sycl::id<1> i) { a[i] = i; });            // 简写：直接在队列上提交
sycl::event e2 = q.submit([&](sycl::handler& h) {
    h.depends_on(e1);                                                              // 显式依赖 e1
    h.parallel_for(N, [=](sycl::id<1> i) { b[i] = a[i] * 2; });
});
e2.wait();                                                                         // 等待该命令完成
```

| 概念                                          | 说明                                                                           |
| ------------------------------------------- | ---------------------------------------------------------------------------- |
| **`q.submit(cgf)`**                         | 提交一个**命令组**（command group），在 `handler` 中声明依赖、访问器和内核                          |
| **快捷函数**                                    | `q.parallel_for`、`q.memcpy`、`q.memset`、`q.fill`、`q.copy` 直接返回事件，写法简洁（USM 常用） |
| **返回的 `event`**                             | 表示该命令的状态，可 `wait()`、查询状态、作为后续命令的依赖、取剖析信息                                     |
| **`depends_on(e)`**                         | 命令等待事件 e 完成后才执行；可传事件向量                                                       |
| **`q.wait()`**                              | 等待队列中**所有**已提交命令完成                                                           |
| **`q.wait_and_throw()`**                    | 等待并**抛出异步异常**（见下）                                                            |
| **`event::wait()` / `event::wait(events)`** | 等待特定事件                                                                       |
| **`sycl::host_task`**                       | 在命令图中插入一个**主机端任务**（如调用库函数、回调）                                                |

表中两列：「概念」，「说明」。

## 依赖如何建立

``` mermaid
flowchart LR
    subgraph B["Buffer 模型"]
        b1["访问器的读/写模式<br/>→ 运行时自动推导依赖"]
    end
    subgraph U["USM 乱序队列"]
        u1["程序员用 depends_on / 事件 / wait<br/>显式指定依赖"]
    end
    subgraph I["USM 顺序队列"]
        i1["提交顺序即执行顺序<br/>（隐式依赖）"]
    end
```

图中：三种方式分别由运行时、程序员或队列属性来保证命令的先后顺序。**USM + 乱序队列 + 忘记依赖**是最常见的 bug
来源：多个命令并发执行，结果偶尔错误且难复现。

## 同步的开销与策略

| 同步                   | 影响                                                              |
| -------------------- | --------------------------------------------------------------- |
| **每个内核后 `q.wait()`** | 主机每次阻塞，GPU 在主机提交下一条命令前处于**空闲**（提交延迟约几十 μs），**吞吐大幅下降**；小内核多时尤其明显 |
| **批量提交再统一等待**        | 一次提交很多命令，最后 `q.wait()`，主机提交与设备执行**流水线化**                        |
| **事件依赖链**            | 用 `depends_on` 构成依赖链，**不阻塞主机**                                  |
| **顺序队列**             | 同样不阻塞主机，命令提交即返回                                                 |
| **主机读取结果**           | 需要等待相关命令完成（`wait` 或 `host_accessor`）                            |

表中两列：「同步」，「影响」。原则：**尽量让主机一直向前提交，只在必须读取结果时才等待**。

## 重叠传输与计算

使用**多个队列**让拷贝与计算并发：

``` cpp
sycl::queue qc, qm;                                           // 计算队列与拷贝队列（可能映射到不同硬件引擎）
for (int k = 0; k < chunks; ++k) {
    auto ec = qm.memcpy(dev[k % 2], host + k * S, S * sizeof(float));     // 拷贝第 k 块
    auto ek = qc.submit([&](sycl::handler& h) {
        h.depends_on(ec);                                       // 等待第 k 块到达
        h.parallel_for(S, kernel_on(dev[k % 2]));               // 处理第 k 块（同时拷贝第 k+1 块）
    });
}
qc.wait();
```

这是双缓冲流水线：拷贝与计算重叠，见《[Pipeline](/0146_PARA_Patterns_Pipeline)》《[Stream
与异步](/0178_GPU_CUDA_Stream)》。**使用 pinned（host
USM）内存**才能达到最高的异步拷贝带宽。硬件上，Intel GPU
有独立的拷贝引擎（Blitter）、计算引擎与媒体引擎，可用 `intel_gpu_top`
观察，见《[intel-gpu-tools](https://junxnone.github.io/xwiki/#/0169_Hardware_GPU_iGPU_Tools_intelgputools)》。

## 事件剖析（Profiling）

``` cpp
sycl::queue q{sycl::property::queue::enable_profiling()};
auto e = q.parallel_for(N, kernel);
e.wait();
uint64_t t0 = e.get_profiling_info<sycl::info::event_profiling::command_start>();
uint64_t t1 = e.get_profiling_info<sycl::info::event_profiling::command_end>();
double ms = (t1 - t0) * 1e-6;                                  // 纳秒 → 毫秒：设备上的内核执行时间
```

| 时间点              | 含义         |
| ---------------- | ---------- |
| `command_submit` | 命令被提交到队列   |
| `command_start`  | 设备**开始执行** |
| `command_end`    | 设备**执行结束** |

表中两列：「时间点」，「含义」。`start→end` 是**纯设备执行时间**，不含主机提交与排队；对比 `submit→start`
可看**排队/依赖等待**。更深入的分析用 VTune GPU 工具，见《[Vtune GPU
Hotspots](/0069_Tools_Vtune_AT_GPUHotspots)》。

## 异常处理

SYCL 内核/运行时错误是**异步异常**，**不会在出错的提交处抛出**，需要**异步异常处理器**：

``` cpp
auto handler = [](sycl::exception_list el) {
    for (auto& p : el) try { std::rethrow_exception(p); } catch (sycl::exception& e) { std::cerr << e.what() << "\n"; }
};
sycl::queue q{sycl::default_selector_v, handler};
// ... 提交 ...
q.wait_and_throw();       // 在这里触发异步异常处理器
```

不设置处理器时，异步异常会在队列销毁时导致 `terminate`。调试见《[DPC++
Debug](/0016_PARA_DPCPP_DEBUG)》。

## 小结

  - **Queue** 是命令入口，分**乱序（默认）/顺序（`in_order`）**，可有多个队列并发；
  - 每次提交返回 **event**，用于**依赖（`depends_on`）、等待、剖析**；
  - USM 乱序队列需**显式依赖**，Buffer 模型自动；
  - 性能：**避免每个内核后 `wait`、批量提交、多队列重叠传输与计算**；
  - 用 `enable_profiling` 取内核时间，用 `wait_and_throw` 处理异步异常。

## Reference

  - [SYCL 2020 Specification: queue and
    event](https://registry.khronos.org/SYCL/specs/sycl-2020/html/sycl-2020.html)
