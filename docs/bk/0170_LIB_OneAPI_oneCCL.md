-----

| Title     | LIB OneAPI oneCCL                                  |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:44:01Z`                             |
| Updated @ | `2026-11-30T10:44:01Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/170) |

-----

# oneCCL

**oneCCL（oneAPI Collective Communications Library）** 是 Intel
的**集合通信库**，面向**分布式深度学习训练/推理**：提供
**AllReduce、AllGather、ReduceScatter、Broadcast、Reduce、AllToAll**
等集合操作，支持 **CPU 与 GPU（SYCL/Level Zero）**、多节点（MPI/OFI/PMIx
启动，网络用 libfabric：InfiniBand、RoCE、以太网、Intel 高速互连）。它的角色类似
NVIDIA 的 **NCCL**、AMD 的 **RCCL**；PyTorch 通过
**`oneccl_bindings_for_pytorch`**（`ccl` 后端）使用它，Horovod
也支持。背景见《[点对点通信](/0161_PARA_OpenMPI_PointToPoint)》《[MPI
+ OpenMP 混合](/0162_PARA_OpenMPI_Hybrid)》。

## 集合通信操作

``` mermaid
flowchart LR
    subgraph AR["AllReduce：所有节点归约后，每个节点都拿到相同结果"]
        a1["节点0: g0"] --> r["Σ g_i"]
        a2["节点1: g1"] --> r
        a3["节点2: g2"] --> r
        r --> o1["节点0: Σ"]
        r --> o2["节点1: Σ"]
        r --> o3["节点2: Σ"]
    end
```

图中：每个节点持有自己的局部数据（如各自计算的梯度 $g\_i$），**AllReduce**
把它们逐元素求和，**所有节点都得到相同的总和**。这是**数据并行训练**中同步梯度的核心操作。

| 操作                 | 含义                                                                      |
| ------------------ | ----------------------------------------------------------------------- |
| **AllReduce**      | 对所有进程的数据做归约（求和/最大…），结果分发给所有进程                                           |
| **Reduce**         | 归约结果只给**一个**根进程                                                         |
| **Broadcast**      | 根进程把数据发给所有进程（如广播初始权重）                                                   |
| **AllGather**      | 每个进程贡献一块，所有进程得到**拼接后的全部数据**（如张量并行、ZeRO 参数收集）                            |
| **ReduceScatter**  | 归约后把结果**分片**给各进程（每个进程得到结果的一段）；**AllReduce = ReduceScatter + AllGather** |
| **AllToAll**       | 每个进程向每个其他进程发送不同数据（如专家并行 MoE、转置）                                         |
| **Send/Recv（点对点）** | 流水并行中的阶段间传递                                                             |

表中两列：「操作」，「含义」。

## AllReduce 的通信量与算法

对 $N$ 个节点、数据总量 $S$ 的 AllReduce，**环形（Ring）算法**每个节点发送并接收的数据量：

$$ V\_{\\text{ring}} = 2,\\frac{N-1}{N},S $$

其中：

  - $S$：参与归约的数据大小（字节），如梯度总大小；
  - $N$：节点（进程）数；
  - 当 $N$ 较大时 $V\\to 2S$，**与节点数几乎无关**，这是环形算法**带宽最优**的原因；
  - 延迟项约为 $2(N-1),\\alpha$（$\\alpha$ 为每步启动延迟），**节点数很多时延迟成为问题**。

常见算法的取舍：

| 算法                                        | 步数（延迟）       | 带宽              | 适合                                     |
| ----------------------------------------- | ------------ | --------------- | -------------------------------------- |
| **Ring**                                  | $2(N-1)$     | **最优**          | **大消息**、带宽受限                           |
| **Recursive Doubling / Halving-Doubling** | $O(\\log N)$ | 好               | **中小消息**、延迟受限                          |
| **Tree / 二叉树/双树**                         | $O(\\log N)$ | 一般（根成为瓶颈，双树可改善） | 小消息                                    |
| **层次化（Hierarchical）**                     | 节点内 + 节点间分层  | 利用节点内高速互连       | 多卡多节点：先节点内（NVLink/Xe Link/共享内存）归约，再节点间 |
| **Direct / Rabenseifner**                 |              |                 | 特定规模                                   |

表中四列：「算法」，「步数（延迟）」，「带宽」，「适合」。oneCCL 内部按**消息大小、节点数、拓扑**自动选择算法（可通过环境变量指定）。

## 使用方式

### 在 PyTorch 中

``` python
import torch, torch.distributed as dist
import oneccl_bindings_for_pytorch          # 注册 'ccl' 后端
dist.init_process_group(backend='ccl')      # 之后与 NCCL 后端用法相同
model = torch.nn.parallel.DistributedDataParallel(model)   # DDP：反向传播中自动 AllReduce 梯度
dist.all_reduce(tensor)                      # 也可以显式调用集合操作
```

``` bash
# 启动（与 mpirun 配合）
export CCL_WORKER_COUNT=4                    # 通信线程数
export CCL_WORKER_AFFINITY=auto              # 通信线程绑核
mpirun -n 8 -ppn 4 python train.py
```

### C++ API（概念）

``` cpp
#include <oneapi/ccl.hpp>
ccl::init();
auto kvs = ...;                              // 通过 KVS（键值存储）交换地址，建立通信子
auto comm = ccl::create_communicator(size, rank, kvs);
ccl::allreduce(send_buf, recv_buf, count, ccl::reduction::sum, comm).wait();
```

## 关键配置

| 环境变量（示例）              | 作用                                                                                |
| --------------------- | --------------------------------------------------------------------------------- |
| `CCL_WORKER_COUNT`    | 每个进程的**异步通信线程**数；多线程可提高大消息带宽                                                      |
| `CCL_WORKER_AFFINITY` | 通信线程绑核（应避开计算线程的核，防止超额订阅，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》）            |
| `CCL_ATL_TRANSPORT`   | 传输层（`mpi`、`ofi`）                                                                  |
| `FI_PROVIDER`         | libfabric 提供者（`verbs`、`psm3`、`tcp`、`shm` 等），决定走哪种网络                               |
| `CCL_ALLREDUCE`       | 指定 AllReduce 算法（如 `ring`、`rabenseifner`、`recursive_doubling`、`direct`、`nreduce`…） |
| `CCL_LOG_LEVEL`       | 日志级别，排查选择了什么后端/算法                                                                 |
| `CCL_ZE_ENABLE` 等     | GPU（Level Zero）相关                                                                 |

表中两列：「环境变量（示例）」，「作用」。具体变量名与取值**随版本变化**，以官方文档为准。

## 性能要点

1.  **计算与通信重叠**：DDP 把梯度分桶，反向传播中某桶就绪即发起
    AllReduce，与后续层的计算重叠，见《[Pipeline](/0146_PARA_Patterns_Pipeline)》的思想；
2.  **通信线程占核**：oneCCL 的通信线程要**独占若干核**，计算线程数相应减少，否则超额订阅；
3.  **梯度分桶大小**（DDP 的 `bucket_cap_mb`）：太小延迟占主导，太大难以重叠；
4.  **拓扑感知**：节点内用共享内存/加速器互连，节点间用网络；进程与网卡/GPU 的亲和（NUMA、PCIe
    距离），见硬件系列《[RDMA](https://junxnone.github.io/xwiki/#/0443_Hardware_Network_RDMA)》《[板级互连](https://junxnone.github.io/xwiki/#/0444_Hardware_Board_Interconnect)》《[GPU
    互连](https://junxnone.github.io/xwiki/#/0421_Hardware_GPU_Interconnect)》；
5.  **网络配置**：InfiniBand/RoCE 的 MTU、PFC/ECN、多网卡绑定对带宽影响大；
6.  **低精度通信**：梯度用 BF16/FP16 通信可减半流量；
7.  **测量**：用 oneCCL 自带的 benchmark（`benchmark`/`allreduce` 测试）、`mpi`
    对比，查看**有效带宽**（算法带宽、总线带宽）与理论线速的差距，参考 **nccl-tests** 的度量方法；
8.  与 NCCL/RCCL 的对应：GPU 间集合通信在 NVIDIA 平台用 NCCL，AMD 用 RCCL，Intel 平台用
    oneCCL，**上层框架接口一致**。

## 小结

  - oneCCL = **Intel
    的集合通信库**（AllReduce/AllGather/ReduceScatter/AllToAll…），用于**分布式训练**，支持
    CPU/GPU 与多种网络；
  - AllReduce 的**环形算法通信量 $2\\frac{N-1}{N}S$**，大消息带宽最优、小消息用递归倍增；
  - 在 PyTorch 中以 `ccl` 后端使用；注意**通信线程绑核、分桶与重叠、拓扑与网络配置**；
  - 对应 NVIDIA 的 NCCL、AMD 的 RCCL。

## Reference

  - [oneCCL GitHub](https://github.com/oneapi-src/oneCCL)
  - [intel/torch-ccl
    (oneccl\_bindings\_for\_pytorch)](https://github.com/intel/torch-ccl)
