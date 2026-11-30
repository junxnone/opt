-----

| Title     | PARA Patterns ForkJoin                             |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:34:20Z`                             |
| Updated @ | `2026-11-30T10:34:20Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/147) |

-----

# Fork-Join

**Fork-Join（分叉-汇合）**
是一种**递归的任务并行**模式：把问题分成若干**独立的子问题**（fork，并行执行），等所有子问题完成后再**合并结果**（join）。子问题可以继续递归地分叉，形成一棵任务树。归并排序、快速排序、树遍历、分治算法、斐波那契、N
皇后都自然适合。它是 **Cilk、OpenMP task、TBB、Java Fork/Join、`std::async`**
等运行时的核心模型。总览见《[Parallel
Patterns](/0014_PARA_Patterns)》。

## 结构

``` mermaid
flowchart TB
    R["solve(问题)"] --> Q{"规模足够小？"}
    Q -->|是（阈值/cutoff）| B["串行直接求解"]
    Q -->|否| F["fork：分成子问题 A、B"]
    F --> A["solve(A) 并行"]
    F --> Bn["solve(B) 并行"]
    A --> J["join：等待 A、B 完成"]
    Bn --> J
    J --> M["合并 A、B 的结果"]
```

图中：

  - 递归的每一层都**fork** 出子任务并行执行；
  - 规模降到**阈值（cutoff / grain size）** 以下时改为**串行求解**，避免任务太细；
  - 子任务全部完成（**join**）后，合并结果并返回上一层。

## 示例

``` cpp
// OpenMP task：并行归并排序
void msort(int* a, int* tmp, int n) {
    if (n < 4096) { std::sort(a, a + n); return; }          // cutoff：小规模串行
    int mid = n / 2;
    #pragma omp task shared(a, tmp)
    msort(a, tmp, mid);                                     // fork 左半
    #pragma omp task shared(a, tmp)
    msort(a + mid, tmp + mid, n - mid);                     // fork 右半
    #pragma omp taskwait                                    // join
    std::merge(a, a + mid, a + mid, a + n, tmp);            // 合并（此例串行）
    std::copy(tmp, tmp + n, a);
}
// 入口：#pragma omp parallel / #pragma omp single { msort(...); }
```

``` cpp
// TBB：parallel_invoke 表达 fork-join
tbb::parallel_invoke([&]{ left  = solve(a); },
                     [&]{ right = solve(b); });             // 两个任务并行，结束时自动 join
```

``` cpp
// C++ std::async
auto f = std::async(std::launch::async, solve, a);          // fork
auto r = solve(b);                                          // 当前线程做另一半
auto l = f.get();                                           // join
```

OpenMP task 见《[OpenMP Task](/0019_PARA_OpenMP_Task)》，TBB 见《[Flow
Graph](/0155_PARA_TBB_FlowGraph)》。

## 并行性分析（Work-Span）

以并行归并排序为例，**合并为串行**时：

$$ T\_1 = O(n\\log n),\\qquad T\_\\infty = O(n) $$

其中：

  - $T\_1$：总工作量，与串行归并排序相同；
  - $T\_\\infty$：关键路径长度，由最顶层那次长度为 $n$ 的**串行合并**主导（$n + n/2 + n/4 +
    \\cdots = O(n)$）；
  - 并行度 $T\_1/T\_\\infty = O(\\log n)$，**很低**，核数多了无事可做。

若把**合并也并行化**（用二分查找把两个有序序列切成可并行合并的块），则 $T\_\\infty = O(\\log^2
n)$，并行度显著提高。**可见：fork-join
并行度取决于递归树上"最慢路径"，各层的串行部分都要考虑**，见《[Work
与 Span](/0089_OPT_Model_WorkSpan)》。

## 调度：工作窃取

Fork-join 会产生**大量动态的小任务**，需要高效的运行时调度。主流方案是 **工作窃取（Work Stealing）**：

  - 每个线程有**自己的任务双端队列（deque）**；
  - 线程 fork 出的任务压入自己队列的一端，自己**从同一端取**（后进先出，局部性好）；
  - **空闲线程**从其他线程队列的**另一端偷**任务（取最老、通常也是最大的任务）；
  - 大多数情况下无需同步，开销低；窃取很少发生。

理论上，贪心/工作窃取调度保证 $T\_p \\le T\_1/p + O(T\_\\infty)$，见《[Work
Stealing](/0157_PARA_TBB_WorkStealing)》《[Work 与
Span](/0089_OPT_Model_WorkSpan)》。

## 设计要点

| 要点            | 说明                                                                                                          |
| ------------- | ----------------------------------------------------------------------------------------------------------- |
| **阈值 cutoff** | 子问题小于阈值就**串行**，否则任务开销（几十到几百 ns）压过计算；阈值通常使任务耗时 ≥ 数 μs 到数十 μs                                                 |
| **均衡切分**      | 切成大小相近的子问题；不均衡（如快速排序的坏 pivot）使并行度下降，可采用随机 pivot 或按大小再切                                                      |
| **避免共享写**     | 子任务写**互不重叠**的区域，避免竞争与伪共享，见《[Memory Cacheline](/0036_Mem_CacheLine)》                                         |
| **合并成为瓶颈**    | 合并（join 后）步骤的串行部分决定 Span，必要时并行化                                                                             |
| **内存/栈**      | 递归深度与任务数量过大会耗尽栈/内存；限制递归深度，大任务串行，小任务不再分叉                                                                     |
| **嵌套并行**      | fork-join 嵌套在已并行的区域内，要用能处理嵌套的运行时（TBB/OpenMP task），而不是 `omp parallel` 嵌套，见《[嵌套并行](/0153_PARA_OpenMP_Nested)》 |
| **异常与取消**     | 一个子任务失败时，如何取消其他子任务                                                                                          |
| **缓存友好**      | 递归自然产生**缓存无关（cache-oblivious）** 的局部性：子问题逐渐变小直到放进缓存，见《[Loop Tiling](/0125_Loop_Tiling)》                      |

表中两列：「要点」，「说明」。

## 与其他模式的关系

  - **Map** 可以看成 fork-join 的特例（一次性 fork $n$
    个子任务，无递归），见《[Map](/0143_PARA_Patterns_Map)》；
  - **Reduction** 的树形合并就是
    fork-join，见《[Reduction](/0144_PARA_Patterns_Reduction)》；
  - **Pipeline**
    则是不同形态的任务并行，见《[Pipeline](/0146_PARA_Patterns_Pipeline)》；
  - 与 **Cilk 的 `spawn`/`sync`** 一一对应。

## 小结

  - Fork-Join = **递归分叉子任务并行执行，再汇合**；适合分治算法；
  - 并行度由**任务树的关键路径**决定，注意串行的合并步骤；
  - 运行时用**工作窃取**调度；设计时要有**阈值、均衡切分、避免共享写**；
  - 可用 OpenMP task、TBB `parallel_invoke`、`std::async` 等实现。

## Reference

  - Blumofe & Leiserson, *Scheduling Multithreaded Computations by Work
    Stealing*, JACM 1999
  - [OpenMP: Task Construct](https://www.openmp.org/specifications/)
