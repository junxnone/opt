-----

| Title     | LIB xsimd                                          |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:43:57Z`                             |
| Updated @ | `2026-11-30T10:43:57Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/169) |

-----

# xsimd

**xsimd** 是 C++ 的**可移植 SIMD 封装库**（xtensor 项目的一部分，header-only）：提供
`xsimd::batch<T, Arch>` 类型与逐元素运算，**把平台相关的 intrinsics 包装成统一接口**，支持
x86（SSE2…AVX-512）、ARM（NEON/SVE）、WASM、RISC-V，并提供**运行时 CPU
派发**。用它可以用一份代码获得跨平台的向量化，而不必直接写
`_mm256_*`。相关方案见《[std::simd](/0168_LIB_stdsimd)》《[Highway](/0045_LIB_Highway)》，SIMD
基础见《[SIMD](/0013_PARA_SIMD)》。

## 基本使用

``` cpp
#include <xsimd/xsimd.hpp>
#include <vector>

void saxpy(float a, const float* x, float* y, std::size_t n) {
    using batch = xsimd::batch<float>;               // 默认使用编译目标的最佳架构（如 AVX2：8 个 float）
    constexpr std::size_t W = batch::size;
    batch va(a);                                      // 广播
    std::size_t i = 0;
    for (; i + W <= n; i += W) {
        batch vx = batch::load_unaligned(x + i);      // 加载
        batch vy = batch::load_unaligned(y + i);
        xsimd::fma(va, vx, vy).store_unaligned(y + i);   // 融合乘加并存储
    }
    for (; i < n; ++i) y[i] += a * x[i];              // 标量尾部（或使用掩码/ xsimd::transform 辅助）
}
```

编译：`g++ -O3 -march=native -std=c++14 main.cpp -I
/path/to/xsimd/include`（xsimd 需要 C++14）。

## 核心概念

| 概念                        | 说明                                                                                             |
| ------------------------- | ---------------------------------------------------------------------------------------------- |
| **`batch<T, Arch>`**      | 一组 T 的向量，大小 `batch<T>::size`；运算符重载 \`+ - \* / &                                                |
| **`batch_bool<T, Arch>`** | 比较结果掩码；`xsimd::select(mask, a, b)` 逐通道选择；`xsimd::any/all/none`                                 |
| **架构标签 Arch**             | `xsimd::sse2`、`avx2`、`avx512f`、`neon64`、`sve`…；`xsimd::default_arch` 是编译期目标的最佳架构               |
| **加载/存储**                 | `load_aligned/unaligned`、`store_aligned/unaligned`、`gather/scatter`、`xsimd::aligned_allocator` |
| **数学函数**                  | `xsimd::sin/cos/exp/log/pow/sqrt/tanh/erf…`，**向量化的超越函数**（有快速实现）                                |
| **规约**                    | `xsimd::reduce_add/reduce_max/…`、`hadd`                                                        |
| **转换/重解释**                | `batch_cast`、`bitwise_cast`、`xsimd::to_int`                                                    |
| **算法辅助**                  | `xsimd::transform`、`xsimd::transform_reduce` 处理整段数据，自动处理尾部                                     |

表中两列：「概念」，「说明」。

## 运行时派发

`batch<float>`（默认架构）是**编译期固定**的——二进制中只含一个指令集版本。想让**同一二进制在不同 CPU 上选最优**，用
**`xsimd::dispatch`**：

``` cpp
struct saxpy_kernel {
    template <class Arch>
    void operator()(Arch, float a, const float* x, float* y, std::size_t n) const {
        using batch = xsimd::batch<float, Arch>;
        // 同样的代码，针对 Arch 实例化
        ...
    }
};
// 为 AVX512/AVX2/SSE4.2 各生成一个版本，运行时检测 CPU 并选择
auto f = xsimd::dispatch<xsimd::arch_list<xsimd::avx512f, xsimd::avx2, xsimd::sse4_2>>(saxpy_kernel{});
f(a, x, y, n);
```

注意：不同架构的实例化放在**用对应 `-m` 选项编译的翻译单元**里（或用
`__attribute__((target))`），否则编译器不会生成对应指令。编译选项见《[编译优化选项](/0080_OPT_Compiler_Flags)》，CPU
检测见硬件系列《[CPU
特性检测](https://junxnone.github.io/xwiki/#/0388_Hardware_SIMD_CPUID)》。

## 与 Highway、std::simd 的对比

| 对比             | xsimd                         | Highway                              | std::simd |
| -------------- | ----------------------------- | ------------------------------------ | --------- |
| 风格             | **面向对象 C++**（类 + 运算符重载，像标量写法） | **函数式**（`hn::Add(d, a, b)`，显式传入 tag） | 标准 C++ 类型 |
| 运行时派发          | `xsimd::dispatch`             | **一等支持**（`HWY_DYNAMIC_DISPATCH`）     | 无         |
| 数学函数           | **有**丰富的向量化超越函数               | 有（`contrib/math`）                    | 依赖实现      |
| 生态             | xtensor / 数据科学                | Chromium、JPEG XL、gemma.cpp 等         | 标准库       |
| 可变长向量（SVE/RVV） | 支持有限                          | **较好支持**                             | 取决于实现     |
| 依赖             | header-only                   | 编译库                                  | 标准库       |

表中四列：「对比」，三个库的特点。

## 使用建议

1.  **选择合适的对齐加载**：对齐数据用 `load_aligned`（需
    `xsimd::aligned_allocator`），任意数据用 `load_unaligned`，现代
    CPU 上差异小；
2.  **尾部处理**：用 `xsimd::transform`/`transform_reduce` 或掩码加载
    `load_masked`（较新版本）处理，见《[掩码与尾部处理](/0135_PARA_SIMD_Mask)》；
3.  **数据布局**：xsimd 只解决"怎么写向量代码"，**连续访问、SoA** 才是性能关键，见《[AoS 与
    SoA](/0111_Mem_Layout_AoSSoA)》；
4.  **数学函数精度**：向量化 `exp/log`
    等有精度档位，对精度敏感的场景需验证，见《[减少除法与超越函数](/0137_OPT_Math_DivisionTranscendental)》；
5.  **验证**：看汇编确认向量指令生效，对比标量与 `omp
    simd`，见《[向量化报告](/0131_Loop_Vectorization_Report)》；
6.  **编译时间**：模板较重，大量实例化会增加编译时间。

## 小结

  - xsimd = **header-only 的可移植 C++ SIMD 封装**：`batch`
    类型、运算符、**向量化数学函数**、**运行时派发**；
  - 写法接近标量代码，支持 x86/ARM/WASM/RISC-V；
  - 对比 Highway（函数式、派发更强）、`std::simd`（标准、功能较少）；
  - 性能仍取决于**数据布局与对齐**，需看汇编与实测。

## Reference

  - [xsimd GitHub](https://github.com/xtensor-stack/xsimd)
  - [xsimd 文档](https://xsimd.readthedocs.io/)
