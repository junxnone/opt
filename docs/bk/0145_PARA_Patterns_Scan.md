-----

| Title     | PARA Patterns Scan                                 |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:34:15Z`                             |
| Updated @ | `2026-11-30T10:34:15Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/145) |

-----

# Scan

**Scan（扫描，也称 Prefix Sum 前缀和）**
对一个序列，计算**每个位置之前（含自己）所有元素的累计结果**。它和《[Reduction](/0144_PARA_Patterns_Reduction)》类似，但**保留所有中间结果**，而不仅是最终值。看起来每个输出依赖前一个输出（天然串行），但**利用结合律可以并行**，是许多并行算法的基础构件：排序（基数排序）、流压缩、稀疏矩阵、直方图、任务分配等。总览见《[Parallel
Patterns](/0014_PARA_Patterns)》。

## 定义

给定输入 $x\_0,\\dots,x\_{n-1}$ 与结合运算 $\\oplus$（单位元 $e$）：

  - **包含扫描（inclusive scan）**：$y\_i = x\_0 \\oplus x\_1 \\oplus \\cdots
    \\oplus x\_i$
  - **排除扫描（exclusive scan）**：$y\_i = x\_0 \\oplus \\cdots \\oplus
    x\_{i-1}$，且 $y\_0 = e$

例（$\\oplus$ 为加法）：

| 输入 $x$ | 3 | 1 | 7  | 0  | 4  | 1  | 6  | 3  |
| ------ | - | - | -- | -- | -- | -- | -- | -- |
| 包含扫描   | 3 | 4 | 11 | 11 | 15 | 16 | 22 | 25 |
| 排除扫描   | 0 | 3 | 4  | 11 | 11 | 15 | 16 | 22 |

表中三行：输入与两种扫描的结果。**排除扫描**在需要"每个元素的起始位置/偏移"时更常用（如压缩输出的写入位置）。

串行实现是简单的依赖链：`y[i] = y[i-1] + x[i]`，$T\_\\infty = O(n)$。

## 并行算法

### 1\. Hillis-Steele（简单，Work 较多）

``` mermaid
flowchart TB
    A["第 0 轮：x"] --> B["第 1 轮：每个元素加上距离 1 的左邻居"]
    B --> C["第 2 轮：加上距离 2 的元素"]
    C --> D["第 3 轮：加上距离 4 的元素 → 完成（8 个元素需 log2(8)=3 轮）"]
```

图中：第 $k$ 轮每个元素加上它**左边距离 $2^{k}$ 处**的值（越界则不加），$\\log\_2 n$ 轮后得到包含扫描。

$$ \\text{Span: } O(\\log n),\\qquad \\text{Work: } O(n\\log n) $$

其中 Work 为每轮 $n$ 次加法、共 $\\log n$ 轮。**Span 低但 Work 比串行多 $\\log n$
倍**，适合处理器数很多（如 GPU 的一个 warp/block 内）的场景。

### 2\. Blelloch（Work 高效）

分**上扫（up-sweep/reduce）** 与**下扫（down-sweep）** 两个阶段，用平衡二叉树：

1.  **上扫**：像归约一样自底向上求各节点的和，$\\log n$ 层；
2.  **清零根节点**（排除扫描），**下扫**：自顶向下，每个节点把"左边所有数的和"传给子节点。

$$ \\text{Work: } O(n),\\qquad \\text{Span: } O(\\log n) $$

Work 与串行同阶（约 $2n$ 次运算），**Work 高效**，是实际多核/GPU 实现的基础。

### 3\. 分块扫描（实际多核做法）

对 $p\\ll n$（核数远小于元素数），常用三步：

``` mermaid
flowchart LR
    A["1 每个线程对自己的块做局部扫描<br/>并记录块总和"] --> B["2 对 p 个块总和做一次小规模扫描<br/>(得到每块的起始偏移)"] --> C["3 每个线程把自己块的偏移加到块内所有元素"]
```

图中：

  - 第一步：块内并行局部扫描，并保留**每块的总和**；
  - 第二步：对仅 $p$ 个块总和做扫描（串行即可，规模很小）；
  - 第三步：把前面所有块的总和加到本块每个元素。

整体读写数据约 **2–3 遍**，是**带宽受限**的；Work $\\approx 2n$。

## 典型应用

| 应用                            | 如何使用 Scan                                                 |
| ----------------------------- | --------------------------------------------------------- |
| **流压缩/过滤（Stream Compaction）** | 对"满足条件"的 0/1 标记做**排除扫描**，得到每个满足条件元素在输出数组中的**写入位置**，然后并行写出 |
| **基数排序**                      | 每一位用扫描计算元素新位置（计数排序的并行版本）                                  |
| **并行分配与切分**                   | 每个元素要产生不同数量的输出（变长输出），用扫描算出各自的起始偏移                         |
| **稀疏矩阵（CSR）**                 | 行指针数组就是每行非零个数的排除扫描                                        |
| **直方图/计数排序**                  | 对计数数组做扫描得到累积分布                                            |
| **并行解线性递推**                   | 一阶线性递推可表示成矩阵乘的扫描                                          |
| **字符串处理**                     | 解析括号嵌套深度、行起始位置                                            |
| **图像积分图（Summed-Area Table）**  | 先对行、再对列做扫描                                                |
| **GPU 算法**                    | 许多 GPU 库原语（Thrust/CUB 的 `inclusive_scan`）                 |

表中两列：「应用」，「如何使用 Scan」。

### 示例：流压缩

``` text
输入:   [5, 0, 8, 0, 3, 7]    条件：非零
标记:   [1, 0, 1, 0, 1, 1]
排除扫描: [0, 1, 1, 2, 2, 3]    ← 每个保留元素在输出中的位置
输出:   [5, 8, 3, 7]
```

每个满足条件的元素直接写到 `out[scan[i]]`，**完全并行、无竞争**。

## 工具与库

``` cpp
// C++17
std::inclusive_scan(std::execution::par, a.begin(), a.end(), out.begin());
std::exclusive_scan(std::execution::par, a.begin(), a.end(), out.begin(), 0);
// TBB
tbb::parallel_scan(range, identity, scan_body, combine);
// OpenMP 5.0
#pragma omp parallel for simd reduction(inscan, +:sum)
for (int i = 0; i < n; ++i) { sum += a[i];
  #pragma omp scan inclusive(sum)
  out[i] = sum; }
// GPU: Thrust/CUB、oneDPL
```

见《[C++17 并行 STL](/0167_LIB_ParallelSTL)》《[parallel\_for 与
parallel\_reduce](/0154_PARA_TBB_ParallelFor)》。

## 注意事项

1.  **浮点扫描不可复现**：与归约相同，顺序改变会改变结果，见《[Reduction](/0144_PARA_Patterns_Reduction)》；
2.  **非结合运算不能并行扫描**（需要先改写成结合形式）；
3.  **带宽受限**：并行扫描至少读+写数据 2–3 次，对小数据并行开销可能超过串行；
4.  **SIMD 内扫描**：向量内部用 shuffle 做 log 步骤的块内扫描，再加上跨向量携带值；
5.  **选择算法**：核数少用**分块扫描**；GPU warp 内用 **Hillis-Steele/shuffle**，块间用
    **decoupled look-back**（如 CUB 的单遍扫描）。

## 小结

  - **Scan = 保留所有前缀结果的归约**，包含/排除两种；
  - 并行算法：**Hillis-Steele（Span 小、Work 大）**、**Blelloch（Work
    高效）**、**分块三步法（多核实用）**；
  - 是**流压缩、基数排序、偏移计算**等的基础；
  - 注意**浮点可复现性与带宽**。

## Reference

  - Blelloch, *Prefix Sums and Their Applications*, 1990
  - Hillis & Steele, *Data Parallel Algorithms*, CACM 1986
