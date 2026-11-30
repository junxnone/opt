-----

| Title     | Loop SoftwarePipelining                            |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:24:16Z`                             |
| Updated @ | `2026-11-30T10:24:16Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/129) |

-----

# Software Pipelining

**软件流水（Software Pipelining）**
把循环**不同迭代的不同阶段重叠执行**：就像工厂流水线，当前迭代在做"计算"时，下一迭代已经在做"加载"，上一迭代在做"存储"。目的是**用独立的操作填满
CPU 的执行单元，隐藏延迟（尤其是访存与长延迟运算）**，提高指令级并行（ILP）。它是**循环展开 +
指令重排**的高级形式，编译器可自动做（modulo
scheduling），也可以手写。

## 基本思想

假设一次迭代分成三个阶段：**Load（取数）→ Compute（计算）→
Store（存结果）**。无流水时，三个阶段串行，下一迭代要等上一迭代全部完成（或至少相邻阶段互相等待）。

``` mermaid
flowchart TB
    subgraph NO["无软件流水：阶段串行"]
        direction LR
        a1["迭代0 Load"] --> a2["迭代0 Compute"] --> a3["迭代0 Store"] --> a4["迭代1 Load"] --> a5["迭代1 Compute"] --> a6["迭代1 Store"]
    end
    subgraph SW["软件流水：不同迭代重叠"]
        direction LR
        b1["周期 k：<br/>迭代 i+2 Load<br/>迭代 i+1 Compute<br/>迭代 i Store"]
    end
```

图中：

  - 上方：每次迭代三个阶段串行，延迟长的阶段（如 Load 若缓存缺失）造成大量空转；
  - 下方：稳态下**每个周期同时包含三个不同迭代的不同阶段**，各阶段使用不同的功能单元，互不阻塞，整体吞吐接近**每次迭代只需要最慢阶段的时间**。

## 结构：序言、稳态、尾声

``` mermaid
flowchart LR
    P["序言 Prologue<br/>填充流水线<br/>(启动前几次迭代的早期阶段)"] --> K["稳态 Kernel<br/>每轮同时执行多迭代的不同阶段"] --> E["尾声 Epilogue<br/>排空流水线<br/>(完成最后几次迭代的后期阶段)"]
```

图中：

  - **Prologue**：流水线还没填满，只执行前面迭代的早期阶段；
  - **Kernel**：稳态循环，每一轮并行推进多个迭代；
  - **Epilogue**：排空，完成剩余迭代的后期阶段。

这与《[Loop Peeling](/0128_Loop_Peeling)》类似，序言/尾声就是被剥离出的迭代片段。

## 手写示例

``` cpp
// 原：每次迭代 load → 计算 → store，load 延迟暴露
for (int i = 0; i < n; ++i) {
    float x = a[i];            // load（可能 cache miss，延迟长）
    float y = heavy(x);        // compute
    b[i] = y;                  // store
}

// 软件流水：提前一次迭代发起 load
float x = a[0];                                    // 序言：为迭代 0 发起 load
for (int i = 0; i < n - 1; ++i) {
    float next = a[i + 1];                         // 提前加载下一迭代的数据（与本迭代计算重叠）
    b[i] = heavy(x);                               // 计算并存储本迭代
    x = next;
}
b[n - 1] = heavy(x);                               // 尾声：最后一次
```

这里把"下一迭代的 load"与"当前迭代的 compute"重叠，**load
延迟被隐藏**。这与**预取**效果类似（《[预取](https://junxnone.github.io/xwiki/#/0433_Hardware_CPU_Cache_Prefetch)》），但直接加载到寄存器。

## 与乱序执行的关系

现代 x86 处理器是**乱序（Out-of-Order）** 的，硬件的 **ROB（重排序缓冲）**
窗口（数百条指令）可以自动在迭代间重叠，所以：

  - **在 x86 上，编译器常常不做复杂的软件流水**，硬件已经提供了类似效果；
  - 当**单次迭代的指令数很大**、超出 ROB 窗口，或**依赖链很长**时，手动重排/展开仍然有帮助；
  - 在**顺序执行（in-order）**的处理器（部分嵌入式 DSP、VLIW、早期 Atom/ARM 小核、GPU
    的某些路径、Intel Itanium）上，软件流水**非常关键**，编译器会用 **modulo
    scheduling** 自动生成。

## 启动间隔（Initiation Interval）

软件流水的核心指标是 **启动间隔 II**：相邻两个迭代开始之间相隔的周期数，吞吐 = $1/II$ 次迭代/周期。II
的下界由两类约束决定：

$$ II \\ge \\max\\left(\\text{ResMII},\\ \\text{RecMII}\\right) $$

其中：

  - $\\text{ResMII}$：**资源约束**的最小 II，即各类功能单元的需求量 ÷ 可用数量的最大值（如一次迭代有 4
    次加载、每周期只能 2 次加载，则 ResMII ≥ 2）；
  - $\\text{RecMII}$：**依赖环约束**的最小 II，来自循环携带依赖（"递归"）：依赖环路的总延迟 ÷
    环路跨越的迭代距离；
  - 例：`sum += a[i]` 的浮点加法延迟 4 周期、距离 1，则 RecMII = 4，单累加器无法超过每 4
    周期一次迭代，要靠多累加器拆开依赖环，见《[Loop
    Unrolling](/0123_Loop_Unrolling)》。

## 与展开、多累加器的配合

1.  **展开**增大基本块，给调度器更多独立指令；
2.  **多累加器**降低 RecMII；
3.  **软件流水/重排**把加载提前、存储推后，隐藏延迟；
4.  受限于**寄存器数量**：重叠的迭代越多，同时活跃的变量越多，需要的寄存器也越多（"寄存器压力"），过多会溢出，反而更慢。

## 如何验证

  - 看**汇编**：稳态循环里是否有"本次迭代的计算"与"下次迭代的 load"交错；
  - **perf/VTune**：对比 IPC、Core Bound、Memory Bound
    占比，见《[toplev](/0104_OPT_TMA_Toplev)》；
  - 用 `llvm-mca` 或 Intel IACA（已停止）静态分析流水吞吐；
  - 在**真实数据规模**下测试（缓存缺失才暴露 load 延迟），见《[Microbenchmark
    陷阱](/0095_OPT_Bench_Pitfalls)》。

## 小结

  - 软件流水 = **让不同迭代的不同阶段重叠**，隐藏延迟、提高 ILP；
  - 结构：**序言 → 稳态 → 尾声**，性能由 **II**（受资源和依赖环限制）决定；
  - x86 乱序核**硬件自动重叠**，手写主要用于超长循环体、长依赖链；**顺序核/DSP** 上非常重要；
  - 注意**寄存器压力**。

## Reference

  - B. R. Rau, *Iterative Modulo Scheduling*, 1994
  - [Wikipedia: Software
    pipelining](https://en.wikipedia.org/wiki/Software_pipelining)
