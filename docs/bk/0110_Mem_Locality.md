-----

| Title     | Mem Locality                                       |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:16:09Z`                             |
| Updated @ | `2026-11-30T10:16:09Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/110) |

-----

# Mem Locality

现代处理器的**计算速度远快于内存**：一次 DRAM 访问可能相当于上百个周期，期间 CPU
能完成成百上千条指令。因此**很多程序的性能不取决于"算多少"，而取决于"搬多少数据、数据放在哪"**。本文把三条最基本的内存优化原则放在一起：**最小化数据移动、时间局部性与空间局部性、工作集与
Cache 容量**。它们是[内存优化](/0037_Mem)的总纲，也是后续数据布局、循环分块等手段的出发点。

## 存储层次

``` mermaid
flowchart LR
    R["寄存器<br/>~0.3 ns"] --> L1["L1 Cache<br/>~1 ns<br/>32–48 KB"] --> L2["L2 Cache<br/>~4 ns<br/>1–2 MB"] --> L3["L3 Cache<br/>~15–40 ns<br/>数十 MB 共享"] --> DRAM["主存 DRAM<br/>~80–100 ns<br/>GB 级"] --> SSD["SSD / 磁盘<br/>μs ~ ms"]
```

图中：从左到右**容量越来越大，速度越来越慢**；数据量级与延迟数值是典型量级（因 CPU
而异），详见硬件系列《[内存带宽与延迟](https://junxnone.github.io/xwiki/#/0373_Hardware_Memory_Bandwidth)》《[缓存层次](https://junxnone.github.io/xwiki/#/0368_Hardware_CPU_Cache_Hierarchy)》。程序的目标是让**绝大多数访问命中靠左的高速层**。

## 原则一：最小化数据移动

**数据移动的代价常常大于计算的代价**：做一次浮点乘加只需约 1 个周期、数皮焦耳能量，而从 DRAM 读一个字要几十到上百倍的时间与能量。

| 手段            | 说明                                                                          |
| ------------- | --------------------------------------------------------------------------- |
| **减少访存次数**    | 把中间结果保存在寄存器；融合相邻循环，避免写出再读入，见《[循环合并](/0063_Loop_Fusion)》                     |
| **减少数据体积**    | 使用更小的数据类型（FP16/INT8），去掉无用字段，见《[紧凑数据类型](/0113_Mem_Layout_CompactTypes)》      |
| **重计算代替存储**   | 有时重新计算比保存再读取更便宜（如激活重计算）                                                     |
| **一次读入，充分使用** | 每读一块数据，尽量完成所有相关计算，提高**算术强度**，见《[Roofline 分析](/0107_Tools_Advisor_Roofline)》 |
| **避免不必要的拷贝**  | 传引用/视图，零拷贝，原地操作                                                             |

表中两列：「手段」，「说明」。

## 原则二：局部性

程序访问内存有两种"局部性"，缓存正是依赖它们工作：

  - **时间局部性（Temporal Locality）**：**刚被访问过的数据，很快会再次被访问** → 缓存保留最近用过的数据；
  - **空间局部性（Spatial Locality）**：**访问某个地址后，附近的地址很可能被访问** → 缓存以 **Cache
    Line（通常 64 字节）** 为单位搬运，见《[Memory Cacheline](/0036_Mem_CacheLine)》。

<!-- end list -->

``` cpp
// 空间局部性好：按行连续访问（行主序）
for (int i = 0; i < N; ++i)
  for (int j = 0; j < N; ++j) sum += a[i][j];

// 空间局部性差：按列跨步访问，每次访问都落在不同 Cache Line
for (int j = 0; j < N; ++j)
  for (int i = 0; i < N; ++i) sum += a[i][j];
```

后者每次访问间隔 $N \\times 4$ 字节，每个 Cache Line 只用到一个元素，**有效带宽仅为前者的
1/16（64B/4B）**。改善方法：循环交换，见《[Loop
Interchange](/0124_Loop_Interchange)》；或分块，见《[Loop
Tiling](/0125_Loop_Tiling)》。

| 局部性    | 好的例子                     | 差的例子                       |
| ------ | ------------------------ | -------------------------- |
| **时间** | 循环内反复使用同一个小数组；分块后在块内多次复用 | 流式扫描一次就丢；两次使用之间相隔太多其他数据    |
| **空间** | 顺序遍历数组、SoA 布局、结构体字段紧凑    | 链表/树的指针追逐、按列访问行主序数组、随机访问大表 |

表中三列：「局部性」，「好的例子」，「差的例子」。

## 原则三：工作集与 Cache 容量

**工作集（Working Set）**：程序在某段时间内**反复访问的数据总量**。它与缓存容量的关系决定性能：

$$ \\text{命中层级} = \\begin{cases} \\text{L1} & W \\le C\_{L1} \\
\\text{L2} & C\_{L1} \< W \\le C\_{L2} \\ \\text{L3} & C\_{L2} \< W \\le
C\_{L3} \\ \\text{DRAM} & W \> C\_{L3} \\end{cases} $$

其中：

  - $W$：工作集大小；
  - $C\_{L1}, C\_{L2}, C\_{L3}$：各级缓存容量（可用 `lscpu` 查看，注意 L2 常为每核私有、L3
    为多核共享，共享缓存里每个线程能用的只是份额）。

性能随工作集大小变化会出现**台阶**：每当 $W$
超过一级缓存容量，延迟/带宽就骤降一级。用微基准扫描数组大小就能画出这条曲线，见《[Microbenchmark
陷阱](/0095_OPT_Bench_Pitfalls)》。

### 让工作集适配缓存

1.  **分块（Tiling）**：把大问题切成能放进 L1/L2 的小块，块内复用，见《[Loop
    Tiling](/0125_Loop_Tiling)》；
2.  **减小数据体积**：更小的类型、去除冗余；
3.  **缩短复用距离**：让对同一数据的两次访问之间间隔尽量少的其他数据（"复用距离"短）；
4.  **多线程时关注共享缓存**：所有线程的工作集总和不应超过共享 L3；
5.  **预留余量**：不要把工作集恰好设成缓存容量（组相联冲突、其他数据竞争），常取 50%–70%。

## 如何测量局部性

``` bash
perf stat -e L1-dcache-loads,L1-dcache-load-misses,LLC-loads,LLC-load-misses ./app
perf stat -e cycles,instructions ./app            # IPC 低可能是访存受限
```

  - **缓存缺失率**升高、**IPC 偏低**，提示访存受限；
  - VTune **Memory Access** 分析能定位到具体数据对象与代码行，见《[Vtune Memory
    Access](/0059_Tools_Vtune_AT_MA)》；
  - Cachegrind 可以逐行模拟缺失，见《[valgrind cachegrind](/0102_Tools_Valgrind)》；
  - 缺失的分类（强制、容量、冲突）见《[Memory Cacheline](/0036_Mem_CacheLine)》。

## 小结

  - 内存优化的三条总纲：**少搬数据、保持局部性、让工作集适配缓存**；
  - **空间局部性**靠连续访问与紧凑布局，**时间局部性**靠复用与分块；
  - 工作集超过某级缓存时性能出现**台阶**；
  - 具体手段见《[AoS 与
    SoA](/0111_Mem_Layout_AoSSoA)》《[冷热数据分离](/0112_Mem_Layout_HotCold)》《[Loop
    Tiling](/0125_Loop_Tiling)》《[Non-temporal
    Store](/0114_Mem_NonTemporal)》。

## Reference

  - Ulrich Drepper, [What Every Programmer Should Know About
    Memory](https://www.akkadia.org/drepper/cpumemory.pdf)
  - [内存优化](/0037_Mem)
