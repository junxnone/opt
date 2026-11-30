-----

| Title     | Tools Gprof                                        |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:15:42Z`                             |
| Updated @ | `2026-11-30T10:15:42Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/101) |

-----

# gprof

**gprof** 是 GNU
的经典**函数级剖析器**：编译时插入**调用计数代码**，运行时再用**定时采样**估计各函数的执行时间，最终给出**每个函数的耗时占比和调用关系**。它使用简单、无需额外权限，适合小型程序的快速分析；但**精度和对多线程/共享库的支持有限**，现在更多被
`perf`、VTune 取代。

## 工作原理

``` mermaid
flowchart LR
    A["编译 -pg<br/>每个函数入口插入 mcount 调用"] --> B["运行程序<br/>记录 调用次数 + 调用者→被调者 边<br/>+ 定时采样 PC"]
    B --> C["退出时写 gmon.out"]
    C --> D["gprof app gmon.out<br/>生成报告"]
```

图中：

  - **插桩**：`-pg` 让编译器在每个函数入口插入对 `mcount` 的调用，记录**调用者 →
    被调者**和**调用次数**（精确）；
  - **采样**：运行时用定时器（默认约 100 次/秒）记录**程序计数器（PC）**落在哪个函数，统计**自身耗时（self
    time）**（统计估计）；
  - **合成**：gprof 把采样时间按调用图分配给调用者，得到**累计耗时（cumulative）**。

## 使用

``` bash
g++ -O2 -g -pg main.cpp -o app          # 编译与链接都要加 -pg
./app                                   # 运行，退出时生成 gmon.out
gprof ./app gmon.out > report.txt       # 文本报告
gprof ./app gmon.out | gprof2dot -s | dot -Tpng -o callgraph.png   # 调用图
```

## 报告解读

### Flat profile（平铺视图）

``` 
  %   cumulative   self              self     total
 time   seconds   seconds    calls  ms/call  ms/call  name
 62.5      1.25     1.25   100000     0.01     0.01  compute
 25.0      1.75     0.50     1000     0.50     1.30  process
```

| 列                    | 含义                  |
| -------------------- | ------------------- |
| `% time`             | 该函数**自身**耗时占总时间的百分比 |
| `cumulative seconds` | 从上到下的累计秒数           |
| `self seconds`       | 函数自身耗时（不含被调用者）      |
| `calls`              | 调用次数（精确值，来自插桩）      |
| `self ms/call`       | 平均每次调用自身耗时          |
| `total ms/call`      | 平均每次调用含被调者的总耗时      |

表中两列：「列」，「含义」。

### Call graph（调用图）

显示每个函数的**调用者与被调者**，以及时间如何分配，用来判断"某个函数慢是因为自己慢，还是它调用的子函数慢"。

## 局限

| 局限          | 说明                                                               |
| ----------- | ---------------------------------------------------------------- |
| **采样精度低**   | 默认 100 Hz，运行时间短的程序样本太少，统计不可靠                                     |
| **插桩开销**    | `mcount` 增加调用开销，会扰动小函数的耗时、抑制内联                                   |
| **不支持共享库**  | 只分析主程序中编译了 `-pg` 的代码，库内部的耗时被归入调用它的函数                             |
| **多线程不友好**  | 每线程不独立统计，计时只对主线程准确（需要 `LD_PRELOAD` 补丁或其他工具）                      |
| **看不到阻塞时间** | 采样基于 CPU 时间，I/O/锁等待不计入，见《[off-CPU 分析](/0100_Tools_Linux_OffCPU)》 |
| **调用图分配假设** | 假设同一函数每次调用耗时相同，**调用者归因可能失真**                                     |
| **内联函数**    | 被内联的函数不会单独出现                                                     |

表中两列：「局限」，「说明」。

## 与其他工具的选择

| 工具                                | 机制        | 特点                                                                                                                                         |
| --------------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **gprof**                         | 插桩 + 采样   | 简单、调用次数精确；开销与精度局限                                                                                                                          |
| **perf record**                   | 硬件/软件事件采样 | 无需重编译，低开销，覆盖内核与库，见《[采样与追踪的区别](/0087_OPT_Method_SamplingTracing)》《[PMU 与 perf](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)》 |
| **VTune**                         | 采样 + 微架构  | 功能最全，见《[VTune](/0006_Tools_Vtune)》                                                                                                         |
| **valgrind callgrind/cachegrind** | 指令级模拟     | 精确计数，但慢 20–50 倍，见《[valgrind cachegrind](/0102_Tools_Valgrind)》                                                                             |

表中三列：「工具」，「机制」，「特点」。

## 小结

  - gprof = **`-pg` 插桩调用计数 + 采样耗时**，输出 **flat profile 与调用图**；
  - 优点：简单、调用次数精确；缺点：**精度低、不支持共享库与多线程、有插桩开销**；
  - 适合学习或小程序，**生产与复杂程序请用 perf / VTune**。

## Reference

  - [GNU gprof Manual](https://sourceware.org/binutils/docs/gprof/)
  - Graham, Kessler & McKusick, *gprof: a Call Graph Execution
    Profiler*, 1982
