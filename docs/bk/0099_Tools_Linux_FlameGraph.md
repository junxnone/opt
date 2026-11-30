-----

| Title     | Tools Linux FlameGraph                            |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:15:36Z`                            |
| Updated @ | `2026-11-30T10:15:36Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/99) |

-----

# 火焰图

**火焰图（Flame Graph）** 把采样得到的大量调用栈汇总成一张图，**一眼看出 CPU 时间花在哪些函数及其调用路径上**。它由
Brendan Gregg 发明，是现在最常用的 CPU 剖析可视化方式。已有一篇较早的说明见
[FlameGraph](https://junxnone.github.io/xwiki/#/0285_Doc_FlameGraph)，本文侧重**在性能优化中如何采集、阅读和使用**。

## 怎么读火焰图

``` mermaid
flowchart TB
    subgraph G["一张火焰图（示意）"]
        direction TB
        main["main (整个宽度)"] --> a["parse (宽 30%)"]
        main --> b["compute (宽 60%)"]
        b --> b1["matmul (宽 45%)"]
        b --> b2["norm (宽 15%)"]
    end
```

图中：

  - **纵轴是调用栈深度**：下面是调用者，上面是被调用者，最底下是入口（`main`）；
  - **横轴不是时间顺序**，而是**样本数量（占比）**：同一层的框按字母序排列，**框越宽表示该函数（含其子函数）占用的 CPU
    样本越多**；
  - 上例中 `compute` 占 60%，其中 `matmul` 占 45%，是主要热点；
  - **顶部平坦的宽框**表示函数**自身**耗时多（"平顶"）：优化的第一优先目标；
  - 颜色一般只是为了区分，无含义（有的工具用颜色区分用户态/内核态/内联）。

## 采集与生成

``` bash
# 1. 采样（99 Hz，记录调用栈，持续 30 秒）
perf record -F 99 -g -p PID -- sleep 30        # 或 perf record -F 99 --call-graph dwarf ./app
# 2. 转换并生成 SVG（FlameGraph 工具：https://github.com/brendangregg/FlameGraph）
perf script | ./stackcollapse-perf.pl | ./flamegraph.pl > flame.svg
```

要点：

  - **采样频率**选 99 Hz 而不是 100 Hz，避免与系统定时器同步产生偏差；
  - **调用栈回溯方式**：
      - `-g`（帧指针 fp）：开销最低，要求程序编译时保留帧指针
        `-fno-omit-frame-pointer`，见《[编译优化选项](/0080_OPT_Compiler_Flags)》；
      - `--call-graph dwarf`：用 DWARF 信息还原，不需要帧指针，但开销与数据量更大；
      - `--call-graph lbr`：Intel 的最后分支记录，栈深度有限（约 16–32 层）但开销低；
  - **符号**：需要 `-g`
    调试信息或未剥离符号才能看到函数名，见《[符号与源码关联](/0105_Tools_Vtune_Source)》；
  - 在容器/JIT 语言（Java、Node、Python）中需要对应的符号映射（`perf-map-agent` 等）。

## 常见火焰图类型

| 类型                      | 内容                   | 回答的问题                                           |
| ----------------------- | -------------------- | ----------------------------------------------- |
| **CPU 火焰图**             | 在 CPU 上运行时的调用栈       | CPU 时间花在哪                                       |
| **Off-CPU 火焰图**         | 线程**阻塞**时的调用栈与阻塞时长   | 为什么在等，见《[off-CPU 分析](/0100_Tools_Linux_OffCPU)》 |
| **内存火焰图**               | 内存分配调用栈              | 谁在分配内存                                          |
| **差分火焰图（Differential）** | 两次采样对比，红色表示变多、蓝色表示变少 | 优化前后/版本之间哪里变了                                   |
| **冰柱图（icicle，反转）**      | 从叶子函数向下展开            | 先看最耗时的叶子函数                                      |
| **Hot/Cold 火焰图**        | 同时展示 CPU 与 off-CPU   | 综合视图                                            |

表中三列：「类型」，「内容」，「回答的问题」。

## 使用技巧

1.  **从最宽的平顶开始**：找最宽的框，看它**自身耗时**是否高；
2.  **向下追溯调用者**：同一热点可能被多条路径调用，看是哪一条路径占比大；
3.  **合并相同函数**：使用反转火焰图或搜索功能（SVG 中点击缩放、`Ctrl+F` 搜索）统计某个函数在所有路径下的总占比；
4.  **检查异常的"塔"**：很高但很窄的塔通常是深度递归或框架层层包装，不一定是热点；
5.  **对比优化前后**：用差分火焰图确认改动的效果；
6.  **结合 TMA 和
    PMU**：火焰图只告诉你"哪里耗时"，不告诉你"为什么"，需要进一步用微架构分析，见《[自顶向下排查](/0085_OPT_Method_TopDown)》；
7.  **基于事件的火焰图**：`perf record -e cache-misses`
    可以生成**缓存缺失火焰图**，把硬件事件归因到调用栈。

## 现代工具

| 工具                            | 说明                                                                         |
| ----------------------------- | -------------------------------------------------------------------------- |
| **FlameGraph（Brendan Gregg）** | 原版脚本，生成 SVG                                                                |
| **Speedscope**                | 交互式网页查看器，支持多种格式                                                            |
| **Hotspot**                   | 图形化的 perf 分析器，内置火焰图                                                        |
| **pprof**（Go / Google）        | `pprof -http` 带火焰图视图                                                       |
| **VTune**                     | 自带 Top-down tree 和火焰图视图，见《[Vtune Hotspots](/0057_Tools_Vtune_AT_Hotspots)》 |
| **async-profiler**（Java）      | JVM 的低开销采样，输出火焰图                                                           |
| **py-spy**（Python）            | 无侵入采样 Python 进程并生成火焰图                                                      |

表中两列：「工具」，「说明」。

## 小结

  - 火焰图 = **采样调用栈的汇总可视化**，横轴是**占比**不是时间，纵轴是**调用深度**；
  - 找**最宽的平顶**，并向下追溯调用路径；
  - 采集要保证**调用栈完整**（帧指针/DWARF/LBR）和**符号可用**；
  - 有 CPU、off-CPU、差分等多种类型；它回答"哪里耗时"，"为什么耗时"还需要微架构分析。

## Reference

  - [Brendan Gregg: Flame
    Graphs](https://www.brendangregg.com/flamegraphs.html)
  - [brendangregg/FlameGraph](https://github.com/brendangregg/FlameGraph)
