-----

| Title     | Loop Unrolling                                     |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:23:56Z`                             |
| Updated @ | `2026-11-30T10:23:56Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/123) |

-----

# Loop Unrolling

**循环展开（Loop Unrolling）**
把循环体复制若干份，让**一次迭代做多次原来的工作**，相应地**迭代次数减少**。它减少了循环控制的开销（计数器自增、比较、分支），并给编译器和
CPU **更大的优化窗口**：更多独立指令可以并行、更容易做指令调度与向量化。是《[Loop
Optimization](/0049_Loop)》系列中最基础的一项。

## 基本形式

``` cpp
// 原循环
for (int i = 0; i < n; ++i) sum += a[i];

// 展开 4 倍
int i = 0;
for (; i + 4 <= n; i += 4) {
    sum += a[i]; sum += a[i+1]; sum += a[i+2]; sum += a[i+3];
}
for (; i < n; ++i) sum += a[i];          // 处理剩余的 n % 4 个（remainder / epilogue）
```

要点：

  - **展开因子** $u$（如 4）：循环体复制 $u$ 份；
  - **剩余迭代**：当 $n$ 不是 $u$ 的倍数时，需要一个**尾部循环**处理余数，见《[Loop
    Peeling](/0128_Loop_Peeling)》。

## 收益来源

``` mermaid
flowchart LR
    A["减少循环开销<br/>计数器 / 比较 / 跳转 每 u 次才一次"] --> E["更快"]
    B["更多独立指令在同一基本块<br/>便于指令级并行与调度"] --> E
    C["减少分支<br/>降低预测压力，见分支预测"] --> E
    D["为向量化/软件流水创造条件"] --> E
```

图中：

  - **循环开销**：每次迭代的 `i++`、`i < n`、`jmp` 约 2–3 条指令，展开 4 倍后这部分占比降为 1/4；
  - **指令级并行（ILP）**：展开后同一基本块里有更多互相独立的运算，**乱序执行**窗口里可同时发射，见硬件系列《[超标量与乱序执行](https://junxnone.github.io/xwiki/#/0360_Hardware_CPU_Superscalar)》；
  - 对依赖链，展开本身**不能缩短依赖链**，但可以配合**多个累加器**（见下）打破依赖。

## 配合多累加器打破依赖链

上面的求和有**循环携带依赖**：`sum` 每次加法都要等上一次完成，**浮点加法延迟约 4 个周期，吞吐是每周期 2 次**，单累加器只能每
4 周期做 1 次加法。使用多个独立累加器：

``` cpp
float s0 = 0, s1 = 0, s2 = 0, s3 = 0;
int i = 0;
for (; i + 4 <= n; i += 4) {
    s0 += a[i]; s1 += a[i+1]; s2 += a[i+2]; s3 += a[i+3];
}
float sum = (s0 + s1) + (s2 + s3);
for (; i < n; ++i) sum += a[i];
```

所需累加器个数的经验估算：

$$ u \\approx L \\times T $$

其中：

  - $u$：需要的独立累加器（展开）数量；
  - $L$：该运算的**延迟**（周期），如浮点加法/FMA 约 4；
  - $T$：每周期**吞吐**（可并行发射的运算数），如 2；
  - 例：$L=4, T=2$，则 $u\\approx 8$ 个独立累加器才能让加法单元满载。

注意：**浮点加法不满足结合律**，改变求和顺序会使结果略有不同；编译器默认**不会**这么做，需要 `-ffast-math`（或
`-fassociative-math`）或手写，见《[快速数学](/0136_OPT_Math_FastMath)》。整数加法满足结合律，编译器可以安全展开。

## 编译器与手动展开

``` bash
g++ -O2 -funroll-loops main.cpp        # GCC：展开循环（-O3 不一定自动展开）
clang++ -O2 -mllvm -unroll-count=4 ...
```

``` cpp
#pragma GCC unroll 4              // GCC 8+，对紧随的循环
#pragma unroll(4)                 // Intel / Clang 风格： #pragma clang loop unroll_count(4)
for (...) {...}
```

OpenMP 也有 `#pragma omp unroll
partial(4)`（5.1）。编译器通常**已经会自动展开小循环**，手动展开主要用于：

  - 编译器没展开或展开不够（用报告确认：`-fopt-info-loop`、`-qopt-report`）；
  - 需要**多累加器**打破依赖，而编译器因浮点语义不敢重排；
  - 与 SIMD intrinsics 配合时手动控制。

## 代价与取舍

| 代价          | 说明                                                                    |
| ----------- | --------------------------------------------------------------------- |
| **代码膨胀**    | 体积增加 $u$ 倍，影响指令缓存/uop 缓存，见《[Front-End Bound](/0090_OPT_TMA_FrontEnd)》 |
| **寄存器压力**   | 多个累加器和临时变量占用更多寄存器，可能溢出到栈                                              |
| **余数处理**    | 需要额外的尾部循环，短循环下占比高                                                     |
| **收益递减**    | 超过依赖延迟-吞吐所需的 $u$ 后，再展开没有收益                                            |
| **与向量化的重叠** | 向量化本身已经"展开"了向量宽度，再展开是**向量化后的**展开（常展 2–4 倍）                            |

表中两列：「代价」，「说明」。

## 如何选择展开因子

1.  **看循环是否受依赖链限制**（TMA 的 Core Bound），见《[toplev](/0104_OPT_TMA_Toplev)》；
2.  用上面的 $u\\approx L\\times T$ 估计；
3.  **扫描**不同展开因子（1, 2, 4, 8）实测，选择最快的；
4.  对小循环体收益最大，对已经很大的循环体几乎没有收益。

## 小结

  - 循环展开 = **复制循环体、减少迭代次数**，降低循环开销，增加 ILP；
  - 对**依赖链**要配合**多累加器**，浮点会改变结果顺序；
  - 代价是**代码膨胀、寄存器压力、余数处理**；
  - 让编译器先做，确认不足再手动，并实测选择展开因子。

## Reference

  - [Wikipedia: Loop
    unrolling](https://en.wikipedia.org/wiki/Loop_unrolling)
  - [Intel 64 and IA-32 Architectures Optimization Reference
    Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
