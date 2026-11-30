-----

| Title     | PARA TBB FlowGraph                                 |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:39:48Z`                             |
| Updated @ | `2026-11-30T10:39:48Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/155) |

-----

# Flow Graph

**TBB Flow Graph（`tbb::flow::graph`）**
让你用**节点和边**描述一个**数据流/依赖图**：节点是计算（函数、聚合、分支、缓冲…），边是数据（消息）传递路径；数据一到达，对应节点就**自动调度执行**，多个独立的节点**并发运行**。它适合**流式处理**、**事件驱动**、**依赖复杂的任务图**，补充了
`parallel_for`（规则数据并行）和 `parallel_pipeline`（线性流水线）无法表达的结构。TBB
总览见《[oneTBB](/0166_LIB_OneAPI_oneTBB)》。

## 基本概念

``` mermaid
flowchart LR
    S["source_node / input_node<br/>产生消息"] --> F["function_node<br/>处理消息 (可并行)"]
    F --> B["broadcast_node<br/>广播给多个后继"]
    B --> A["function_node A"]
    B --> C["function_node B"]
    A --> J["join_node<br/>汇合多个输入"]
    C --> J
    J --> O["function_node<br/>输出结果"]
```

图中：

  - 节点之间用 **`make_edge`** 连接，消息沿边传递；
  - 一个节点收到消息后，**图调度器（基于 TBB 任务）** 在线程池里执行它的函数；
  - **多个节点、同一个节点的多条消息**都可以并发处理（受并发限制）。

### 常用节点类型

| 节点                                                                      | 作用                                                                |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `input_node` / `source_node`                                            | 生成消息（如读取数据）；`input_node` 是新版 API                                  |
| `function_node<In, Out>`                                                | 对每个输入消息执行一个函数，输出结果；可设**并发度**（`unlimited`/`serial`/具体数）            |
| `continue_node`                                                         | **不带数据**，当所有前驱都"完成"后触发，用于表达**纯依赖**（任务 DAG）                        |
| `broadcast_node`                                                        | 把收到的消息**复制给所有后继**                                                 |
| `queue_node` / `priority_queue_node` / `sequencer_node` / `buffer_node` | **缓冲**消息，可按先进先出/优先级/序号重排                                          |
| `join_node`                                                             | **把多个输入端口的消息配对成元组**后输出（`reserving`、`queueing`、`key_matching` 等策略） |
| `split_node`                                                            | 把元组拆成多个输出端口                                                       |
| `limiter_node`                                                          | **限制在途消息数**，实现反压与资源控制                                             |
| `multifunction_node`                                                    | 一个输入，**多个输出端口**，函数可选择往哪个端口发送（条件路由）                                |
| `indexer_node`                                                          | 合并多个类型的输入为带标签的联合体                                                 |
| `overwrite_node` / `write_once_node`                                    | 保存最近一个值                                                           |
| `async_node`                                                            | 与**外部异步事件/设备**（GPU、网络回调）对接                                        |

表中两列：「节点」，「作用」。

## 示例：简单的流图

``` cpp
#include <oneapi/tbb.h>
using namespace tbb::flow;

int main() {
    graph g;

    function_node<int, int> square(g, unlimited, [](int x) { return x * x; });          // 并行处理
    function_node<int, int> offset(g, unlimited, [](int x) { return x + 1; });
    function_node<int> print(g, serial, [](int x) { std::cout << x << "\n"; return continue_msg(); }); // 串行输出
    // function_node<int> 是 function_node<int, continue_msg> 的简写

    make_edge(square, offset);
    make_edge(offset, print);

    for (int i = 0; i < 10; ++i) square.try_put(i);     // 向图中放入消息
    g.wait_for_all();                                    // 等待图中所有消息处理完
}
```

要点：

  - `unlimited` 允许同一节点**同时处理多个消息**（需要函数线程安全）；`serial` 一次只处理一个；
  - `try_put` 给节点投递消息，`wait_for_all()` 等待图空闲；
  - 节点函数里**不要阻塞等待其他节点**。

## 示例：纯依赖（continue\_node 构成任务 DAG）

``` cpp
graph g;
broadcast_node<continue_msg> start(g);
continue_node<continue_msg> A(g, [](const continue_msg&) { taskA(); return continue_msg(); });
continue_node<continue_msg> B(g, [](const continue_msg&) { taskB(); return continue_msg(); });
continue_node<continue_msg> C(g, [](const continue_msg&) { taskC(); return continue_msg(); });  // 依赖 A 和 B
make_edge(start, A); make_edge(start, B);
make_edge(A, C);     make_edge(B, C);       // C 在 A、B 都完成后执行
start.try_put(continue_msg());
g.wait_for_all();
```

这就是一个**任务依赖图（DAG）**：A、B 并行，C 等待二者，见《[Work 与
Span](/0089_OPT_Model_WorkSpan)》。

## 何时用 Flow Graph

| 情形                                                                                   | 工具                                                                               |
| ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| 对同一数组做同一计算                                                                           | `parallel_for`，见《[parallel\_for 与 parallel\_reduce](/0154_PARA_TBB_ParallelFor)》 |
| **线性**的多阶段流水线                                                                        | `parallel_pipeline`，见《[Pipeline](/0146_PARA_Patterns_Pipeline)》                  |
| **有分支、汇合、多输入多输出**的数据流；**依赖复杂的任务图**；需要**事件驱动**、**限流/反压**、**优先级/排序**；与**异步设备（GPU）** 交互 | **Flow Graph**                                                                   |
| 递归分治                                                                                 | `parallel_invoke` / `task_group`，见《[Fork-Join](/0147_PARA_Patterns_ForkJoin)》    |

表中两列：「情形」，「工具」。

## 设计与性能要点

1.  **节点粒度**：每个消息的处理应足够大（约 ≥ 几 μs 到几十
    μs，通常要大于图调度开销），否则调度开销占比过高；可以在节点内**处理一批数据**；
2.  **并发度**：纯函数式（无状态）节点设为 `unlimited`；有状态的节点设为 `serial` 或自行加锁；
3.  **反压**：用 **`limiter_node`** 限制在途消息数，避免源端过快导致**缓冲无限增长**、内存暴涨；
4.  **保序**：并行节点输出乱序，需要有序时用 `sequencer_node`（带序号）；
5.  **消息复制**：消息按值传递，**大对象用指针/`shared_ptr`**，避免拷贝；
6.  **`join_node`
    策略**：`reserving`（先预留各端口输入再原子取走，避免死锁与消息堆积）、`queueing`（排队配对）、`key_matching`（按键匹配）；
7.  **优先级与亲和性**：`function_node` 可以设置优先级；任务亲和
    `tbb::flow::node_priority_t`；
8.  **调试困难**：图执行是异步的，推荐用 **Flow Graph Analyzer（Intel）**
    或在节点内加日志追踪，查看并发度与等待；
9.  **线程数**：由 TBB
    的全局线程池提供，与其他库叠加要限制，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》。

## 小结

  - Flow Graph 用**节点 + 边**描述数据流/依赖图，消息到达即触发执行，独立节点并发运行；
  - 节点：**function、continue、broadcast、join/split、缓冲、limiter、multifunction、async**；
  - 适合**分支/汇合、复杂依赖、事件驱动、异步设备**；线性流水线用 `parallel_pipeline`，规则数据并行用
    `parallel_for`；
  - 注意**粒度、并发度、反压、保序**。

## Reference

  - [oneTBB 文档: Flow Graph](https://oneapi-src.github.io/oneTBB/)
