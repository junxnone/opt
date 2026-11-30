-----

| Title     | PARA SIMD GatherScatter                            |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:28:44Z`                             |
| Updated @ | `2026-11-30T10:28:44Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/134) |

-----

# Gather 与 Scatter

**Gather（收集）** 与 **Scatter（散布）** 是 SIMD 中处理**不连续内存访问**的指令：Gather
按一组**索引**从内存各处读取元素，装入一个向量寄存器；Scatter
把向量寄存器的各元素按索引写回内存各处。它们让**间接寻址、查表、稀疏数据**也能被向量化，但**性能远低于连续加载/存储**，用不好反而更慢。背景见《[SIMD](/0013_PARA_SIMD)》。

## 操作含义

``` mermaid
flowchart LR
    subgraph G["Gather"]
        i1["索引向量 idx = [7, 2, 9, 4]"] --> m1["内存 base[7], base[2], base[9], base[4]"] --> v1["向量 [b7, b2, b9, b4]"]
    end
    subgraph S["Scatter"]
        v2["向量 [v0, v1, v2, v3]"] --> m2["base[idx0]=v0, base[idx1]=v1, …"]
    end
```

图中：

  - **Gather**：`result[k] = base[idx[k]]`，把分散在内存各处的元素收集进一个向量；
  - **Scatter**：`base[idx[k]] = value[k]`，把向量元素分别写到各自的地址；
  - 对应的标量代码是 `for k: out[k] = a[idx[k]]` 与 `for k: a[idx[k]] = in[k]`。

## 指令与支持

| 平台          | Gather                                | Scatter                                                                                             |
| ----------- | ------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **AVX2**    | `_mm256_i32gather_ps` 等（`vgatherdps`） | **无** Scatter 指令                                                                                    |
| **AVX-512** | `_mm512_i32gather_ps`，支持掩码            | `_mm512_i32scatter_ps`（有 Scatter）                                                                   |
| **ARM SVE** | `LD1` gather 加载                       | `ST1` scatter 存储，见硬件系列《[ARM NEON 与 SVE](https://junxnone.github.io/xwiki/#/0416_Hardware_SIMD_ARM)》 |
| **NEON**    | 无硬件 gather                            | 无                                                                                                   |

表中三列：「平台」，「Gather」，「Scatter」。AVX2 上没有 scatter，常用**提取到标量再写**或**转置**来替代。

``` cpp
#include <immintrin.h>
// AVX2 gather：从 table 中按 idx 取 8 个 float
__m256i idx = _mm256_loadu_si256((const __m256i*)idx_ptr);
__m256  v   = _mm256_i32gather_ps(table, idx, 4);      // 第 3 个参数是比例因子（字节），float 取 4

// AVX-512 带掩码的 gather/scatter
__m512  g = _mm512_mask_i32gather_ps(src, mask, idx512, table, 4);
_mm512_i32scatter_ps(out, idx512, values, 4);
```

## 性能：为什么慢

Gather 虽然是**一条指令**，内部要执行**多次独立的加载**（每个通道一次），受限于加载端口数与缓存：

| 因素                 | 说明                                                                      |
| ------------------ | ----------------------------------------------------------------------- |
| **每个元素一次缓存访问**     | 8 个元素 → 8 次加载（加载端口每周期仅 2–3 次），吞吐低                                       |
| **缓存缺失**           | 元素分散在不同 Cache Line，命中率差，`N` 个元素可能触发 `N` 次缓存缺失                           |
| **依赖**             | 地址依赖索引向量，延迟 20 周期左右                                                     |
| **Scatter 还可能有冲突** | 多个通道写同一地址时，顺序约束                                                         |
| **微码/漏洞缓解**        | 某些微架构（Skylake、Alder Lake 的一些微码更新，如 **Downfall/GDS 缓解**）显著降低了 gather 的性能 |

表中两列：「因素」，「说明」。因此**不要假设"用了 gather 就比标量快"**。一个粗略比较：

$$ \\text{Gather 加速比} \\approx \\frac{t\_{\\text{标量 } W \\text{
次加载}}}{t\_{\\text{gather}}} \\quad\\text{通常仅 1–2 倍，甚至小于 1} $$

其中 $W$ 是向量通道数，$t\_{\\text{gather}}$ 是一条 gather
指令（含索引加载、合并）的耗时；当元素局部性很差、命中率低时，**瓶颈在缓存缺失而不是指令数**，gather
帮不上忙，见《[Mem Locality](/0110_Mem_Locality)》。

## 什么时候用，什么时候避免

| 适合使用                           | 说明                                        |
| ------------------------------ | ----------------------------------------- |
| 数据**局部性较好**的间接寻址（如小表查询：表放在 L1） | 命中 L1 时 gather 有收益                        |
| **小查找表**（如 256 项的色彩映射、量化表）     | 见《[查表替代分支](/0122_OPT_Branch_LookupTable)》 |
| 无法改变数据布局的**既有**稀疏/图数据          | 作为折中                                      |

| 应避免/改用            | 替代做法                                                                                   |
| ----------------- | -------------------------------------------------------------------------------------- |
| 索引**高度随机**、表很大    | 先对索引**排序/分桶**提高局部性；改数据布局                                                               |
| 访问**固定步长**        | 步长访问用 **AoS→SoA** 转换，见《[AoS 与 SoA](/0111_Mem_Layout_AoSSoA)》；或用 shuffle 重排             |
| 重复使用同一批 gather 结果 | 预先把数据**重排成连续**（pack），后续用连续加载                                                           |
| 小表（≤16/32/64 项）   | 用 **`pshufb`/`vpermps` 寄存器内查表**，比 gather 快很多，见《[查表替代分支](/0122_OPT_Branch_LookupTable)》 |
| Scatter 在 AVX2 上  | 提取后标量写，或重排使其连续                                                                         |

表中两列：「适合使用」/「应避免/改用」及说明。

## 示例：稀疏向量点积（CSR 风格）

``` cpp
// y = sum( val[k] * x[col[k]] )
// 标量：x[col[k]] 是间接访问
// 向量化：连续加载 val，gather x（局部性取决于 col 的分布）
__m256 acc = _mm256_setzero_ps();
for (size_t k = 0; k + 8 <= nnz; k += 8) {
    __m256  v = _mm256_loadu_ps(val + k);
    __m256i c = _mm256_loadu_si256((const __m256i*)(col + k));
    __m256  g = _mm256_i32gather_ps(x, c, 4);
    acc = _mm256_fmadd_ps(v, g, acc);
}
```

稀疏矩阵常用的**重排存储格式**（SELL-C-σ、ELL）通过**把相近长度的行打包**，使 gather 更规则。

## 如何评估

1.  **看缺失率**：`perf stat -e L1-dcache-load-misses,LLC-load-misses`；缺失多说明
    gather 的瓶颈在内存；
2.  **对比标量版本**：同样输入下，gather 版本与编译器自动向量化版本/标量版本的耗时；
3.  VTune 微架构分析中的 Memory Bound，见《[Vtune
    Microarchitecture](/0058_Tools_Vtune_AT_Microarchitecture)》；
4.  Advisor 的 **MAP（Memory Access Patterns）** 会指出"gather/scatter
    访问"，见《[Advisor Vectorization
    分析](/0108_Tools_Advisor_Vectorization)》；
5.  向量化报告中常提示"gather/scatter"，见《[向量化报告](/0131_Loop_Vectorization_Report)》。

## 小结

  - **Gather/Scatter**
    让间接寻址可以向量化，但每个元素仍是一次独立内存访问，**性能受缓存与加载端口限制，远低于连续访问**；
  - AVX2 只有 gather，AVX-512 与 SVE 才有 scatter；
  - **优先改数据布局（SoA、重排、排序索引）**，让访问变连续；小表用寄存器内 shuffle；
  - 用**缺失率与实测**判断是否值得。

## Reference

  - [Intel Intrinsics Guide:
    gather](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
  - Agner Fog, *Optimizing subroutines in assembly language*
