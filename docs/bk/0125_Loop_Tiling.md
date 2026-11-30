-----

| Title     | Loop Tiling                                        |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:24:03Z`                             |
| Updated @ | `2026-11-30T10:24:03Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/125) |

-----

# Loop Tiling

**循环分块（Loop Tiling，也叫 Loop Blocking）**
把一个大的循环空间**切成一个个能放进缓存的小块（tile）**，在每个小块内把工作做完再换下一块。目的是**提高数据复用**：让同一份数据在被换出缓存之前被**多次使用**，把
**DRAM 访问**变成**缓存命中**。它是矩阵乘、卷积、Stencil 等**数据可复用**的计算的核心优化。原则见《[Mem
Locality](/0110_Mem_Locality)》（工作集与缓存容量）。

## 为什么需要

以矩阵转置/矩阵乘为例，若整行或整列数据**超过缓存容量**，每次循环迭代遍历完一整行/列时，最早加载的数据已经被驱逐，下一轮要重新从内存读取，**数据无法复用**。

``` mermaid
flowchart LR
    A["未分块：沿 j 遍历整行，<br/>回到下一个 i 时，缓存里早已没有 B 的前面部分"] --> B["每次都从 DRAM 重新读取 → 带宽受限"]
    C["分块：每次只处理 T×T 的小块，<br/>小块放进 L1/L2，块内多次复用"] --> D["命中缓存 → 接近计算受限"]
```

图中：

  - 未分块时，**工作集 \> 缓存**，复用距离太长；
  - 分块后，**工作集 ≈ 块大小**，适配缓存，块内数据被反复使用多次再丢弃。

## 以矩阵乘为例

$C = A B$（$N\\times N$）。朴素的三重循环，对 $B$ 的访问在每个 $i$ 都要遍历整个矩阵 $B$。分块后：

``` cpp
const int T = 64;                                     // 块大小（按缓存容量选择）
for (int ii = 0; ii < N; ii += T)
  for (int kk = 0; kk < N; kk += T)
    for (int jj = 0; jj < N; jj += T)
      // 在 T×T 小块内完成这一部分乘加
      for (int i = ii; i < std::min(ii+T, N); ++i)
        for (int k = kk; k < std::min(kk+T, N); ++k) {
          float aik = A[i][k];
          for (int j = jj; j < std::min(jj+T, N); ++j)
            C[i][j] += aik * B[k][j];
        }
```

外面三层 `ii/kk/jj` 遍历块，里面三层在块内计算。每个块用到的数据是 $A$、$B$、$C$ 各一个 $T\\times T$
子矩阵。

### 块大小怎么选

要让一个块的工作集放进目标缓存层级：

$$ 3,T^2, s ;\\le; \\alpha, C\_{\\text{cache}} $$

其中：

  - $T$：块边长；
  - $s$：元素字节数（FP32 为 4）；
  - $3T^2 s$：矩阵乘一个块需要同时驻留的 $A$、$B$、$C$ 三个子块总字节数；
  - $C\_{\\text{cache}}$：目标缓存容量（L1 约 32–48 KB，L2 约 1–2 MB）；
  - $\\alpha$：安全系数，取 0.5–0.8，给其他数据和组相联冲突留余量。

例：对 L1 为 32 KB、FP32：$3\\times T^2\\times 4\\le 0.6\\times 32768
\\Rightarrow T\\le 40$ 左右，常取 32 或 48 等对齐于向量宽度的值。实际高性能 GEMM
使用**多级分块**（寄存器块、L1 块、L2 块、L3 块），详见硬件系列《[GEMM
优化演进](https://junxnone.github.io/xwiki/#/0412_Hardware_Practice_GEMM)》。

## 数据复用与算术强度

分块把数据复用次数提高到块边长量级：

| 项           | 未分块      | 分块（块大小 $T$） |
| ----------- | -------- | ----------- |
| 访存量（DRAM）量级 | $O(N^3)$ | $O(N^3/T)$  |
| 算术强度        | $O(1)$   | $O(T)$      |

表中三列：「项」，「未分块」，「分块」。算术强度提高后，程序从**带宽受限**移向**算力受限**，在 Roofline
图上点向右移，见《[Roofline 分析](/0107_Tools_Advisor_Roofline)》。

## 其他典型应用

| 场景             | 说明                                                                                               |
| -------------- | ------------------------------------------------------------------------------------------------ |
| **矩阵转置**       | `A[i][j] → B[j][i]` 必有一个数组是列访问；分块后在小块内转置，两边都落在缓存里                                                |
| **卷积/Stencil** | 每个输出依赖相邻输入，分块让相邻输入复用，见《[卷积优化](/0138_OPT_Case_Convolution)》《[Stencil 优化](/0139_OPT_Case_Stencil)》 |
| **大数组多次遍历**    | 多次扫描同一大数组，改成"分块后每块做完所有遍历"，与《[循环合并](/0063_Loop_Fusion)》相关                                         |
| **图像处理**       | 按 tile 处理，保证图块驻留缓存                                                                               |
| **多线程**        | 每个线程负责若干块，减少共享，有利于负载均衡                                                                           |

表中两列：「场景」，「说明」。

## 实施要点

1.  **与循环交换配合**：先通过《[Loop
    Interchange](/0124_Loop_Interchange)》让内层访问连续，再分块；
2.  **对齐与边界**：块大小取向量宽度/Cache Line 的倍数；边界块用 `min` 处理，或用《[Loop
    Peeling](/0128_Loop_Peeling)》单独处理；
3.  **多级缓存**：不同层级用不同块大小（嵌套分块），或者采用\*\*缓存无关（cache-oblivious）\*\*的递归分块；
4.  **自动调优**：块大小因机器而异，可以用 ATLAS/autotuning 或扫描实测；
5.  **TLB**：块太大或跨度太大可能引起 TLB
    缺失，配合大页，见硬件系列《[大页](https://junxnone.github.io/xwiki/#/0375_Hardware_Memory_HugePage)》；
6.  **多线程共享缓存**：L3 共享时每线程可用份额较小，块要相应减小；
7.  **编译器支持**：编译器可以自动分块（Intel `-qopt-matmul`、`#pragma block_loop`，GCC 的
    `-floop-block`/Graphite、LLVM Polly），但复杂情况仍需手写；
8.  使用成熟库（oneMKL、OpenBLAS）通常比手写更好，见《[OpenBLAS](/0163_LIB_OpenBLAS)》。

## 小结

  - 分块把循环空间切成**能放进缓存的小块**，提高**数据复用**，把带宽受限变为算力受限；
  - 块大小由 $3T^2 s\\le \\alpha C\_{\\text{cache}}$ 估计，再实测微调；
  - 常与**循环交换、展开、向量化**组合，高性能 GEMM 使用多级分块；
  - 注意**边界处理、TLB、共享缓存**。

## Reference

  - Lam, Rothberg, Wolf, *The Cache Performance and Optimizations of
    Blocked Algorithms*, ASPLOS 1991
  - [Wikipedia: Loop nest
    optimization](https://en.wikipedia.org/wiki/Loop_nest_optimization)
