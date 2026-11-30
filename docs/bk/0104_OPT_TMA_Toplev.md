-----

| Title     | OPT TMA Toplev                                     |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:15:51Z`                             |
| Updated @ | `2026-11-30T10:15:51Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/104) |

-----

# toplev 与 perf stat --topdown

**TMA（Top-down Microarchitecture Analysis）**
需要读取一组硬件计数器并按公式换算成各类瓶颈占比。手算既繁琐又容易出错，所以有现成的工具：**`perf
stat --topdown`**（顶层 4 类，开箱即用）和 **`toplev`**（pmu-tools
提供，支持多层展开、跨微架构）。方法论见《[TMA](/0047_OPT_TMA)》，各类瓶颈见《[Front-End
Bound](/0090_OPT_TMA_FrontEnd)》《[Bad
Speculation](/0091_OPT_TMA_BadSpeculation)》。

## perf stat --topdown

``` bash
# 系统级（所有 CPU），统计 10 秒
perf stat --topdown -a -- sleep 10
# 指定进程/程序
perf stat --topdown ./app
# 新版 perf 的 TopdownL1/L2 指标组
perf stat -M TopdownL1 -a -- sleep 10
perf stat -M TopdownL2 -a -- sleep 10
```

输出示例（Level 1）：

``` 
 retiring   bad speculation   frontend bound   backend bound
   35.2%        4.1%             12.3%           48.4%
```

四项相加为 100%：

$$ \\text{Retiring}+\\text{Bad Spec}+\\text{Frontend
Bound}+\\text{Backend Bound}=100% $$

其中各项是**流水线发射槽位**的占比（每个周期有固定数量的发射槽位，如 4 或 6 个）。解读：

  - **Retiring 越高越好**，但很高（\>70%）也说明已接近 IPC 上限，只能靠更少的指令或向量化提升；
  - **Backend Bound 最大**（如上例 48%）→ 往下看是 **Memory Bound** 还是 **Core
    Bound**；
  - **Frontend Bound / Bad Speculation** 较高才需要对应处理。

注意：

  - 硬件计数器数量有限，TMA 需要的事件较多，**不同层级可能需要多次运行或多路复用**；
  - Intel 较新的核（Ice Lake 之后）有专门的 **TopDown 度量寄存器（PERF\_METRICS）**，Level 1
    / Level 2 可一次读出，开销小；
  - 不同 CPU 型号公式不同，所以需要匹配版本的工具。

## toplev（pmu-tools）

``` bash
git clone https://github.com/andikleen/pmu-tools.git && cd pmu-tools

# Level 1：四大类
./toplev.py -l1 --no-desc -- ./app
# Level 2：展开到第二层
./toplev.py -l2 --no-desc -- ./app
# Level 3 与更深：开销更大，需要多次运行/复用
./toplev.py -l3 -- ./app
# 只显示超过阈值的瓶颈
./toplev.py -l3 --no-desc -- ./app
# 对已运行的进程/整机采样
./toplev.py -l2 -a --no-desc -- sleep 30
# 指定核、输出 CSV
./toplev.py -l2 -C0 --csv out.csv -- ./app
# 把瓶颈归因到具体代码位置（需要 PEBS）
./toplev.py -l3 --show-sample -- ./app
```

输出示例：

    BE             Backend_Bound:                      48.4 % Slots
    BE/Mem         Backend_Bound.Memory_Bound:         37.8 % Slots <==
    BE/Core        Backend_Bound.Core_Bound:           10.6 % Slots
    FE             Frontend_Bound:                     12.3 % Slots

`<==` 标出的是**被判定为主要瓶颈**的节点。

| 特性        | `perf stat --topdown` | `toplev`                       |
| --------- | --------------------- | ------------------------------ |
| 层次        | 主要 L1（新版可到 L2）        | **L1–L6**，一直展开到具体事件            |
| 安装        | perf 自带               | 需要下载 pmu-tools，需要 Python       |
| 微架构支持     | 取决于 perf 版本           | 针对各代 Intel 核都有模型，更新较快          |
| 多路复用/多次运行 | 自动                    | 可自动多次运行（`--run-sample`）、控制复用   |
| 归因到代码     | 无                     | `--show-sample` 给出采样命令与热点位置    |
| 说明文字      | 无                     | 对每个节点给出解释与优化建议（去掉 `--no-desc`） |

表中三列：「特性」，两个工具各自情况。

## 工作流程

1.  `perf stat --topdown` 或 `toplev -l1` 快速看四大类；
2.  对占比最大的类，用 `toplev -l2/-l3` 展开，沿 `<==` 向下；
3.  到达叶子（如 `DRAM_Bound`、`Branch_Mispredicts`）后，对应到具体优化：
      - Memory Bound → 数据布局、局部性、预取，见《[Mem
        Locality](/0110_Mem_Locality)》；
      - Branch Mispredicts →
        无分支化，见《[Branchless](/0120_OPT_Branch_Branchless)》；
      - Front-End → 代码布局与 PGO，见《[PGO](/0082_OPT_Compiler_PGO)》；
      - Core Bound →
        向量化、减少依赖链，见《[向量化报告](/0131_Loop_Vectorization_Report)》；
4.  用 `--show-sample` 或 VTune
    定位到源码行，见《[符号与源码关联](/0105_Tools_Vtune_Source)》；
5.  改动后重新测量，对比基线，见《[基线](/0084_OPT_Method_Baseline)》。

## 注意

  - 测量对象应是**稳态运行**阶段，排除初始化；
  - **绑核/固定频率**能减少波动；
  - 虚拟机里可能**不能访问需要的计数器**（需要宿主开放 PMU 虚拟化）；
  - TMA 只分析**在 CPU 上**的时间，等待 I/O 与锁的问题要用 off-CPU 分析，见《[off-CPU
    分析](/0100_Tools_Linux_OffCPU)》；
  - AMD、ARM 有各自的 top-down 方法，指标与事件不同。

## 小结

  - `perf stat --topdown`：**零安装的 L1/L2 快速视图**；
  - `toplev`：**多层展开、给出解释、归因到代码**；
  - 流程：**L1 → 展开最大项 → 叶子瓶颈 → 对应优化 → 复测**；
  - 注意计数器复用、虚拟机限制与稳态测量。

## Reference

  - [andikleen/pmu-tools](https://github.com/andikleen/pmu-tools)
  - [Intel VTune Profiler Performance Analysis
    Cookbook](https://www.intel.com/content/www/us/en/docs/vtune-profiler/cookbook/current/overview.html)
