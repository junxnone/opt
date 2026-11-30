-----

| Title     | PARA OpenMP Schedule                               |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:34:36Z`                             |
| Updated @ | `2026-11-30T10:34:36Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/152) |

-----

# schedule 调度策略

OpenMP 的 `parallel for` 要把**循环的迭代分配给线程**。`schedule`
子句决定**怎么分**：一次分多少、静态预分配还是运行时动态领取。选对调度策略，是解决**负载不均衡**最直接的手段；选错则要么线程空等，要么调度开销过大。基础指令见《[OpenMP
Directives](/0020_PARA_OpenMP_Directives)》，负载均衡见《[负载均衡](/0160_PARA_Sync_LoadBalance)》。

## 语法

``` cpp
#pragma omp parallel for schedule(kind[, chunk_size])
for (int i = 0; i < n; ++i) work(i);
```

`kind`：`static`、`dynamic`、`guided`、`auto`、`runtime`；`chunk_size`
是一次分配的连续迭代数。

## 各种策略

``` mermaid
flowchart TB
    subgraph S["static：编译/启动时按轮询预先分好"]
        s1["线程0: 迭代 0-3, 16-19 …"]
        s2["线程1: 迭代 4-7, 20-23 …"]
    end
    subgraph D["dynamic：线程做完一块，再从队列领下一块"]
        d1["空闲线程 → 领取下一个 chunk"]
    end
    subgraph G["guided：块大小从大到小递减"]
        g1["先分大块，越到后面块越小"]
    end
```

图中：`static` 预先分配，开销最小；`dynamic` 运行时领取，适应不均衡；`guided` 前大后小，兼顾开销与均衡。

| 策略                     | 分配方式                                                | 调度开销                      | 适合                                                   |
| ---------------------- | --------------------------------------------------- | ------------------------- | ---------------------------------------------------- |
| **`static`**（不给 chunk） | 迭代均分成**每线程一大块连续区间**                                 | **最低**                    | 每次迭代耗时**相近**；**局部性好**（每线程访问连续区域），NUMA first-touch 匹配 |
| **`static, c`**        | 按 chunk 大小**轮询（round-robin）** 分给线程                  | 低                         | 耗时有**规律性**变化（如三角形循环）；需要交错访问时                         |
| **`dynamic, c`**       | 每个线程**完成后**从共享队列领取下一个 chunk                         | **较高**（每个 chunk 一次原子操作/锁） | 迭代耗时**差异大且不可预测**（稀疏、不规则）                             |
| **`guided, c`**        | 类似 dynamic，但**块大小逐渐变小**（初始约 $n/p$，每次约剩余/$p$，最小 $c$） | 中                         | 耗时不均但希望减少调度次数                                        |
| **`auto`**             | 由编译器/运行时选择                                          | —                         | 想让实现决定（效果不可控）                                        |
| **`runtime`**          | 由环境变量 `OMP_SCHEDULE` 在运行时指定                         | —                         | **调优实验**：不重新编译就能试不同策略                                |

表中四列：「策略」，「分配方式」，「调度开销」，「适合」。

### guided 的块大小

$$ c\_k = \\max\\left(c\_{\\min},\\ \\left\\lceil \\frac{R\_k}{p}
\\right\\rceil\\right) $$

其中：

  - $c\_k$：第 $k$ 次领取的块大小；
  - $R\_k$：此刻剩余的迭代数；
  - $p$：线程数；
  - $c\_{\\min}$：`schedule(guided, c)` 指定的最小块（默认 1）。

开始时块大（调度次数少），接近结束时块小（便于均衡收尾）。

## 如何选择

``` mermaid
flowchart TB
    Q1{"各次迭代耗时相近？"} -->|是| ST["static（默认首选，开销最小、局部性好）"]
    Q1 -->|否| Q2{"耗时有规律（如随 i 递增）？"}
    Q2 -->|是| SC["static, 小 chunk（轮询交错）"]
    Q2 -->|否：不可预测| Q3{"每次迭代工作量大于调度开销？"}
    Q3 -->|是| DY["dynamic（chunk 取使单块耗时 ≥ 几十 μs）"]
    Q3 -->|否| GU["guided 或 dynamic 加大 chunk"]
```

图中：**先考虑 static**；耗时有规律用小 chunk 轮询；**不可预测才用 dynamic/guided**，并让 chunk
大到足以摊薄调度开销。

## 例子

### 三角形循环：static 不均衡

``` cpp
// 内层循环长度随 i 增长：i 越大任务越重
#pragma omp parallel for schedule(static)         // 差：最后一个线程拿到最重的一段
for (int i = 0; i < n; ++i)
    for (int j = 0; j <= i; ++j) work(i, j);

#pragma omp parallel for schedule(static, 1)      // 好：轮询交错，轻重搭配
#pragma omp parallel for schedule(dynamic, 16)    // 或动态领取
```

### 不规则：dynamic 的 chunk 大小

``` cpp
#pragma omp parallel for schedule(dynamic, 64)    // chunk=64：每次领 64 个迭代，摊薄原子操作开销
for (int i = 0; i < n; ++i) process(items[i]);    // 每个 item 处理时间差异很大
```

  - chunk 太小：调度开销大，且相邻迭代分散给不同线程，**局部性差、伪共享**；
  - chunk 太大：收尾时不均衡（最后一个大块拖尾）；
  - 经验：让**每个 chunk 耗时约 10–100 μs 以上**，且 chunk 数 ≫ 线程数（如 10×）。

## 调度对局部性的影响

| 方面    | static                                                                   | dynamic                                                                   |
| ----- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| 数据局部性 | 每个线程总是处理相同区域，多次并行循环之间**缓存复用好**（同一数据留在同一核）                                | 每次执行分配不同，数据可能在不同核之间迁移，缓存复用差                                               |
| NUMA  | 配合 first-touch：初始化与计算用同一个 `static` 划分，数据落在本地节点，见《[NUMA](/0072_Mem_NUMA)》 | 可能频繁访问远端内存                                                                |
| 伪共享   | 区间边界处少数                                                                  | chunk 小时相邻 chunk 由不同线程写，伪共享风险高，见《[Memory Cacheline](/0036_Mem_CacheLine)》 |

表中三列：「方面」，「static」，「dynamic」。所以**在均衡可以接受时，static 往往整体更快**。

## 用 runtime 做调优

``` bash
export OMP_SCHEDULE="dynamic,32"
OMP_NUM_THREADS=16 ./app          # 无需重新编译，试不同策略
for s in "static" "static,1" "dynamic,16" "dynamic,64" "guided"; do OMP_SCHEDULE=$s ./app; done
```

代码中使用
`schedule(runtime)`。找到最优后再写死。注意**多次测量取中位数**，见《[方差与统计显著性](/0093_OPT_Bench_Statistics)》。

## 其他相关

  - **`nowait`**：循环结束隐含的屏障可以用 `nowait` 去掉，让先完成的线程继续做后面的事；
  - **任务（task）** 比 `parallel for` + `dynamic` 更适合不规则、递归的工作，见《[OpenMP
    Task](/0019_PARA_OpenMP_Task)》；
  - **`collapse(n)`**：合并嵌套循环的迭代空间，增加可分配的迭代数，改善均衡；
  - 线程数与超额订阅见《[超额订阅](/0151_PARA_Thread_Oversubscription)》。

## 小结

  - `schedule`
    决定**迭代如何分给线程**：`static`（开销低、局部性好）、`dynamic`（适应不均衡）、`guided`（前大后小）、`runtime`（调优）；
  - **默认首选 static**，耗时不均再用小 chunk static 或 dynamic；
  - chunk 要**大到摊薄调度开销**，**小到能均衡**；
  - 用 `OMP_SCHEDULE` 与 VTune Threading 实测选择。

## Reference

  - [OpenMP Specification: schedule
    clause](https://www.openmp.org/specifications/)
  - Mattson & He & Koniges, *The OpenMP Common Core*
