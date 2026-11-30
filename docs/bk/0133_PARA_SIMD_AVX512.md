-----

| Title     | PARA SIMD AVX512                                   |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:28:41Z`                             |
| Updated @ | `2026-11-30T10:28:41Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/133) |

-----

# AVX-512 实战

**AVX-512** 把向量宽度提升到 **512 位**（FP32 一次 16
个元素），并引入**掩码寄存器**、更丰富的指令（`vpternlog`、压缩/扩展、冲突检测、`VNNI`、`BF16`
等）与 32 个向量寄存器。理论上算力翻倍于
AVX2，但**实战中要处理好降频、带宽、掩码、对齐与兼容**，收益才能兑现。硬件概述见硬件系列《[AVX-512](https://junxnone.github.io/xwiki/#/0382_Hardware_SIMD_AVX_AVX512)》，指令集全景见《[SIMD](/0013_PARA_SIMD)》。

## 何时值得使用

| 适合                                     | 不太适合                                                                    |
| -------------------------------------- | ----------------------------------------------------------------------- |
| **算力受限**的密集计算（GEMM、卷积、FFT）、**数据已在缓存中** | **带宽受限**（数据流式读写，宽向量也喂不饱），见《[Roofline 分析](/0107_Tools_Advisor_Roofline)》 |
| 需要**掩码、压缩、gather/scatter、冲突检测**等新功能的算法 | 向量化占比很小、频繁在标量与向量之间切换                                                    |
| 整数/低精度的**VNNI、BF16**推理                 | 很多目标机器没有 AVX-512（桌面 CPU 有一段时期移除过，需检测）                                   |
| 长循环、稳定负载                               | 极短的函数/短循环（启动、频率切换代价摊不开）                                                 |

表中两列：「适合」，「不太适合」。

## 编译与检测

``` bash
g++ -O3 -mavx512f -mavx512vl -mavx512bw -mavx512dq main.cpp   # 指定子集
g++ -O3 -march=skylake-avx512 main.cpp                         # 按微架构名
g++ -O3 -march=native -mprefer-vector-width=512 main.cpp       # GCC 默认可能偏好 256 位，需要显式 512
# GCC/Clang 默认在较多 Intel 平台上偏向 256 位向量（降低降频风险），想用 512 需要 -mprefer-vector-width=512
```

``` cpp
#include <immintrin.h>
// 运行时检测（GCC/Clang）
if (__builtin_cpu_supports("avx512f") && __builtin_cpu_supports("avx512bw")) { /* 走 AVX-512 路径 */ }
```

AVX-512
不是一个整体，而是**多个子集**（F、VL、BW、DQ、CD、VNNI、BF16、FP16、VBMI…），按需检测，见硬件系列《[CPU
特性检测](https://junxnone.github.io/xwiki/#/0388_Hardware_SIMD_CPUID)》。

## 示例：向量加法与归约

``` cpp
#include <immintrin.h>

float sum512(const float* a, size_t n) {
    __m512 acc0 = _mm512_setzero_ps(), acc1 = _mm512_setzero_ps();   // 两个累加器隐藏 FMA 延迟
    size_t i = 0;
    for (; i + 32 <= n; i += 32) {
        acc0 = _mm512_add_ps(acc0, _mm512_loadu_ps(a + i));
        acc1 = _mm512_add_ps(acc1, _mm512_loadu_ps(a + i + 16));
    }
    float s = _mm512_reduce_add_ps(_mm512_add_ps(acc0, acc1));         // 水平归约
    for (; i < n; ++i) s += a[i];                                       // 标量尾部
    return s;
}

void saxpy(float* y, const float* x, float a, size_t n) {
    __m512 va = _mm512_set1_ps(a);
    size_t i = 0;
    for (; i + 16 <= n; i += 16)
        _mm512_storeu_ps(y + i, _mm512_fmadd_ps(va, _mm512_loadu_ps(x + i), _mm512_loadu_ps(y + i)));
    if (i < n) {   // 尾部用掩码一次处理，无需标量循环
        __mmask16 m = (1u << (n - i)) - 1;
        __m512 vx = _mm512_maskz_loadu_ps(m, x + i), vy = _mm512_maskz_loadu_ps(m, y + i);
        _mm512_mask_storeu_ps(y + i, m, _mm512_fmadd_ps(va, vx, vy));
    }
}
```

要点：

  - **多累加器**打破依赖链，见《[Loop Unrolling](/0123_Loop_Unrolling)》；
  - **掩码尾部处理**避免标量尾部，见《[掩码与尾部处理](/0135_PARA_SIMD_Mask)》；
  - **水平归约**（`_mm512_reduce_add_ps`）较慢，放在循环外一次。

## 实战要点

### 1\. 频率与功耗

在部分 Intel 微架构（Skylake-SP、Cascade Lake 等）上，**重度使用 512 位指令会触发降频（AVX-512
license）**，影响同核/同插槽的其他代码；**较新架构（如 Ice Lake-SP、Sapphire Rapids
及以后）降频已大幅减轻**。因此：

  - 在目标机器上**实测**，对比 AVX2 与 AVX-512
    的**总体耗时与频率**（`turbostat`，见硬件系列《[turbostat](https://junxnone.github.io/xwiki/#/0399_Hardware_PMUs_Turbostat)》）；
  - **计算占比小**的程序，为少量 512 位指令付出降频代价**得不偿失**；
  - 想要新指令功能但不想降频：用 **AVX-512VL** 的 128/256 位形式（保留掩码、`vpternlog` 等功能但宽度
    256 位）。

### 2\. 内存对齐与带宽

  - 512 位向量 = **一整条 Cache Line**；对齐加载（64 字节对齐）能避免跨行，见《[Memory
    Cacheline](/0036_Mem_CacheLine)》；
  - 未对齐的 512 位访问会**跨越两条 Cache Line**，吞吐减半；用 `aligned_alloc(64, ...)`；
  - 数据流式处理常**受内存带宽限制**，宽向量收益被带宽吃掉，需要提高算术强度（分块），见《[Loop
    Tiling](/0125_Loop_Tiling)》。

### 3\. 掩码与条件

AVX-512 的**掩码寄存器（k0–k7）** 让条件操作变得自然：

``` cpp
__mmask16 m = _mm512_cmp_ps_mask(v, thr, _CMP_GT_OQ);          // v > thr 产生掩码
__m512 r   = _mm512_mask_blend_ps(m, v_false, v_true);          // 按掩码选择
__m512 z   = _mm512_maskz_add_ps(m, a, b);                      // 掩码为 0 的通道清零
_mm512_mask_compressstoreu_ps(out, m, v);                       // 压缩存储：只存掩码为 1 的元素（过滤）
```

**压缩/扩展（compress/expand）** 是做流过滤、稀疏处理的利器。

### 4\. 数据重排较慢（跨通道）

`vpermps`、`vpermt2ps`、跨 128 位 lane 的 shuffle 延迟较高（3
周期）。尽量让数据布局适应向量宽度（SoA，见《[AoS 与
SoA](/0111_Mem_Layout_AoSSoA)》），减少重排。

### 5\. 避免 SSE/AVX 混用的转换惩罚

使用 AVX 后，若遗留的**非 VEX 编码 SSE 指令**与 AVX 混用，可能触发状态切换惩罚；使用
`vzeroupper`（编译器通常自动插入）。编译器选项 `-mavx512f` 后统一使用 VEX/EVEX
编码即可。

### 6\. 低精度与 VNNI/BF16

  - **AVX512-VNNI**：INT8 点积累加 `vpdpbusd`，一条指令 4 对 INT8
    乘加，用于量化推理，见硬件系列《[VNNI](https://junxnone.github.io/xwiki/#/0385_Hardware_SIMD_VNNI)》；
  - **AVX512-BF16**：BF16 转换与点积（`vdpbf16ps`），见硬件系列《[FP16 与
    BF16](https://junxnone.github.io/xwiki/#/0351_Hardware_Precision_FP16BF16)》。
  - 更进一步的矩阵级加速见
    AMX，见硬件系列《[AMX](https://junxnone.github.io/xwiki/#/0384_Hardware_SIMD_AMX)》。

## 兼容性与发布

  - 用**运行时派发**：编译 AVX2 和 AVX-512
    两份，启动时检测选择，见《[编译优化选项](/0080_OPT_Compiler_Flags)》的函数多版本；
  - 库（oneMKL、oneDNN、Highway）内部已自动派发，见《[Highway](/0045_LIB_Highway)》；
  - 虚拟机/云实例可能**屏蔽** AVX-512，务必运行时检测。

## 小结

  - AVX-512 = **512 位向量 + 掩码 + 丰富新指令**，对**算力受限、数据在缓存**的计算收益最大；
  - 实战要点：**频率实测、对齐、多累加器、掩码尾部、压缩/扩展、VNNI/BF16**；
  - 带宽受限时收益有限，需要提高算术强度；
  - 用**运行时检测**保证兼容，并以**实测**为准。

## Reference

  - [Intel Intrinsics
    Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
  - [Intel 64 and IA-32 Architectures Optimization Reference
    Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
