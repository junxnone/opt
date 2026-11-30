-----

| Title     | OPT Math FastMath                                  |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:28:51Z`                             |
| Updated @ | `2026-11-30T10:28:51Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/136) |

-----

# 快速数学 -ffast-math

`-ffast-math`（以及 `-Ofast` 隐含它）让编译器**放宽 IEEE 754
浮点语义**，换取更激进的优化：重排运算顺序、用倒数乘法代替除法、假设没有
NaN/Inf、允许 FMA 融合等。**速度可以快数倍（尤其是向量化浮点归约），但结果可能与严格语义不同，甚至在含 NaN
的程序里出错**。本文说明它具体改变了什么、风险在哪，以及如何**只开启需要的那部分**。选项概览见《[编译优化选项](/0080_OPT_Compiler_Flags)》，浮点背景见硬件系列《[IEEE 754](https://junxnone.github.io/xwiki/#/0350_Hardware_Precision_IEEE754)》。

## 为什么默认不允许这些优化

IEEE 754 浮点**不满足代数规律**：

$$ (a + b) + c ;\\ne; a + (b + c)\\quad(\\text{舍入误差不同}) $$

其中 $a,b,c$ 为浮点数；例如 $a=10^{16},\\ b=-10^{16},\\ c=1$：左边 $(a+b)+c = 1$，右边
$a+(b+c)=10^{16}+(-10^{16}+1)=10^{16}+(-10^{16}) = 0$（因为 $-10^{16}+1$
舍入回 $-10^{16}$）。结果完全不同。所以**编译器默认不能重排浮点运算**，即使重排后更快、更适合向量化。

## \-ffast-math 打开了哪些子选项

| 选项                            | 含义                                | 风险                                                                      |
| ----------------------------- | --------------------------------- | ----------------------------------------------------------------------- |
| `-fassociative-math`          | 允许**重新结合**：$(a+b)+c \\to a+(b+c)$ | 结果改变；**允许向量化归约**（多累加器），这是最大的收益来源                                        |
| `-freciprocal-math`           | 允许 `x / y` → `x * (1/y)`          | 精度略变（\~1 ULP）                                                           |
| `-fno-signed-zeros`           | 假设 $+0$ 与 $-0$ 等价                 | 依赖 `-0.0` 符号的代码（如 `atan2`、`1/x` 的符号）出错                                  |
| `-fno-trapping-math`          | 假设浮点运算不产生可捕获异常                    | 依赖浮点异常的代码失效                                                             |
| `-ffinite-math-only`          | **假设没有 NaN 和 Inf**                | `isnan(x)`、`isinf(x)` 检查可能被**优化掉**；含 NaN/Inf 的数据产生未定义结果                 |
| `-fno-math-errno`             | 数学函数（`sqrt`、`log`）不设置 `errno`     | 依赖 `errno` 的错误处理失效；**允许内联成单条指令（如 `sqrtss`）**                            |
| `-funsafe-math-optimizations` | 以上的集合再加更激进的变换（如改变 `sqrt` 近似）      | 精度风险                                                                    |
| `-fcx-limited-range`          | 复数乘除用朴素公式，不处理溢出/NaN               | 极端值出错                                                                   |
| `-ffp-contract=fast`          | 允许 **FMA 融合**（`a*b+c` 一条指令，只舍入一次） | 结果与不融合略有不同（通常更精确，但不一致）；GCC 默认已是 `fast`（非 ISO 模式）；Clang 默认 `on`（仅同一表达式内） |

表中三列：「选项」，「含义」，「风险」。`-Ofast = -O3 + -ffast-math`（以及 Fortran 的
`-fno-protect-parens` 等），**同时放宽标准一致性**。

## 收益从哪来

``` mermaid
flowchart LR
    A["允许重新结合"] --> B["浮点归约可向量化<br/>(多累加器/SIMD 水平相加)"]
    C["允许倒数/近似"] --> D["除法→乘法<br/>sqrt、1/sqrt 用近似指令 + 牛顿迭代"]
    E["假设无 NaN/Inf、无 errno"] --> F["去掉检查与分支<br/>内联 sqrt/min/max"]
    G["允许 FMA"] --> H["乘加融合，吞吐翻倍"]
    B --> R["更快"]
    D --> R
    F --> R
    H --> R
```

图中：四类放宽分别带来**归约向量化、更便宜的除法/开方、更少的检查、乘加融合**，其中**归约向量化**（如 `sum +=
a[i]`）通常最显著：不开 `-fassociative-math`，`for (...) sum += a[i]`
因为要保持严格的加法顺序，**无法向量化**，开了之后可以用多个 SIMD
累加器并行求和，见《[向量化报告](/0131_Loop_Vectorization_Report)》。

## 风险与典型事故

| 事故                     | 原因                                                                      |
| ---------------------- | ----------------------------------------------------------------------- |
| **NaN 检查被优化掉**         | `-ffinite-math-only` 下 `if (x != x)`、`std::isnan(x)` 编译成 `false`        |
| **结果略有差异、测试失败**        | 重排后舍入不同，回归测试用 `==` 比较                                                   |
| **不同编译器/机器结果不同**       | 向量宽度、累加器个数不同 → 求和顺序不同 → 结果不同，**失去可复现性**                                 |
| **误差累积变大或变小**          | 重排可能破坏精心设计的补偿算法                                                         |
| **Kahan 求和被"优化掉"**     | `-fassociative-math` 下 `(sum + y) - sum - y` 可以代数化简为 0，**补偿项消失**（见下）    |
| **数值敏感算法失效**           | 迭代求解器收敛判断、`fabs(a-b)<eps` 比较、与 `-0.0` 有关的函数                             |
| **链接库中的一部分 fast-math** | `-ffast-math` 在**链接**时会设置 FTZ/DAZ（清零非规格化数）的启动代码，**影响整个进程的全部浮点运算**，包括其他库 |

表中两列：「事故」，「原因」。

最后一条值得注意：GCC 在带有 `-ffast-math` 的**可执行文件/共享库**启动时会调用 `crtfastmath.o`，设置
**FTZ（Flush-To-Zero）/DAZ（Denormals-Are-Zero）**，把非规格化数当 0，这是**进程级**的
MXCSR 设置，会影响**同进程里没有用 fast-math
编译的代码**。非规格化数相关见硬件系列《[舍入误差与非规格化数](https://junxnone.github.io/xwiki/#/0354_Hardware_Precision_Rounding)》。

### Kahan 求和被破坏的例子

``` cpp
float sum = 0, c = 0;                    // c：补偿项
for (...) {
    float y = a[i] - c;
    float t = sum + y;
    c = (t - sum) - y;                   // 代数上恒等于 0，但浮点下是被舍掉的低位
    sum = t;
}
```

在 `-ffast-math` 下，编译器按实数代数把 `(t - sum) - y` 化简成 0，**补偿完全失效**，要使用
`#pragma float_control(precise, on)` 或
`__attribute__((optimize("no-associative-math")))` 或把该函数放到单独的无 fast-math
的文件里。

## 更安全的用法

不要一股脑 `-Ofast`，**只开需要的、能接受的**：

``` bash
# 只允许归约重排（向量化求和），其他保持严格
g++ -O3 -fassociative-math -fno-signed-zeros -fno-trapping-math -march=native ...
# 只用 OpenMP SIMD 明确允许某个归约循环重排，其余代码保持严格语义
#pragma omp simd reduction(+:sum)
for (int i = 0; i < n; ++i) sum += a[i];
# 允许 FMA 与倒数但保留 NaN 语义
g++ -O3 -ffp-contract=fast -freciprocal-math -fno-math-errno ...
```

`#pragma omp simd reduction` 是**局部**地声明"这个归约可以重排"，**比全局 fast-math
安全得多**，见《[OpenMP SIMD](/0025_PARA_OpenMP_SIMD)》。也可以用
**函数级属性**（GCC `__attribute__((optimize("fast-math")))`、Clang
`#pragma clang fp reassociate(on)`）限定范围。

## 验证与可复现性

1.  **与严格版本对比**结果：定义**可接受的相对/绝对误差**（如 $10^{-5}$），用容差比较而不是
    `==`，见《[基线](/0084_OPT_Method_Baseline)》；
2.  用**有 NaN/Inf/非规格化数**的测试输入检查行为；
3.  需要**跨机器位级可复现**的场景（金融、科学验证）**不要用
    fast-math**，且要固定并行归约顺序，见《[Reduction](/0144_PARA_Patterns_Reduction)》；
4.  用 `-fno-fast-math` 或 `-Wfloat-equal` 审查比较；
5.  测量收益：对比有无 fast-math 的耗时，若无明显差别，就**保持严格语义**。

## 小结

  - `-ffast-math` 放宽 IEEE 语义，换取**归约向量化、倒数/近似、更少检查、FMA**；
  - 风险：**NaN/Inf 检查失效、结果改变与不可复现、补偿算法失效、进程级 FTZ/DAZ**；
  - 更好的做法：**只开需要的子选项，或用 `omp simd reduction` 局部放宽**；
  - 用**容差比较**与含异常值的输入验证。

## Reference

  - [GCC: Optimize Options
    (-ffast-math)](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
  - David Goldberg, *What Every Computer Scientist Should Know About
    Floating-Point Arithmetic*, 1991
