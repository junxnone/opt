---
Title | OPT Math DivisionTranscendental
-- | --
Created @ | `2026-11-30T10:28:55Z`
Updated @| `2026-11-30T10:28:55Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/opt/issues/137)

---
# 减少除法与超越函数

在数值代码里，**除法、`sqrt`、以及 `exp`/`log`/`sin`/`cos`/`pow`/`tanh` 等超越函数**比加减乘**慢一到两个数量级**，而且**吞吐低、很难流水线化**。热循环里每次迭代都调用它们，往往成为**主要瓶颈**。本文说明它们的代价、减少调用的算法技巧，以及用**近似与向量数学库**换取速度的方法。运算成本表见《[Strength Reduction](/0130_Loop_StrengthReduction)》。

## 成本量级

| 运算 | 延迟（周期，量级） | 吞吐（每周期，量级） | 备注 |
| -- | -- | -- | -- |
| 浮点加/乘/FMA | 3–5 | 2 | 基准 |
| 浮点除法 `a/b` | 11–15 | 0.25–0.5 | 向量除法吞吐更低（256 位更慢） |
| `sqrt` | 12–20 | 0.25–0.5 | |
| 近似倒数 `rcpps` / 近似 `rsqrtps` | 4–5 | 1–2 | 约 12 位精度，需要牛顿迭代修正 |
| 标准库 `expf/logf/sinf/cosf`（标量） | 约 50–150 | 很低 | 依赖实现与输入范围 |
| `pow(x, y)` | 约 100–300 | 极低 | 内部 = exp(y·log(x)) |
| 整数除法 | 10–40 | <1 | 新微架构更快 |

表中四列：「运算」，「延迟」，「吞吐」，「备注」。数字只表示量级，具体以目标 CPU 的指令表为准（Agner Fog、uops.info）。

## 手段一：消除重复计算与化简

### 1. 提取公共因子，除法变乘倒数

```cpp
// 之前：n 次除法
for (i) y[i] = x[i] / d;
// 之后：1 次除法 + n 次乘法（注意与精度、-freciprocal-math 的关系）
const float inv = 1.0f / d; for (i) y[i] = x[i] * inv;
```

### 2. 多个除法合并

```cpp
// 之前：a/b + c/d，两次除法
// 之后：(a*d + c*b) / (b*d)，一次除法（注意溢出与精度）
```

### 3. 比较时避免开方与除法

```cpp
if (sqrt(dx*dx + dy*dy) < r)  →  if (dx*dx + dy*dy < r*r)
if (a / b < c)                →  if (a < c * b)     // b > 0，注意符号与溢出
```

### 4. 化简数学表达式

- `pow(x, 2)` → `x*x`，`pow(x, 0.5)` → `sqrt(x)`，`exp(a)*exp(b)` → `exp(a+b)`；
- `log(a/b)` → `log(a) - log(b)`（只需要一次除法时反而相反，视情况）；
- 递推：`sin(k*h)`、`cos(k*h)` 在等间隔角度上用**旋转递推**（复数乘法）替代每次调用；
- 指数在循环中等比时：`e[i+1] = e[i] * r`，替代每次 `exp`；
- 对数域运算：把乘法链转为加法（但要用 `exp` 回去时有代价）。

### 5. 提到循环外

与迭代无关的 `sqrt`、`exp`、`pow` 提到循环外，见《[Loop Invariant Code Motion](/0127_Loop_InvariantMotion)》。

## 手段二：降低精度或用近似

| 方法 | 说明 | 误差 |
| -- | -- | -- |
| **`float` 代替 `double`** | 单精度除法/sqrt/超越函数更快，向量通道数翻倍 | 精度降低（7 位 vs 16 位有效数字），见硬件系列《[IEEE 754](https://junxnone.github.io/xwiki/#/0350_Hardware_Precision_IEEE754)》 |
| **近似指令 + 牛顿迭代** | `rcpps`、`rsqrtps` 给出约 12 位精度的近似，一次牛顿迭代 $y' = y(2 - xy)$（倒数）/ $y'=y(1.5 - 0.5xy^2)$（平方根倒数）提升到约 23 位 | 精度可控，仍快于除法/开方 |
| **多项式/有理函数近似** | 在有限区间内用低阶多项式（Remez/Chebyshev）逼近 `exp`、`log`、`sin`、`tanh`、`sigmoid` | 误差由阶数决定，需要范围归约 |
| **查表 + 插值** | 见《[查表替代分支](/0122_OPT_Branch_LookupTable)》 | 与表大小成正比 |
| **使用快速数学选项** | `-ffast-math` 让编译器用近似/内联指令，见《[快速数学](/0136_OPT_Math_FastMath)》 | 语义放宽 |
| **专用硬件加速函数** | AVX-512 的 `vrcp14ps`、`vrsqrt14ps`、`vgetexpps`、`vscalefps` 等，GPU 的 SFU（特殊函数单元） | 近似 |

表中三列：「方法」，「说明」，「误差」。

倒数的牛顿迭代（一次）：

$$
y_{k+1} = y_k\,(2 - x\,y_k)
$$

其中：

- $x$：要求倒数的数；
- $y_k$：第 $k$ 次近似（初值由 `rcpps` 提供，约 12 位精度）；
- 每次迭代**有效位数大约翻倍**，一次迭代即可达到接近单精度（约 23 位）；用 FMA 实现更高效。

## 手段三：向量数学库

对**批量**的超越函数，向量版库能一次处理多个元素，并利用 SIMD、更优的算法：

| 库 | 说明 |
| -- | -- |
| **Intel SVML / oneMKL VM** | 向量化的数学函数（`vsExp`、`vdLn` 等），精度级别可选（HA/LA/EP） |
| **glibc libmvec**（`-ffast-math` + `-fopenmp-simd`/`-O3`） | GCC 在 `-ffast-math` 下可自动调用向量版 `expf`/`sinf` 等 |
| **SLEEF** | 开源向量数学库，跨平台（x86/ARM/PowerPC） |
| **AMD AOCL-LibM** | AMD 平台 |
| **GPU：CUDA 的 `__expf`、`__sinf` 内建快速函数** | 精度较低但快 |

表中两列：「库」，「说明」。见《[oneMKL](https://junxnone.github.io/xwiki/#/0403_X_BLAS_oneMKL)》。

使用时通常设置**精度模式**（如 MKL VM 的 `VML_LA`/`VML_EP`），**根据业务可接受的误差**选择，避免过度追求精度。

## 手段四：算法层面减少调用

- **Softmax/sigmoid**：`exp` 占主要开销；先减去最大值（数值稳定），用**多项式近似或表**；LLM 中的 **online softmax / FlashAttention** 减少访存同时重排 `exp`，见 AI 系列；
- **范数/归一化**：`1/sqrt(sum)` 只算一次，向量乘以标量；
- **距离计算**：保留平方距离；最近邻搜索里只比较平方距离；
- **三角函数**：用旋转矩阵/复数递推；
- **缓存结果**：对输入有限且重复的函数（如颜色空间转换）用 memo/表。

## 如何确认瓶颈

1. 火焰图/`perf` 看热点是否在 `__ieee754_exp`、`expf`、`logf`、`__divsf3` 等，见《[火焰图](/0099_Tools_Linux_FlameGraph)》；
2. 看 TMA：除法/开方单元繁忙显示为 **Core Bound → Divider**，见《[toplev](/0104_OPT_TMA_Toplev)》；
3. 测量改动前后**时间与精度**，把误差与业务需求对比，见《[基线](/0084_OPT_Method_Baseline)》。

## 小结

- 除法、`sqrt`、超越函数**延迟高、吞吐低**，是常见瓶颈；
- 先**消除/合并/外提**，再**降精度或近似**（倒数 + 牛顿、多项式、查表），再用**向量数学库**；
- 改动要**度量误差**，满足业务精度；
- 用 profile 与 TMA 的 Divider 指标确认是否值得。

## Reference

- [Agner Fog: Instruction tables](https://www.agner.org/optimize/instruction_tables.pdf)
- [SLEEF Vectorized Math Library](https://sleef.org/)

