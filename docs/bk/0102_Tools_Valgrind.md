-----

| Title     | Tools Valgrind                                     |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:15:45Z`                             |
| Updated @ | `2026-11-30T10:15:45Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/102) |

-----

# valgrind cachegrind

**Valgrind** 是一个通过**动态二进制插桩**运行程序的工具框架，内含多个工具。**Cachegrind** 模拟 CPU 的
**L1/LL 缓存与分支预测器**，**精确计数**每行代码的指令数、缓存缺失和分支预测失败；**Callgrind**
在此基础上记录**调用图**。它给出的是**确定性、可重复**的数字（不受系统噪声影响），代价是运行速度慢约
**20–50 倍**。

## 与采样工具的区别

| 维度        | Cachegrind/Callgrind                   | perf / VTune 采样 |
| --------- | -------------------------------------- | --------------- |
| **方式**    | 对每条指令**模拟**执行并计数                       | 按时间或事件**采样**    |
| **结果**    | **精确**、**确定性**、可重复                     | 统计估计，有噪声        |
| **速度**    | 慢 20–50 倍                              | 接近原速            |
| **缓存/分支** | **模拟的**理想模型                            | **真实硬件**行为      |
| **适合**    | 比较两个版本的**指令数/缺失数**（噪声无关，可进 CI）、小规模精确分析 | 真实负载与真实性能       |

表中三列：「维度」，「Cachegrind/Callgrind」，「perf/VTune」。注意：Cachegrind
的缓存是**简化模型**（不模拟预取、乱序、真实的替换策略），数值用于**相对比较**，不等于真实硬件的缺失数。

## 使用

``` bash
g++ -O2 -g main.cpp -o app          # -g 以便定位到源码行

# Cachegrind
valgrind --tool=cachegrind ./app
cg_annotate cachegrind.out.<pid>                      # 按函数汇总
cg_annotate cachegrind.out.<pid> /path/main.cpp       # 逐行标注源码
valgrind --tool=cachegrind --branch-sim=yes ./app     # 同时模拟分支预测

# Callgrind（含调用图）
valgrind --tool=callgrind ./app
callgrind_annotate callgrind.out.<pid>
kcachegrind callgrind.out.<pid>                       # 图形界面（KCachegrind/QCachegrind）
```

## Cachegrind 输出指标

| 指标                         | 含义                            |
| -------------------------- | ----------------------------- |
| `I refs`                   | 执行的指令数                        |
| `I1 misses` / `LLi misses` | 指令缓存 L1 / 最后一级缺失              |
| `D refs`                   | 数据访问次数（读 `rd` + 写 `wr`）       |
| `D1 misses` / `LLd misses` | 数据缓存 L1 / 最后一级缺失              |
| `Mispred`                  | 分支预测失败数（需 `--branch-sim=yes`） |

表中两列：「指标」，「含义」。

可以据此估算周期（`cg_annotate` 的 CEst 近似）：

$$ \\text{CEst} = I\_{\\text{refs}} + 10\\cdot
(D1\_{\\text{miss}}+I1\_{\\text{miss}}) + 100\\cdot (LL\_{\\text{miss}})
$$

其中各项权重（例如 L1 缺失按 10 周期、LL 缺失按 100 周期）是粗略经验值，只用于**排序热点**，**不要当作真实周期数**。

## 适用场景

1.  **找缓存不友好的代码行**：逐行标注里 `D1mr`（数据读 L1 缺失）很高的行，通常对应跨步访问、数据布局差，见《[Mem
    Locality](/0110_Mem_Locality)》《[AoS 与
    SoA](/0111_Mem_Layout_AoSSoA)》；
2.  **对比两个版本**：指令数和缺失数是确定性的，**不受频率、噪声影响**，适合在 CI 里做**性能回归**（比计时更稳定）；
3.  **统计指令数**：Callgrind 的 `Ir`（指令读取数）是精确的，适合比较算法实现；
4.  **没有硬件计数器权限的环境**（如某些虚拟机/CI）；
5.  配合 **callgrind 的 `--toggle-collect`** 只分析关键函数，缩短运行时间；
6.  分析**调用关系**：Callgrind 可以生成完整调用图。

## 局限

  - **慢**：不适合大规模真实负载，要缩小输入；
  - **缓存模型简化**：不反映真实硬件（预取、多级、共享缓存、真实替换策略）；
  - **多线程**：Valgrind 将线程**串行化**执行，不能反映并行行为（用 Helgrind/DRD 检查线程错误）；
  - **不支持部分新指令**（如较新的 AVX-512 子集），需要查看版本支持情况；
  - 看不到系统调用以外的**内核时间**与 I/O 等待。

## Valgrind 的其他工具

| 工具                 | 用途                  |
| ------------------ | ------------------- |
| **Memcheck**（默认）   | 检测内存错误：越界、使用未初始化、泄漏 |
| **Massif**         | 堆内存使用剖析（随时间的堆增长）    |
| **Helgrind / DRD** | 线程同步错误、数据竞争         |
| **DHAT**           | 动态堆分析（分配热点、生命周期）    |

表中两列：「工具」，「用途」。

## 小结

  - Cachegrind/Callgrind 通过**模拟**得到**精确、确定性**的指令、缓存缺失与分支预测数据；
  - 缓存模型是**简化**的，用于**相对比较与定位**，不是真实硬件数字；
  - 慢 20–50 倍，适合小输入、CI 回归、定位缓存不友好的源码行；
  - 真实硬件行为请用 perf/VTune 验证。

## Reference

  - [Valgrind:
    Cachegrind](https://valgrind.org/docs/manual/cg-manual.html)
  - [Valgrind:
    Callgrind](https://valgrind.org/docs/manual/cl-manual.html)
