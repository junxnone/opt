-----

| Title     | LIB stdsimd                                        |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:43:54Z`                             |
| Updated @ | `2026-11-30T10:43:54Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/168) |

-----

# std::simd

**`std::simd`**（Parallelism TS v2 中的 `std::experimental::simd`，并在
**C++26** 进入标准 `std::simd`）是 C++ 标准库的**可移植 SIMD 抽象**：用一个**类型 `simd<T>`**
表示一组并行元素，运算符（`+ - * /`、比较、数学函数）逐元素作用，**编译器映射到平台 SIMD
指令**（SSE/AVX/AVX-512/NEON/SVE）。目标是**不写 intrinsics
也能显式向量化**，同时跨平台。已有实现：GCC 11+ 的
`<experimental/simd>`、Intel/Clang 的实现、Vc 库（原型）。SIMD
基础见《[SIMD](/0013_PARA_SIMD)》，其他可移植库见《[Highway](/0045_LIB_Highway)》《[xsimd](/0169_LIB_xsimd)》。

## 为什么需要

| 方式                     | 问题                                                                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **自动向量化**              | 依赖编译器，容易因别名、依赖、复杂控制流失败，且无保证，见《[向量化报告](/0131_Loop_Vectorization_Report)》                                                              |
| **Intrinsics**         | 与具体指令集绑定（`_mm256_*` 只能 x86 AVX2），**不可移植**、代码冗长，见硬件系列《[Intrinsics](https://junxnone.github.io/xwiki/#/0386_Hardware_SIMD_Intrinsics)》 |
| **`#pragma omp simd`** | 声明式，仍由编译器决定，不够"显式"                                                                                                                   |
| **`std::simd`**        | **显式**表达向量，**可移植**，类型安全，代码接近标量写法                                                                                                     |

表中两列：「方式」，「问题」。

## 核心概念

``` cpp
#include <experimental/simd>
namespace stdx = std::experimental;

stdx::native_simd<float> x(1.0f);              // native_simd：目标平台的最优宽度（AVX2 下 8 个 float）
constexpr size_t W = stdx::native_simd<float>::size();   // 每个向量的元素数
```

| 概念                         | 说明                                                                                                      |
| -------------------------- | ------------------------------------------------------------------------------------------------------- |
| **`simd<T, Abi>`**         | 一个包含 `size()` 个 `T` 元素的向量；`Abi` 决定宽度/实现（`simd_abi::native<T>`、`fixed_size<N>`、`scalar`、`compatible<T>`） |
| **`native_simd<T>`**       | 用目标指令集的**原生宽度**，最常用                                                                                     |
| **`fixed_size_simd<T,N>`** | 固定 N 个元素（可能映射成多个寄存器，可移植 ）                                                                               |
| **`simd_mask<T, Abi>`**    | 与 simd 对应的**掩码**（逐元素的布尔）                                                                                |
| **`where(mask, v)`**       | **条件赋值**：`where(m, x) = y;` 只在掩码为真的通道赋值，见《[掩码与尾部处理](/0135_PARA_SIMD_Mask)》                              |
| **加载/存储**                  | `copy_from(ptr, flags)`、`copy_to`；`element_aligned`（任意对齐）、`vector_aligned`（对齐到向量）、`overaligned<N>`      |
| **归约**                     | `reduce(v, op)`、`hmin/hmax` 等水平运算                                                                       |
| **转换/类型提升**                | 隐式只允许"安全"转换（不丢信息），其余用 `static_simd_cast`                                                                |

表中两列：「概念」，「说明」。

## 示例

### 向量化的 SAXPY（含尾部）

``` cpp
#include <experimental/simd>
namespace stdx = std::experimental;
using V = stdx::native_simd<float>;

void saxpy(float a, const float* x, float* y, size_t n) {
    constexpr size_t W = V::size();
    size_t i = 0;
    for (; i + W <= n; i += W) {
        V vx(x + i, stdx::element_aligned);     // 加载
        V vy(y + i, stdx::element_aligned);
        vy = a * vx + vy;                       // 逐元素运算（编译为 FMA）
        vy.copy_to(y + i, stdx::element_aligned);
    }
    for (; i < n; ++i) y[i] += a * x[i];        // 标量尾部
}
```

### 条件与掩码

``` cpp
V v(data + i, stdx::element_aligned);
auto m = v > 0.0f;                               // simd_mask
where(!m, v) = 0.0f;                             // 把负数置零（ReLU）
float s = stdx::reduce(v);                       // 水平求和
```

### 与标量类型互相操作

``` cpp
stdx::simd<int, stdx::simd_abi::fixed_size<4>> idx([](int k){ return k; });   // 生成器构造 {0,1,2,3}
```

## 与其他方案的对比

| 对比         | `std::simd`                       | Highway                       | xsimd          | 原生 intrinsics |
| ---------- | --------------------------------- | ----------------------------- | -------------- | ------------- |
| 标准化        | **ISO C++（C++26）**                | 否（Google 开源库）                 | 否（开源库）         | 平台特定          |
| 可移植        | 是                                 | **是（运行时派发多目标）**               | 是              | 否             |
| 运行时 CPU 派发 | 无内建（编译期选择）                        | **有（`HWY_DYNAMIC_DISPATCH`）** | 有限（dispatcher） | 需自行实现         |
| 表达力/指令覆盖   | 通用操作为主，**缺少很多专用指令**（shuffle、特殊规约） | 丰富，持续增长                       | 丰富             | **完整**        |
| 成熟度/生态     | 较新，实现在完善中                         | **成熟，生产使用**                   | 成熟             | 最成熟           |

表中五列：「对比」，四种方案各自特点。选择：希望**标准、无依赖**且操作较通用 → `std::simd`；需要**运行时派发、全面指令**
→ Highway/xsimd；极致优化 → intrinsics。

## 性能与使用注意

1.  **编译选项仍需指定目标指令集**：`-O3 -march=native`（或 `-mavx2`），否则 `native_simd`
    只能用 SSE2；见《[编译优化选项](/0080_OPT_Compiler_Flags)》；
2.  **`native_simd` 宽度编译期固定**：二进制绑定目标指令集；需要运行时适配多个 CPU 要自己做多版本，或使用
    Highway；
3.  **对齐**：`vector_aligned` 要求数据已对齐，不满足会崩；通用情况用 `element_aligned`（现代 CPU
    上无惩罚）；
4.  **类型转换与整数溢出**需显式处理；
5.  **标准版本差异**：`std::experimental::simd`（GCC 11+）与 C++26 `std::simd`
    的接口有**调整**（命名空间、部分 API、`basic_simd`），迁移时要查文档；
6.  **验证向量化生效**：看汇编是否出现 `ymm/zmm`、`vfmadd`，见 [Compiler
    Explorer](https://junxnone.github.io/xwiki/#/0253_Tools_CompilerExplorer)；
7.  与 `std::valarray`、`std::experimental::simd`
    的**数学函数**支持依赖实现（`sin/exp`
    可能回退到标量逐元素调用，向量数学库见《[减少除法与超越函数](/0137_OPT_Math_DivisionTranscendental)》）；
8.  仍要遵循**数据布局**原则：连续、SoA，见《[AoS 与 SoA](/0111_Mem_Layout_AoSSoA)》。

## 小结

  - `std::simd` = **标准化、可移植的显式 SIMD 抽象**：`simd<T>` 类型 + 逐元素运算 + 掩码
    `where`；
  - 优点：**可移植、类型安全、接近标量写法**；
  - 局限：**较新、指令覆盖不如 intrinsics、无运行时派发**；
  - 需要多目标派发或更全功能时用 Highway/xsimd。

## Reference

  - [cppreference:
    std::experimental::simd](https://en.cppreference.com/w/cpp/experimental/simd)
  - [GCC 11 libstdc++
    `<experimental/simd>`](https://gcc.gnu.org/onlinedocs/libstdc++/manual/status.html)
