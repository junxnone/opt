-----

| Title     | Loop Interchange                                   |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:23:59Z`                             |
| Updated @ | `2026-11-30T10:23:59Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/124) |

-----

# Loop Interchange

**循环交换（Loop Interchange）**
调换嵌套循环中**内外层的顺序**，目的是让**内层循环按内存连续的方向访问数据**，提高**空间局部性**与
**SIMD 向量化**的可能。它是最简单也最有效的缓存优化之一：同一个计算，仅仅交换两行
`for`，速度可能差几倍到十几倍。局部性原理见《[Mem
Locality](/0110_Mem_Locality)》，循环优化总览见《[Loop Optimization](/0049_Loop)》。

## 问题：行主序下的列访问

C/C++ 的二维数组是**行主序**（row-major）：`a[i][j]` 与 `a[i][j+1]` 在内存里相邻。

``` cpp
// 差：内层循环沿 i 变化，每次访问间隔一整行（N*4 字节）
for (int j = 0; j < N; ++j)
    for (int i = 0; i < N; ++i)
        sum += a[i][j];

// 好：交换后，内层沿 j 变化，访问连续
for (int i = 0; i < N; ++i)
    for (int j = 0; j < N; ++j)
        sum += a[i][j];
```

``` mermaid
flowchart LR
    subgraph B["差：按列访问（步长 = 行长）"]
        b1["a[0][0]"] -.跳一整行.-> b2["a[1][0]"] -.跳一整行.-> b3["a[2][0]"]
    end
    subgraph G["好：按行访问（步长 = 1 元素）"]
        g1["a[0][0]"] --> g2["a[0][1]"] --> g3["a[0][2]"]
    end
```

图中：

  - 按列访问时，每个元素都落在**不同的 Cache Line**，一条 64 字节的 Cache Line 只用到 4
    字节（FP32），**有效带宽仅 1/16**，而且步长为 2 的幂时还会引起 **Cache
    抖动**，见《[Memory Cacheline](/0036_Mem_CacheLine)》；
  - 按行访问时，一条 Cache Line 的 16 个元素全部用上，**硬件预取器**也能识别顺序模式，并且可以被**自动向量化**。

以 $N\\times N$ 的 `float` 数组遍历为例，Cache Line 为 64 字节，每次访问的缓存缺失近似：

$$ \\text{缺失次数}*{\\text{列序}} \\approx N^2,\\qquad
\\text{缺失次数}*{\\text{行序}} \\approx \\frac{N^2}{16} $$

其中：

  - $N^2$：元素总数；
  - 16：一条 Cache Line 容纳的 `float` 个数（$64/4$）；
  - 列序在数组远大于缓存时每次访问都缺失，行序则每 16 次访问才缺失一次，差距约 **16 倍**（实际受预取、缓存大小影响）。

## 什么时候可以交换（合法性）

交换必须**不改变计算结果**。若迭代之间存在**依赖**，交换可能违反依赖方向：

``` cpp
// 不能随意交换：a[i][j] 依赖 a[i-1][j+1]
for (int i = 1; i < N; ++i)
    for (int j = 0; j < N-1; ++j)
        a[i][j] = a[i-1][j+1] + 1;
```

用**依赖距离向量**判断：若交换后，依赖的方向向量的第一个非零分量变成负数，则交换非法。编译器会做**依赖分析**，只在可证明安全时自动交换。程序员要自行保证时，可用
`#pragma omp simd`/`ivdep` 等声明，但要先确认无依赖。

## 典型应用：矩阵乘

三重循环的顺序对性能影响很大。$C \\mathrel{+}= A B$（均为行主序）：

| 循环顺序    | 内层访问 `B` 的方式                | 性能                                   |
| ------- | --------------------------- | ------------------------------------ |
| `i-j-k` | `B[k][j]`，沿 `k` 变化 → **跨行** | 差（B 按列访问）                            |
| `i-k-j` | `B[k][j]`，沿 `j` 变化 → **连续** | **好**（A\[i\]\[k\] 在内层不变，B 与 C 都连续访问） |
| `j-k-i` | `A[i][k]` 沿 `i` 变化 → 跨行     | 最差                                   |

表中三列：「循环顺序」，内层对 `B` 的访问方式，「性能」。`i-k-j` 顺序的代码：

``` cpp
for (int i = 0; i < N; ++i)
  for (int k = 0; k < N; ++k) {
    float aik = A[i][k];
    for (int j = 0; j < N; ++j) C[i][j] += aik * B[k][j];   // 内层对 B、C 连续，可向量化
  }
```

进一步优化要配合**分块**，见《[Loop Tiling](/0125_Loop_Tiling)》和硬件系列《[GEMM
优化演进](https://junxnone.github.io/xwiki/#/0412_Hardware_Practice_GEMM)》。

## 其他方向：改数据布局而不是循环

有时循环顺序无法改变（算法决定的依赖），可以**改变数据布局**（转置数组、改用 SoA）使访问变连续，见《[AoS 与
SoA](/0111_Mem_Layout_AoSSoA)》。对于**必须按列访问**的场景（如矩阵转置），要用**分块**避免抖动。

## 如何确认效果

1.  `perf stat -e L1-dcache-load-misses,LLC-load-misses`：交换后缺失应大幅下降；
2.  VTune Memory Access 看 L1/L2 Bound，见《[Vtune Memory
    Access](/0059_Tools_Vtune_AT_MA)》；
3.  看编译器报告是否做了交换：GCC `-fopt-info-loop`，`-floop-interchange`（GCC 默认在
    `-O3` 的 graphite 外，Clang 有 `-mllvm -enable-loopinterchange`）；ICX 的
    `-qopt-report`；
4.  对比前后耗时，见《[基线](/0084_OPT_Method_Baseline)》。

## 小结

  - 循环交换让**内层循环沿连续内存方向**访问，提高**空间局部性**与**向量化机会**；
  - 行主序语言里应让**最右边的下标**在最内层变化；
  - 交换要满足**依赖合法性**；
  - 矩阵乘的 **i-k-j** 顺序是经典例子，进一步配合**分块**。

## Reference

  - [Wikipedia: Loop
    interchange](https://en.wikipedia.org/wiki/Loop_interchange)
  - Ulrich Drepper, [What Every Programmer Should Know About
    Memory](https://www.akkadia.org/drepper/cpumemory.pdf) §6.2
