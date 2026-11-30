-----

| Title     | Loop Peeling                                       |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:24:13Z`                             |
| Updated @ | `2026-11-30T10:24:13Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/128) |

-----

# Loop Peeling

**循环剥离（Loop Peeling）**
把循环的**前几次（或后几次）迭代单独拿出来**，写成循环外的普通代码，让**剩下的主循环变得规则**。这样主循环里就**不必再处理边界条件、特殊情况、未对齐**，更容易被**向量化、展开**和优化。它常与《[Loop
Unrolling](/0123_Loop_Unrolling)》《[Loop Tiling](/0125_Loop_Tiling)》和
SIMD 的对齐/尾部处理一起使用。

## 基本形式

``` cpp
// 原循环：第一次迭代有特殊情况（i == 0 时没有前一个元素）
for (int i = 0; i < n; ++i) {
    if (i == 0) b[i] = a[i];
    else        b[i] = a[i] + a[i-1];
}

// 剥离第一次迭代：主循环不再需要判断
b[0] = a[0];
for (int i = 1; i < n; ++i) b[i] = a[i] + a[i-1];
```

``` mermaid
flowchart LR
    A["原循环 i = 0 … n-1<br/>每次迭代判断是否边界"] -->|剥离| B["peel：单独执行 i = 0"]
    A --> C["主循环：i = 1 … n-1<br/>无边界判断，规则"]
```

图中：把第一次迭代**剥离**成独立代码，剩余主循环**去掉了条件分支**，每次迭代的操作完全相同，利于向量化与流水线。

## 三种常见用途

### 1\. 去除边界条件

像上例，循环的**头或尾**有特殊处理时，剥离后主循环无分支；对 Stencil、卷积等**边界处理**特别有用，见《[Stencil
优化](/0139_OPT_Case_Stencil)》《[卷积优化](/0138_OPT_Case_Convolution)》。

### 2\. 对齐剥离（Alignment Peeling）

向量化的对齐加载更快（或某些指令要求对齐）。若数组起始地址不对齐，可先**用标量处理前几个元素直到地址对齐**，之后的主循环就是对齐的向量循环：

``` cpp
// 先标量处理，直到 &a[i] 对齐到 32 字节
int i = 0;
while (i < n && (reinterpret_cast<uintptr_t>(a + i) & 31)) { process(a[i]); ++i; }
// 对齐后的向量化主循环
for (; i + 8 <= n; i += 8) { __m256 v = _mm256_load_ps(a + i); ... }   // 对齐加载
// 剩余尾部
for (; i < n; ++i) process(a[i]);
```

剥离的迭代数最多为 $\\text{vector\_width} - 1$。注意：**现代 CPU
上未对齐加载（`loadu`）在数据实际对齐或不跨 Cache Line
时几乎没有惩罚**，所以对齐剥离在新架构上收益变小，常常只在**跨 Cache Line /
跨页**很多时才有意义，见硬件系列《[数据对齐](https://junxnone.github.io/xwiki/#/0429_Hardware_Data_Alignment)》。

### 3\. 尾部剥离（Remainder/Epilogue）

当循环次数不是向量宽度/展开因子的整数倍时，把**最后不足一组的元素**拆出来单独处理：

``` cpp
int i = 0;
for (; i + 8 <= n; i += 8) {...}   // 主向量循环
for (; i < n; ++i)      {...}      // 尾部标量（剥离出来的余数）
```

尾部也可以用**掩码向量**一次处理，避免标量尾部循环，见《[掩码与尾部处理](/0135_PARA_SIMD_Mask)》。

## 其他用途：打破首次迭代的依赖/特殊值

``` cpp
// 例：前缀类计算，第一次迭代用初值，后续用上一次结果
x = f(init);                       // 剥离的第一次
for (int i = 1; i < n; ++i) x = g(x, a[i]);
```

剥离后，主循环内不需要 `if (i==0)`，**循环携带依赖更清晰**。

## 与相关优化的区别

| 优化                                      | 作用                         | 与 Peeling 的关系                                                         |
| --------------------------------------- | -------------------------- | --------------------------------------------------------------------- |
| **Loop Peeling**                        | 取出**首/尾若干次迭代**，主循环规则化      | —                                                                     |
| **Loop Unrolling**                      | 复制循环体、减少迭代次数；需要处理余数        | 余数部分常通过 peeling/epilogue 实现，见《[Loop Unrolling](/0123_Loop_Unrolling)》 |
| **Loop Splitting（Index Set Splitting）** | 按条件把迭代范围**拆成多个区间**，各用不同循环体 | Peeling 是其特例（拆出很小的区间）                                                 |
| **Loop Unswitching**                    | 把循环不变的条件提到外面，复制循环          | 见《[Loop Invariant Code Motion](/0127_Loop_InvariantMotion)》           |
| **Loop Fission**                        | 拆分循环体，不是拆分迭代范围             | 见《[Loop Fission](/0126_Loop_Fission)》                                 |

表中三列：「优化」，「作用」，「与 Peeling 的关系」。

## 代价与权衡

| 代价           | 说明                               |
| ------------ | -------------------------------- |
| **代码膨胀**     | 剥离的代码是额外的副本，多次剥离会增大体积            |
| **剥离次数**     | 迭代数很少（如 3 次）时，剥离相当于完全展开；次数大则体积显著 |
| **短循环收益不明显** | 循环总迭代数很小时，主循环优势有限                |
| **复杂性**      | 手写需要小心边界、索引，容易出错；编译器自动完成更可靠      |

表中两列：「代价」，「说明」。

## 编译器行为

编译器的向量化器会\*\*自动生成 peel（对齐）、主向量循环与 remainder（尾部）\*\*三段代码。可以在向量化报告里看到，如
GCC 的 `-fopt-info-vec-optimized` 提示"loop vectorized"，ICX 的
`-qopt-report` 指出 "peeled loop"、"remainder
loop"，见《[向量化报告](/0131_Loop_Vectorization_Report)》。若程序员用
`#pragma omp simd aligned(a:32)` 声明已对齐，编译器就可以省去对齐剥离。

## 小结

  - Peeling = **把首/尾若干次迭代拿出来单独处理**，让主循环**规则、无边界判断**；
  - 用途：**去边界条件、对齐剥离、尾部处理、打破首次依赖**；
  - 代价是**代码膨胀**；现代 CPU 上对齐剥离的价值下降；
  - 编译器向量化时自动生成 peel/main/remainder，必要时用 `aligned` 子句与掩码简化。

## Reference

  - [Wikipedia: Loop
    splitting](https://en.wikipedia.org/wiki/Loop_splitting)
