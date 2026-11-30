-----

| Title     | OPT Model WorkSpan                                |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:09:30Z`                            |
| Updated @ | `2026-11-30T10:09:30Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/89) |

-----

# Work 与 Span

**Work-Span 模型**（又叫 Work-Depth
模型）是分析**并行算法**性能的基本工具：用两个量就能推出并行程序在任意核数下的**加速比上限**，而且与具体机器无关。它回答："这个算法**本质上有多少并行度**？"。对应的实现层面（线程、任务）见《[并行计算理论](/0012_PARA_Theory)》和《[Parallel
Patterns](/0014_PARA_Patterns)》。

## 两个量

把一个并行程序看成**任务依赖图（DAG）**：节点是任务（一小段串行计算），边是依赖关系。

  - **Work（工作量）$T\_1$**：所有任务的总耗时，即**在单个处理器上执行全部任务所需的时间**；
  - **Span（跨度）$T\_\\infty$**：DAG
    中**最长依赖链（关键路径）**的耗时，即**即使有无限多处理器也无法低于的时间**。

<!-- end list -->

``` mermaid
flowchart LR
    A["起始"] --> B1["任务 B1"] & B2["任务 B2"] & B3["任务 B3"]
    B1 --> C["汇合 C"]
    B2 --> C
    B3 --> C
    C --> D["任务 D"]
```

图中：

  - 先有一个起始任务，接着 B1、B2、B3 三个**互相独立**的任务可以并行，然后汇合到 C，最后做 D；
  - **Work** = 所有任务耗时之和；
  - **Span** = 起始 → (B1/B2/B3 中最慢的一个) → C → D 这条最长链的耗时；
  - 并行度由 Work 与 Span 的比值体现。

## 并行度与加速比上限

$$ P\_{\\text{par}} = \\frac{T\_1}{T\_\\infty} $$

其中：

  - $P\_{\\text{par}}$：**并行度（parallelism）**，表示平均每个时间步能同时执行多少任务，它是**加速比的天花板**；
  - $T\_1$：Work，单核耗时；
  - $T\_\\infty$：Span，无限核耗时。

$p$ 个处理器上的执行时间 $T\_p$ 满足两个下界：

$$ T\_p \\ge \\frac{T\_1}{p}, \\qquad T\_p \\ge T\_\\infty $$

其中：

  - 第一个不等式：**Work 定律**，$p$ 个处理器最多让时间缩短 $p$ 倍；
  - 第二个不等式：**Span 定律**，不管多少处理器，都不能快过关键路径。

合起来，**加速比 $S\_p=T\_1/T\_p \\le \\min(p, P\_{\\text{par}})$**。例如 $T\_1 =
1000$、$T\_\\infty = 50$，则并行度为 20：用超过 20 个核基本没有额外收益。

### 贪心调度的上界（Brent 定理）

使用**贪心调度器**（有空闲处理器且有就绪任务就执行）时：

$$ T\_p \\le \\frac{T\_1}{p} + T\_\\infty $$

其中 $T\_p$ 是 $p$ 个处理器上的时间。这说明**任务窃取等动态调度器**（如 TBB、Cilk，见《[Work
Stealing](/0157_PARA_TBB_WorkStealing)》）可以达到接近最优：实际时间不超过"理想均分"加上"关键路径"。

## 例子

| 算法                      | Work $T\_1$   | Span $T\_\\infty$ | 并行度                     |
| ----------------------- | ------------- | ----------------- | ----------------------- |
| 数组求和（树形归约）              | $O(n)$        | $O(\\log n)$      | $O(n/\\log n)$（很高）      |
| 数组求和（串行累加）              | $O(n)$        | $O(n)$            | $O(1)$（无并行）             |
| 前缀和（Scan，并行版）           | $O(n)$        | $O(\\log n)$      | $O(n/\\log n)$          |
| 矩阵乘（$n\\times n$，逐元素并行） | $O(n^3)$      | $O(\\log n)$      | 很高                      |
| 并行归并排序（串行 merge）        | $O(n\\log n)$ | $O(n)$            | $O(\\log n)$（merge 成瓶颈） |
| 单链表遍历                   | $O(n)$        | $O(n)$            | $O(1)$                  |

表中四列：算法及其 Work、Span 与并行度。归约的树形写法和 Scan
见《[Reduction](/0144_PARA_Patterns_Reduction)》《[Scan](/0145_PARA_Patterns_Scan)》。可见**同样的
Work，Span 不同，可扩展性天差地别**。

## 如何使用

1.  **设计阶段**：先估算 Span，若关键路径是 $O(n)$ 而 Work 也是
    $O(n)$，说明算法本身并行度有限，再多线程也没用，要换算法（例如改树形归约）；
2.  **预测上限**：用 $P\_{\\text{par}}$ 判断**需要多少核有意义**；
3.  **与 Amdahl 的联系**：串行部分占比 $s$，对应 Span 中不可并行的部分；Work-Span 提供了更精细的分析（任务
    DAG 而不是简单的串/并比例），见《[Scalability](/0079_OPT_Method_Scalability)》；
4.  **实测对照**：测得加速比远低于
    $\\min(p,P\_{\\text{par}})$，说明有**调度、同步、带宽、不均衡**等额外开销。

## 一些补充

  - **粒度**：任务太小，调度开销超过计算；任务太大，并行度不足。需要选择合适的**任务粒度（grain size）**，TBB 的
    `parallel_for` 默认用 auto partitioner 处理，见《[parallel\_for 与
    parallel\_reduce](/0154_PARA_TBB_ParallelFor)》；
  - **松弛度（parallel slackness）**：并行度远大于处理器数 $P\_{\\text{par}} \\gg p$
    时，贪心调度接近线性加速，所以**任务数应远多于核数**；
  - 模型忽略了通信、缓存、内存带宽，只衡量**算法并行性**。

## 小结

  - **Work $T\_1$** 是总工作量，**Span $T\_\\infty$** 是关键路径长度；
  - 并行度 $P\_{\\text{par}}=T\_1/T\_\\infty$
    是加速比的**天花板**，$T\_p\\ge\\max(T\_1/p,,T\_\\infty)$；
  - 贪心/任务窃取调度可达 $T\_1/p+T\_\\infty$；
  - 设计并行算法时**降低 Span** 比单纯增加线程更重要。

## Reference

  - Blumofe & Leiserson, *Scheduling Multithreaded Computations by Work
    Stealing*, JACM 1999
  - Cormen et al., *Introduction to Algorithms*, 第 27 章 Multithreaded
    Algorithms
