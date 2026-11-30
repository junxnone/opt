-----

| Title     | Loop InvariantMotion                               |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:24:09Z`                             |
| Updated @ | `2026-11-30T10:24:09Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/127) |

-----

# Loop Invariant Code Motion

**循环不变量外提（Loop-Invariant Code Motion，LICM）**
把循环体内**每次迭代结果都相同**的计算移到循环**外面**，只算一次。这是最基础的循环优化之一，**编译器通常自动完成**，但在**存在别名、函数调用、可能的副作用**时，编译器不敢移动，需要程序员手动外提或给出提示。

## 基本形式

``` cpp
// 优化前：sqrt(a) * k 与 i 无关，却在每次迭代重复计算
for (int i = 0; i < n; ++i)
    y[i] = x[i] * (std::sqrt(a) * k);

// 优化后：移到循环外
const float c = std::sqrt(a) * k;
for (int i = 0; i < n; ++i)
    y[i] = x[i] * c;
```

``` mermaid
flowchart LR
    A["循环内每次迭代：<br/>t = f(a, k)  (与 i 无关)<br/>y[i] = x[i] * t"] -->|LICM| B["循环前：t = f(a, k) 一次<br/>循环内：y[i] = x[i] * t"]
```

图中：与迭代变量无关的表达式 `f(a, k)` 从循环体移到循环前，节省了 $n-1$ 次重复计算。

节省的代价估算：

$$ \\Delta t \\approx (n-1)\\cdot t\_{f} $$

其中：

  - $n$：循环迭代次数；
  - $t\_f$：被外提表达式的单次耗时（如 `sqrt`、除法、函数调用、数组下标计算等）；
  - 外提的收益与 $t\_f$ 和 $n$ 成正比，对**昂贵的运算（除法、`sqrt`、`exp`、函数调用）**和**大循环**最明显。

## 哪些可以外提

| 类型                   | 例子                                              | 说明                                         |
| -------------------- | ----------------------------------------------- | ------------------------------------------ |
| **纯算术表达式**           | `a * b + c`（`a,b,c` 不随循环变化）                     | 编译器一般自动外提                                  |
| **地址/下标计算**          | `p[i*stride + off]` 中的 `stride + off`、`&a[row]` | 外提后循环内变成简单的指针递增（强度削减）                      |
| **常量的类型转换、`sizeof`** | `(float)n`                                      | 同上                                         |
| **循环不变的条件判断**        | `if (flag)` 在循环内但 `flag` 不变                     | 可以做**循环 unswitching**：把 `if` 提到循环外，复制成两份循环 |
| **纯函数调用**            | `std::sqrt(a)`、`std::strlen(s)`（s 不变）           | 编译器需要知道函数无副作用（`const`/`pure` 属性、内建函数）      |
| **加载（load）**         | 读取不变的内存位置                                       | 要证明期间没有写入会改变它（别名分析）                        |

表中三列：「类型」，「例子」，「说明」。

### 循环 unswitching

``` cpp
// 之前：每次迭代都检查 mode
for (int i = 0; i < n; ++i) { if (mode) a[i] += 1; else a[i] -= 1; }
// 之后：判断提到循环外，复制成两个更简单的循环（各自可向量化、无分支）
if (mode) for (int i = 0; i < n; ++i) a[i] += 1;
else      for (int i = 0; i < n; ++i) a[i] -= 1;
```

代价是**代码膨胀**；收益是循环体无分支，易向量化，见《[Branchless
写法](/0120_OPT_Branch_Branchless)》。

## 编译器为什么有时不外提

| 障碍                  | 例子                                                                               | 对策                                                                                                              |
| ------------------- | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **指针别名**            | 循环内通过 `p[i]` 写入，编译器怀疑写入可能改变 `*q`，不敢把 `*q` 的加载外提                                  | 把值拷贝到局部变量再使用；用 `restrict`，见《[指针别名与 restrict](/0132_Loop_Vectorization_Restrict)》                                |
| **函数调用**            | 调用不可见/有副作用的函数                                                                    | 用 `__attribute__((pure/const))`；内联，见《[内联](/0081_OPT_Compiler_Inline)》；LTO 使其可见，见《[LTO](/0083_OPT_Compiler_LTO)》 |
| **`volatile`、原子操作** | 每次访问必须真实发生                                                                       | 若确定不变，手动取出到局部变量                                                                                                 |
| **容器的成员函数**         | `for (i = 0; i < v.size(); ++i)`：`size()` 通常可内联并外提，但如果循环体里调用了可能修改 `v` 的函数，编译器就不敢 | 手动保存 `n = v.size()`                                                                                             |
| **浮点语义**            | 表达式重排可能改变结果                                                                      | 手写外提不会改变语义                                                                                                      |
| **异常/副作用**          | 被外提的操作可能抛异常或有副作用                                                                 | 只能手写，并确保等价                                                                                                      |

表中三列：「障碍」，「例子」，「对策」。

### 典型坑：循环条件里的函数调用

``` cpp
// strlen 每次迭代都重新扫描整个字符串 → O(n²)
for (size_t i = 0; i < strlen(s); ++i) { s[i] = toupper(s[i]); }  // 循环体写 s，编译器不敢外提 strlen

// 手动外提
for (size_t i = 0, n = strlen(s); i < n; ++i) { s[i] = toupper(s[i]); }
```

这是一个经典的 **"二次方"陷阱**：把 `O(n)` 的函数放在循环条件里。

## 如何确认编译器是否做了

``` bash
g++ -O2 -fopt-info-loop-optimized main.cpp        # 部分版本会报告
# 或查看汇编：外提的计算应出现在循环标签之前
objdump -d --no-show-raw-insn a.out | less
```

在 [Compiler
Explorer](https://junxnone.github.io/xwiki/#/0253_Tools_CompilerExplorer)
对比有无手动外提的汇编最直观。

## 与其他优化的关系

  - **强度削减**：外提后，循环内的乘法常变成加法，见《[Strength
    Reduction](/0130_Loop_StrengthReduction)》；
  - **向量化**：循环体更简单，更易向量化，见《[向量化报告](/0131_Loop_Vectorization_Report)》；
  - **微基准**：基准循环里的表达式如果被外提或常量折叠，会得到不真实的结果，见《[Microbenchmark
    陷阱](/0095_OPT_Bench_Pitfalls)》。

## 小结

  - LICM 把**每次迭代结果相同的计算移出循环**，只算一次；
  - 编译器通常自动做，但**别名、函数副作用、volatile** 会阻止，需要手动外提或加 `restrict`/`pure`；
  - 注意**循环条件中的函数调用**（如 `strlen`）与**循环 unswitching**；
  - 用汇编确认，并实测。

## Reference

  - [Wikipedia: Loop-invariant code
    motion](https://en.wikipedia.org/wiki/Loop-invariant_code_motion)
  - [LLVM: LICM
    Pass](https://llvm.org/docs/Passes.html#licm-loop-invariant-code-motion)
