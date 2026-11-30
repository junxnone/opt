-----

| Title     | Mem Layout HotCold                                 |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:20:36Z`                             |
| Updated @ | `2026-11-30T10:20:36Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/112) |

-----

# 冷热数据分离

一个结构体里的字段，**访问频率往往差别巨大**：有的字段每次循环都要读（热字段），有的只在出错、初始化、调试时才用（冷字段）。如果把它们放在一起，**冷字段会挤占宝贵的
Cache Line 与缓存容量**，让热数据的有效缓存量变小。**冷热数据分离（Hot/Cold Splitting）**
就是把热字段与冷字段拆开存放，让缓存里装的尽量都是热数据。这是《[AoS 与
SoA](/0111_Mem_Layout_AoSSoA)》思想的延伸，原理见《[Mem
Locality](/0110_Mem_Locality)》。

## 问题示例

``` cpp
struct Order {
    int64_t id;            // 热：每次查找都比较
    double  price;         // 热
    int32_t quantity;      // 热
    char    note[200];     // 冷：只在展示时使用
    char    customer[64];  // 冷
    time_t  created_at;    // 冷
};
std::vector<Order> orders;   // 一个 Order 约 300 字节
```

按价格遍历所有订单（只需要 `price`）：

``` mermaid
flowchart LR
    subgraph M["内存中的 Order 数组"]
        o1["Order 0<br/>id|price|qty|note…|customer…|time"] --> o2["Order 1<br/>id|price|qty|note…|customer…|time"]
    end
    M --> C["每个 Order 约 300 B，跨 5 条 Cache Line<br/>遍历时只用到其中 8 B 的 price"]
```

图中：

  - 每个对象约 300 字节，横跨约 5 条 Cache Line，而遍历只用到 `price` 的 8 字节；
  - **有用数据占比约 8/300 ≈ 2.7%**，其余 97% 的数据搬运都是浪费，缓存容量也被无用字段占满。

## 解决办法

### 方法一：拆成热/冷两个结构

``` cpp
struct OrderHot  { int64_t id; double price; int32_t quantity; uint32_t cold_idx; };  // 24 B
struct OrderCold { char note[200]; char customer[64]; time_t created_at; };

std::vector<OrderHot>  hot;     // 遍历价格只扫热数组：每条 Cache Line 容纳约 2.6 个
std::vector<OrderCold> cold;    // 需要时通过 cold_idx 间接访问
```

  - 热结构变得很小，**一次缓存读入更多个对象**；
  - 通过**索引或指针**连到冷数据，冷数据只在需要时才访问；
  - 热结构尽量**固定大小且对齐**，例如凑成 32 字节或 64
    字节整数倍，见硬件系列《[数据对齐](https://junxnone.github.io/xwiki/#/0429_Hardware_Data_Alignment)》。

### 方法二：SoA 化热字段

进一步把热字段拆成各自的数组（`price[]`、`quantity[]`），适合**只扫描单个字段**的场景，见《[AoS 与
SoA](/0111_Mem_Layout_AoSSoA)》。

### 方法三：同一结构内按热度重排字段

没法拆分时，至少把**一起使用的热字段放在同一条 Cache Line（结构体开头）**，冷字段放后面：

``` cpp
struct alignas(64) Node {
    // —— 第一条 Cache Line：热字段 ——
    Node* next; int key; int value;
    // —— 之后：冷字段 ——
    char debug_name[64];
};
```

C++ 中字段的声明顺序决定内存顺序（受对齐规则影响），见《[Memory Cacheline](/0036_Mem_CacheLine)》。

### 方法四：函数/代码的冷热分离

同样的思想适用于**代码**：把错误处理、日志等**冷路径**移出热函数（如放到 `noinline` 的函数、`[[unlikely]]`
分支里），**减小热函数的体积**，改善指令缓存利用率，见《[Front-End
Bound](/0090_OPT_TMA_FrontEnd)》《[likely 与
unlikely](/0121_OPT_Branch_LikelyUnlikely)》。

## 如何确定哪些字段是热的

| 方法                  | 说明                                                                                         |
| ------------------- | ------------------------------------------------------------------------------------------ |
| **代码审查**            | 梳理热循环里访问了哪些字段                                                                              |
| **访问计数/采样**         | 对每个字段加计数，或用 VTune Memory Access 看数据对象的缺失，见《[Vtune Memory Access](/0059_Tools_Vtune_AT_MA)》 |
| **perf mem / PEBS** | 采样内存访问地址，按偏移统计，找出热偏移                                                                       |
| **结构布局检查工具**        | `pahole -C Order a.out` 显示每个结构的字段偏移、空洞与 Cache Line 边界                                      |
| **基准对比**            | 拆分前后比较遍历的耗时与缓存缺失                                                                           |

表中两列：「方法」，「说明」。

## 收益与代价

| 收益               | 代价                                  |
| ---------------- | ----------------------------------- |
| 热遍历带宽需求下降，缓存缺失减少 | 访问冷数据多一次间接访问                        |
| 热数据更密集，缓存可容纳更多对象 | 代码复杂度提高，对象被拆成多部分，维护一致性（生命周期、同步删除）更难 |
| 更容易向量化           | 结构体语义不再直观                           |

表中两列：「收益」，「代价」。**只对确实是热点、且字段热度差异大的结构做拆分**；对小结构体或访问模式均匀的数据，拆分得不偿失。

## 小结

  - **冷字段会稀释热数据的缓存利用率**，把热字段与冷字段分开存放；
  - 方法：**拆成热/冷结构、SoA、结构内重排、冷热代码分离**；
  - 用 `pahole`、perf、VTune **找出热字段**；
  - 权衡**间接访问与复杂度**，只对热点结构动手。

## Reference

  - [pahole
    (dwarves)](https://git.kernel.org/pub/scm/devel/pahole/pahole.git/)
  - Mike Acton, *Data-Oriented Design and C++*, CppCon 2014
