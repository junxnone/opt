-----

| Title     | PARA Patterns Reduction                            |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:34:11Z`                             |
| Updated @ | `2026-11-30T10:34:11Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/144) |

-----

# Reduction

**Reduction（归约）**
把一个集合的所有元素用一个**二元结合运算**合并成一个结果：求和、乘积、最大/最小值、逻辑与/或、点积、统计直方图等。串行实现有一条长依赖链；并行化的关键是利用**结合律**把运算重新组织成**树形**。归约是并行计算中最常见、也最容易出错（竞争、浮点结果不一致）的模式之一。总览见《[Parallel
Patterns](/0014_PARA_Patterns)》。

## 串行与树形

``` cpp
// 串行：n-1 次依赖的加法
float sum = 0;
for (int i = 0; i < n; ++i) sum += a[i];
```

``` mermaid
flowchart TB
    a0["a0"] --> s01["a0+a1"]
    a1["a1"] --> s01
    a2["a2"] --> s23["a2+a3"]
    a3["a3"] --> s23
    a4["a4"] --> s45["a4+a5"]
    a5["a5"] --> s45
    a6["a6"] --> s67["a6+a7"]
    a7["a7"] --> s67
    s01 --> s03["(a0..a3)"]
    s23 --> s03
    s45 --> s47["(a4..a7)"]
    s67 --> s47
    s03 --> r["总和"]
    s47 --> r
```

图中：8 个元素两两相加，逐层合并，**3 层（$\\log\_2 8$）即可完成**；同一层的加法**互相独立，可以并行**。

Work-Span 分析（见《[Work 与 Span](/0089_OPT_Model_WorkSpan)》）：

$$ T\_1 = O(n),\\qquad T\_\\infty = O(\\log n) $$

其中 $T\_1$ 是总运算量（$n-1$ 次加法），$T\_\\infty$ 是树的深度。并行度 $\\approx n/\\log n$，在
$p\\ll n$ 时，实际策略是\*\*"局部串行 + 全局树"\*\*。

## 实际并行策略

``` mermaid
flowchart LR
    A["数据分成 p 块"] --> B["每个线程在自己的块上<br/>串行（或 SIMD）累加 → 局部结果"]
    B --> C["对 p 个局部结果做树形合并<br/>→ 最终结果"]
```

图中：

  - 数据按线程切块，**每线程内先做局部归约**（快、无同步，可用 SIMD、多累加器）；
  - 只有\*\*少量的局部结果（每线程一个）\*\*需要跨线程合并，开销小。

### OpenMP

``` cpp
double sum = 0;
#pragma omp parallel for reduction(+:sum)
for (int i = 0; i < n; ++i) sum += a[i];
```

`reduction(+:sum)` 让每个线程拥有 `sum` 的私有副本（初值为运算的单位元），循环结束后自动合并。支持 `+ * & |
^ && || min max` 与自定义归约（`declare reduction`），见《[OpenMP
Directives](/0020_PARA_OpenMP_Directives)》《[OpenMP
变量](/0021_PARA_OpenMP_VAR)》。

### SIMD 归约

向量内也需要归约：用**多个向量累加器**逐元素相加，**最后**才做一次**水平归约**（把一个向量的各通道加起来），因为水平相加慢，见《[AVX-512
实战](/0133_PARA_SIMD_AVX512)》。浮点向量化归约要求允许重排，见《[快速数学](/0136_OPT_Math_FastMath)》或
`#pragma omp simd reduction(+:sum)`。

### C++ 与 TBB

``` cpp
// C++17
double s = std::reduce(std::execution::par_unseq, a.begin(), a.end(), 0.0);   // 允许重排
// TBB
double s = tbb::parallel_reduce(tbb::blocked_range<size_t>(0, n), 0.0,
    [&](const tbb::blocked_range<size_t>& r, double init) {
        for (size_t i = r.begin(); i != r.end(); ++i) init += a[i];
        return init; },
    std::plus<double>());
```

注意 **`std::accumulate` 是严格串行顺序**，`std::reduce` 才允许并行。见《[C++17 并行
STL](/0167_LIB_ParallelSTL)》《[parallel\_for 与
parallel\_reduce](/0154_PARA_TBB_ParallelFor)》。

## 常见陷阱

| 陷阱           | 说明                                                                                 | 解决                                                      |
| ------------ | ---------------------------------------------------------------------------------- | ------------------------------------------------------- |
| **数据竞争**     | 多线程同时 `sum += a[i]` 写同一个变量                                                         | 用 `reduction`、局部累加、原子（慢）                                |
| **用原子操作做归约** | 每次累加都 `atomic_add`，所有线程争用一个缓存行，**慢到无扩展性**，见《[锁竞争](/0158_PARA_Sync_LockContention)》 | 先局部累加再合并                                                |
| **伪共享**      | 每线程的局部结果数组 `partial[tid]` 紧挨着存放，同一 Cache Line 被多线程写                                | 填充/对齐到 64 字节，见《[Memory Cacheline](/0036_Mem_CacheLine)》 |
| **浮点结果不一致**  | 浮点加法不满足结合律，**线程数/调度不同 → 求和顺序不同 → 结果略有不同**，甚至每次运行都不同                                | 固定归约结构（固定分块与合并顺序），或用更高精度/补偿求和（Kahan）、可复现归约库             |
| **非结合运算**    | 减法、除法不满足结合律，不能随意重排                                                                 | 重新表述（如把减法变成加负数）                                         |
| **单位元错误**    | 每个线程的私有初值必须是运算的**单位元**（加法 0、乘法 1、min 为 +∞）                                         | 使用 `reduction` 子句自动处理                                   |
| **大对象归约**    | 归约变量是大数组（如直方图，每线程一份副本），合并成本高                                                       | 分段并行合并，或每线程私有直方图再树形合并                                   |

表中三列：「陷阱」，「说明」，「解决」。

## 浮点归约的可复现性

浮点求和的结果依赖顺序，原因及改进见《[快速数学](/0136_OPT_Math_FastMath)》与硬件系列《[IEEE 754](https://junxnone.github.io/xwiki/#/0350_Hardware_Precision_IEEE754)》。要获得**位级可复现**的结果：

1.  **固定分块方式与合并树**，与线程数/调度无关（如按固定大小的块计算局部和，再按固定顺序合并）；
2.  用**确定性归约**（如 oneTBB 的 `parallel_deterministic_reduce`）；
3.  使用**预舍入/整数化**（把浮点转成定点累加）或 **高精度累加器**（superaccumulator）；
4.  使用 **Kahan/Neumaier 补偿求和**减少误差（但不保证可复现）；
5.  比较结果用**容差**，不要用 `==`。

## 前缀归约的关系

**Scan（前缀和）**
是归约的"保留中间结果"版本：输出每个前缀的归约值，见《[Scan](/0145_PARA_Patterns_Scan)》。

## 小结

  - 归约 = **用结合运算合并成一个值**，利用**结合律**做成树形，$T\_\\infty=O(\\log n)$；
  - 实用策略：**局部归约（SIMD/多累加器）+ 少量全局合并**；
  - 用 OpenMP `reduction`、`std::reduce`、`tbb::parallel_reduce`；
  - 避免**原子竞争、伪共享**；注意**浮点不可复现**与**单位元**。

## Reference

  - Guy Blelloch, *Prefix Sums and Their Applications*
  - [OpenMP: reduction clause](https://www.openmp.org/specifications/)
