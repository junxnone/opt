-----

| Title     | PARA Patterns Map                                  |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:34:08Z`                             |
| Updated @ | `2026-11-30T10:34:08Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/143) |

-----

# Map

**Map（映射）**
是最简单、最理想的并行模式：**对集合中的每个元素独立地应用同一个函数，元素之间互不依赖**。因为没有依赖、没有通信，它是\*\*"天然并行"（embarrassingly
parallel）\*\* 的典型，也是数据并行的基础。总览见《[Parallel
Patterns](/0014_PARA_Patterns)》，数据并行见《[任务并行与数据并行](/0140_PARA_Theory_TaskDataParallel)》。

## 定义

给定输入序列 $x\_0, x\_1, \\dots, x\_{n-1}$ 与函数 $f$，输出：

$$ y\_i = f(x\_i),\\qquad i = 0,\\dots,n-1 $$

其中：

  - $x\_i$：第 $i$ 个输入元素；
  - $f$：对**单个元素**的计算，**不读取其他输出、不依赖其他元素的结果**（可以读取共享的只读数据）；
  - $y\_i$：对应的输出；各个 $y\_i$ 可以**以任意顺序、同时**计算。

<!-- end list -->

``` mermaid
flowchart LR
    x0["x0"] --> f0["f"] --> y0["y0"]
    x1["x1"] --> f1["f"] --> y1["y1"]
    x2["x2"] --> f2["f"] --> y2["y2"]
    x3["x3"] --> f3["f"] --> y3["y3"]
```

图中：四个元素各自独立地经过同一函数 `f`，**之间没有任何连线（依赖）**，因此可以同时执行。

## 并行性分析

Map 的 Work-Span 分析（见《[Work 与 Span](/0089_OPT_Model_WorkSpan)》）：

  - Work：$T\_1 = n\\cdot t\_f$（$t\_f$ 为单个元素耗时）；
  - Span：$T\_\\infty = t\_f$（只有一个元素的时间，加上启动并行的开销）；
  - 并行度：$T\_1/T\_\\infty = n$，**与元素个数相同**，在理论上可以用 $n$ 个处理器获得 $n$ 倍加速。

实际受限于**内存带宽**（若 $f$ 很简单，如 `a[i]+b[i]`，每个元素读写的字节远大于运算，Map
是**带宽受限**的）与**调度开销**，见《[Roofline
分析](/0107_Tools_Advisor_Roofline)》。

## 实现方式

| 层次             | 写法                                                                                      |
| -------------- | --------------------------------------------------------------------------------------- |
| **SIMD**       | 向量化循环，一条指令处理多个元素，见《[SIMD](/0013_PARA_SIMD)》                                             |
| **OpenMP**     | `#pragma omp parallel for`                                                              |
| **C++17 并行算法** | `std::transform(std::execution::par_unseq, …)`，见《[C++17 并行 STL](/0167_LIB_ParallelSTL)》 |
| **TBB**        | `tbb::parallel_for`，见《[parallel\_for 与 parallel\_reduce](/0154_PARA_TBB_ParallelFor)》   |
| **GPU**        | 每个线程处理一个（或几个）元素，见《[NDRange](/0018_PARA_NDRange)》                                        |
| **分布式**        | 各节点处理自己分到的数据块（MapReduce 的 Map 阶段）                                                       |

表中两列：「层次」，「写法」。

``` cpp
// OpenMP
#pragma omp parallel for simd
for (int i = 0; i < n; ++i) y[i] = f(x[i]);

// C++17
std::transform(std::execution::par_unseq, x.begin(), x.end(), y.begin(), f);
```

## 变体

| 变体                                | 说明                                                                                                          |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **多输入 Map（zip/stencil 风格的"逐元素"）** | `y[i] = f(a[i], b[i], c[i])`，如向量加法                                                                          |
| **Stencil**                       | `y[i] = f(x[i-1], x[i], x[i+1])` **读取邻居**，仍是 Map 的扩展（输出互相独立，但输入有重叠），见《[Stencil 优化](/0139_OPT_Case_Stencil)》 |
| **Gather/Scatter 版 Map**          | 通过索引间接读写，注意**写冲突**（Scatter 到相同位置）见《[Gather 与 Scatter](/0134_PARA_SIMD_GatherScatter)》                       |
| **Map 与随机数**                      | 每个元素需要随机数时，要用**独立的随机数流**（Philox/Counter-based RNG），否则产生竞争或相关性                                               |
| **Map 后接 Reduce（MapReduce）**      | 先逐元素变换，再归约汇总，见《[Reduction](/0144_PARA_Patterns_Reduction)》                                                  |

表中两列：「变体」，「说明」。

## 注意事项

1.  **确认独立性**：`f` 不能修改被其他元素读取的共享数据；有输出别名（`y` 与 `x` 重叠）时要小心，见《[指针别名与
    restrict](/0132_Loop_Vectorization_Restrict)》；
2.  **负载均衡**：若 $t\_f$ **随元素变化很大**（如稀疏/不规则），用动态调度，见《[schedule
    调度策略](/0152_PARA_OpenMP_Schedule)》；
3.  **粒度**：若 $t\_f$ 很小（几 ns），逐元素调度开销远大于计算，应**成块处理**（每个任务处理一段）；
4.  **内存带宽**：简单函数的 Map 很快饱和带宽，再增加线程也不提速；可以**融合多个 Map**（`y=f(g(x))`
    一次遍历）减少内存访问，见《[循环合并](/0063_Loop_Fusion)》；
5.  **NUMA**：初始化数据的线程划分应与 Map 一致（first-touch），见《[NUMA](/0072_Mem_NUMA)》；
6.  **副作用**：`f` 里打印、写文件、改全局变量会引入竞争或顺序依赖。

## 小结

  - Map = **对每个元素独立应用同一函数**，没有依赖，并行度 $=n$；
  - 最理想的并行模式，实现简单（SIMD、`omp parallel for`、`transform`、GPU 内核）；
  - 实际瓶颈常是**内存带宽**与**调度粒度**；
  - 配合**融合**与**NUMA 友好**初始化；后接归约即 MapReduce。

## Reference

  - McCool, Robison, Reinders, *Structured Parallel Programming:
    Patterns for Efficient Computation*
  - [Wikipedia: Embarrassingly
    parallel](https://en.wikipedia.org/wiki/Embarrassingly_parallel)
