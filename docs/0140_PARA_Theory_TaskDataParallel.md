---
Title | PARA Theory TaskDataParallel
-- | --
Created @ | `2026-11-30T10:33:59Z`
Updated @| `2026-11-30T10:33:59Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/opt/issues/140)

---
# 任务并行与数据并行

并行计算最基本的两种分解方式是 **数据并行（Data Parallelism）** 和 **任务并行（Task Parallelism）**。选择哪一种（或组合），决定了程序的并行度、负载均衡和使用的编程工具。总览见《[并行计算](/0023_PARA)》和《[Parallel Patterns](/0014_PARA_Patterns)》。

## 区别

```mermaid
flowchart LR
    subgraph D["数据并行：同一操作，不同数据"]
        d0["数据 [0..n)"] --> d1["线程1: f(数据块1)"]
        d0 --> d2["线程2: f(数据块2)"]
        d0 --> d3["线程3: f(数据块3)"]
    end
    subgraph T["任务并行：不同操作，（可能）不同数据"]
        t0["输入"] --> t1["线程1: 任务 A"]
        t0 --> t2["线程2: 任务 B"]
        t0 --> t3["线程3: 任务 C"]
    end
```

图中：

- **数据并行**：把**数据**切成块，**每个处理单元对不同块执行相同的操作**（如对数组每个元素做同样的计算），并行度随数据规模增长；
- **任务并行**：把**程序分成多个不同的任务**，每个处理单元执行不同的任务（如一个线程解码、一个处理、一个编码）。

| 维度 | 数据并行 | 任务并行 |
| -- | -- | -- |
| 并行度来源 | 数据量 | 任务数量/结构 |
| 各单元做的事 | 相同操作 | 不同操作 |
| 可扩展性 | 通常**很好**（数据越多并行度越高） | 受限于任务数，往往较有限 |
| 负载均衡 | 数据均匀时容易；不均匀需动态调度 | 任务耗时不同时困难 |
| 同步 | 少（通常只有开头结尾），归约时需要 | 取决于任务间依赖，可能频繁 |
| 典型例子 | 数组/矩阵运算、图像滤波、蒙特卡洛 | 流水线、生产者-消费者、游戏引擎的子系统、编译器各阶段 |
| 典型工具 | `omp parallel for`、SIMD、GPU 内核、`parallel_for` | `omp task`、线程池、`std::async`、TBB flow graph |

表中三列：「维度」，「数据并行」，「任务并行」。

## 数据并行

最常见、最容易扩展：

```cpp
#pragma omp parallel for
for (int i = 0; i < n; ++i) c[i] = a[i] + b[i];     // 每个线程处理一段下标
```

- **SIMD**（单指令多数据）和 **GPU** 的 SIMT 都是数据并行的硬件形态，见《[SIMD](/0013_PARA_SIMD)》和《[SPMD 与 SIMD](/0141_PARA_Theory_SPMD)》；
- 核心问题：**如何切分**（块、循环、递归二分）、**如何均衡**（静态/动态调度，见《[schedule 调度策略](/0152_PARA_OpenMP_Schedule)》）、**如何归约**（见《[Reduction](/0144_PARA_Patterns_Reduction)》）；
- 受限因素：**内存带宽**、**同步**、**负载不均**。

## 任务并行

不同任务可以**并发执行**，只要它们的依赖允许：

```cpp
#pragma omp parallel
#pragma omp single
{
    #pragma omp task
    taskA();
    #pragma omp task
    taskB();
    #pragma omp taskwait         // 等待 A、B 完成
    taskC();                      // C 依赖 A 和 B
}
```

任务之间的依赖构成一个 **DAG**，其**并行度**可以用 Work/Span 分析，见《[Work 与 Span](/0089_OPT_Model_WorkSpan)》。常见形式：

| 形式 | 说明 |
| -- | -- |
| **流水线（Pipeline）** | 数据依次流过多个阶段，各阶段由不同线程并发处理不同数据项，见《[Pipeline](/0146_PARA_Patterns_Pipeline)》 |
| **生产者-消费者** | 一部分线程产生任务/数据，另一部分处理，通过队列连接 |
| **分治（Fork-Join）** | 递归地把问题分成子任务并行，再合并，见《[Fork-Join](/0147_PARA_Patterns_ForkJoin)》 |
| **功能分解** | 把程序按功能分模块，各模块并行（渲染、物理、AI） |
| **事件驱动/异步** | 任务到达时才运行，如 I/O 完成回调 |

表中两列：「形式」，「说明」。

## 混合使用

实际程序常把两者**组合**：

- **任务并行在外层，数据并行在内层**：不同任务各自内部用 SIMD/OpenMP 做数据并行；
- **流水线中的每个阶段是数据并行**：如视频处理：解码（任务）→ 对每帧的像素并行滤波（数据）→ 编码（任务）；
- **多层并行**：节点间用 MPI（任务/数据划分），节点内用 OpenMP 线程，核内用 SIMD，见《[MPI + OpenMP 混合](/0162_PARA_OpenMPI_Hybrid)》。

## 如何选择

| 情形 | 建议 |
| -- | -- |
| 对大批量相同结构的数据做相同计算 | **数据并行** |
| 计算由多个性质不同的阶段构成、各阶段可以重叠 | **流水线（任务并行）** |
| 递归/不规则的问题（树遍历、图搜索） | **任务并行（动态任务，工作窃取）**，见《[Work Stealing](/0157_PARA_TBB_WorkStealing)》 |
| 有 I/O 与计算混合 | 任务并行：用线程/异步重叠等待与计算 |
| 要用 GPU/SIMD | 数据并行 |
| 并行度要随机器核数扩展 | 优先数据并行或可无限细分的任务 |

表中两列：「情形」，「建议」。

## 常见陷阱

1. **任务粒度**：任务太细，调度开销超过计算；太粗，并行度不足、负载不均；常见经验是任务耗时远大于几微秒；
2. **共享数据与竞争**：任务/数据块之间如果写同一数据，需要同步或归约；
3. **负载不均**：数据并行时每块耗时不同（如稀疏/不规则），要动态调度；
4. **任务并行的瓶颈阶段**：流水线吞吐由**最慢阶段**决定，见《[Pipeline](/0146_PARA_Patterns_Pipeline)》；
5. **扩展性**：任务并行的并行度有限，核数多了无事可做，评估用《[Scalability](/0079_OPT_Method_Scalability)》。

## 小结

- **数据并行**：同一操作作用于不同数据，**并行度随数据增长**，最容易扩展；
- **任务并行**：不同任务并发，适合**流水线、递归、异构功能**；
- 常**组合使用**：外层任务、内层数据；
- 注意**粒度、竞争、负载均衡、最慢阶段**。

## Reference

- Mattson, Sanders, Massingill, *Patterns for Parallel Programming*
- [Wikipedia: Data parallelism](https://en.wikipedia.org/wiki/Data_parallelism), [Task parallelism](https://en.wikipedia.org/wiki/Task_parallelism)

