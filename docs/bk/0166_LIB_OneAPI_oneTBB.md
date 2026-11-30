-----

| Title     | LIB OneAPI oneTBB                                  |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:43:48Z`                             |
| Updated @ | `2026-11-30T10:43:48Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/166) |

-----

# oneTBB

**oneTBB（oneAPI Threading Building Blocks）** 是 Intel 开源的 **C++
任务并行库**。它的核心理念是：程序员只描述**可以并行的任务**，**线程管理、任务调度、负载均衡**交给运行时的**工作窃取调度器**处理。它提供**并行算法**（`parallel_for/reduce/scan/sort/pipeline`）、**并发容器**、**同步原语**、**内存分配器**、**Flow
Graph**。是 oneAPI 并行库的一部分，也是 **C++17 并行 STL（libstdc++ 的
`<execution>`）的常见后端**。oneAPI
总览见《[oneAPI](/0039_LIB_OneAPI)》，并行模式见《[Parallel
Patterns](/0014_PARA_Patterns)》。

## 组成总览

``` mermaid
flowchart TB
    A["并行算法<br/>parallel_for / reduce / scan / sort / pipeline / invoke / for_each"] --> S["任务调度器<br/>(线程池 + 工作窃取)"]
    B["Flow Graph<br/>数据流 / 依赖图"] --> S
    C["并发容器<br/>concurrent_vector / queue / hash_map …"] --> S
    D["内存分配器<br/>scalable_allocator / cache_aligned_allocator"] --> S
    E["同步与线程局部<br/>mutex / spin_rw_mutex / enumerable_thread_specific"] --> S
```

图中：所有高层组件都建立在**任务调度器**之上；调度器管理线程池，把任务分配给线程。

| 组件             | 说明                                                                                                                         | 文章                                                                                                                                           |
| -------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **并行算法**       | `parallel_for`、`parallel_reduce`、`parallel_scan`、`parallel_sort`、`parallel_invoke`、`parallel_for_each`、`parallel_pipeline` | 《[parallel\_for 与 parallel\_reduce](/0154_PARA_TBB_ParallelFor)》《[Scan](/0145_PARA_Patterns_Scan)》《[Pipeline](/0146_PARA_Patterns_Pipeline)》 |
| **Flow Graph** | 节点-边的数据流                                                                                                                   | 《[Flow Graph](/0155_PARA_TBB_FlowGraph)》                                                                                                     |
| **并发容器**       | 线程安全的容器                                                                                                                    | 《[并发容器](/0156_PARA_TBB_Containers)》                                                                                                          |
| **任务调度**       | 工作窃取、`task_group`、`task_arena`                                                                                             | 《[Work Stealing](/0157_PARA_TBB_WorkStealing)》                                                                                               |
| **内存分配**       | `scalable_allocator`（可扩展分配器）、`cache_aligned_allocator`                                                                     | 《[Mem Allocator](/0074_Mem_Allocator)》                                                                                                       |
| **线程局部存储**     | `enumerable_thread_specific`、`combinable`                                                                                  | 《[并发容器](/0156_PARA_TBB_Containers)》                                                                                                          |
| **同步**         | `spin_mutex`、`queuing_mutex`、`spin_rw_mutex`、`speculative_spin_mutex`（TSX）                                                 | 《[锁竞争](/0158_PARA_Sync_LockContention)》                                                                                                      |

表中三列：「组件」，「说明」，「文章」。

## 快速上手

``` cpp
#include <oneapi/tbb.h>
#include <vector>

int main() {
    std::vector<float> a(1'000'000, 1.f), b(1'000'000, 2.f), c(1'000'000);
    tbb::parallel_for(tbb::blocked_range<size_t>(0, a.size()),
        [&](const tbb::blocked_range<size_t>& r) {
            for (size_t i = r.begin(); i != r.end(); ++i) c[i] = a[i] + b[i];
        });
}
```

``` bash
# 安装
sudo apt install libtbb-dev            # 或 oneAPI Base Toolkit、conda install tbb-devel、源码 CMake
# 编译与链接
g++ -O3 -std=c++17 main.cpp -ltbb -o app
# CMake
find_package(TBB REQUIRED)  target_link_libraries(app TBB::tbb)
```

## 线程数与并发控制

``` cpp
// 全局限制最大线程数（影响整个进程中的 TBB 调度）
tbb::global_control gc(tbb::global_control::max_allowed_parallelism, 8);
// 用 task_arena 为某段代码指定独立的并发度（隔离）
tbb::task_arena arena(4);
arena.execute([&] { tbb::parallel_for(...); });
```

  - 默认使用**全部可用逻辑核**（遵循进程的亲和性/cgroup 限额）；
  - **与 OpenMP/MKL/OpenCV
    等叠加**时，要统一限制，防止**超额订阅**，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》；
  - `task_arena` 可以绑定到 **NUMA
    节点/核类型**（`tbb::task_arena::constraints`，用于混合架构
    P/E 核与 NUMA），见硬件系列《[Thread
    Director](https://junxnone.github.io/xwiki/#/0364_Hardware_CPU_Hybrid_ThreadDirector)》《[NUMA](https://junxnone.github.io/xwiki/#/0158_Hardware_NUMA)》。

## 设计优势

| 优势            | 说明                                                                                                  |
| ------------- | --------------------------------------------------------------------------------------------------- |
| **任务而非线程**    | 程序写成许多逻辑任务，调度器映射到少量线程；任务数 ≫ 线程数（并行松弛），自动均衡                                                          |
| **工作窃取**      | 动态负载均衡、局部性好，见《[Work Stealing](/0157_PARA_TBB_WorkStealing)》                                         |
| **可组合**       | 嵌套并行不会线程爆炸，多个库都用 TBB 时共享线程池，见《[嵌套并行](/0153_PARA_OpenMP_Nested)》                                     |
| **纯 C++ 库**   | 不需要编译器扩展；lambda 友好；跨平台（x86/ARM，Linux/Windows/macOS）                                                 |
| **丰富的并发数据结构** | 开箱即用                                                                                                |
| **可扩展分配器**    | `scalable_allocator` 避免多线程 malloc 争用，见《[jemalloc 与 tcmalloc](/0115_Mem_Allocator_JemallocTcmalloc)》 |

表中两列：「优势」，「说明」。

## 与 OpenMP 的选择

| 倾向 TBB                | 倾向 OpenMP                                                                                                         |
| --------------------- | ----------------------------------------------------------------------------------------------------------------- |
| 不规则/递归/嵌套并行，动态任务      | 规则循环并行，快速加并行指令                                                                                                    |
| 需要并发容器、流图、复杂 C++ 结构   | C/Fortran 代码、HPC 传统代码                                                                                             |
| 作为库嵌入（不想要 OpenMP 运行时） | 需要 GPU 卸载（`target`），见《[OpenMP Offload](/0024_PARA_OpenMP_Offload)》                                                |
| 需要可组合性                | 需要 `simd`、`proc_bind` 等对硬件的精细控制，见《[OpenMP SIMD](/0025_PARA_OpenMP_SIMD)》《[OpenMP 绑核](/0027_PARA_OpenMP_BindCore)》 |

表中两列：「倾向 TBB」，「倾向 OpenMP」。二者可以共存，但要注意线程数。

## 调试与分析

  - **VTune Threading / HPC**：显示 TBB 任务、等待、负载不均衡，见《[Vtune
    Threading](/0065_Tools_Vtune_AT_Threading)》；
  - **Flow Graph Analyzer**：可视化流图；
  - 调试死锁/竞争用 ThreadSanitizer、Intel Inspector；
  - 小任务开销：任务粒度调节，见《[Work 与 Span](/0089_OPT_Model_WorkSpan)》。

## 小结

  - oneTBB = **任务并行 C++ 库**：并行算法 + 工作窃取调度 + 并发容器 + Flow Graph + 可扩展分配器；
  - 理念：**描述任务，让运行时调度**；可组合、不规则友好；
  - 注意**线程数统一控制、粒度、与其他运行时共存**；
  - 是 **C++17 并行 STL 的常见后端**，见《[C++17 并行 STL](/0167_LIB_ParallelSTL)》。

## Reference

  - [oneTBB GitHub](https://github.com/oneapi-src/oneTBB)
  - [oneTBB 文档](https://oneapi-src.github.io/oneTBB/)
  - Reinders et al., *Pro TBB: C++ Parallel Programming with Threading
    Building Blocks*
