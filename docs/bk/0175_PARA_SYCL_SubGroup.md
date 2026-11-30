-----

| Title     | PARA SYCL SubGroup                                 |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:48:45Z`                             |
| Updated @ | `2026-11-30T10:48:45Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/175) |

-----

# Sub-Group 函数

**Sub-Group（子组）** 是 work-group 内映射到**硬件 SIMD 单位**的一组 work-item（如 Intel
GPU 的 8/16/32 通道、NVIDIA 的 warp=32、AMD 的 wavefront）。同一个 sub-group 内的
work-item **锁步执行**，因此 SYCL
提供了一组**高效的组内通信与集合函数**：**shuffle（通道间交换）、broadcast、reduce、scan、select**。它们直接用**寄存器间的数据交换**完成，**不经过局部内存，也不需要
work-group 屏障**，是 GPU 内核优化的重要手段。层次见《[Work-Group 与
Sub-Group](/0171_PARA_SYCL_WorkGroup)》，屏障见《[Barrier](/0172_PARA_SYCL_Barrier)》。

## 为什么用 sub-group 函数

``` mermaid
flowchart LR
    A["传统方式：work-item 之间交换数据"] --> B["写局部内存 → barrier → 读局部内存"]
    C["Sub-group 方式"] --> D["寄存器间 shuffle<br/>（一条指令，无屏障，无局部内存占用）"]
```

图中：传统方式需要局部内存与屏障（有延迟、占容量）；sub-group
内的交换直接在**寄存器文件**之间完成，**延迟低、不占局部内存、无需同步**。

收益：

  - **更低延迟**：省去局部内存读写与屏障；
  - **减少局部内存占用**，提高占用率；
  - 利用**SIMD 通道间**的高带宽数据通路。

## 常用函数

``` cpp
auto sg = it.get_sub_group();
uint32_t lane = sg.get_local_id()[0];          // 在 sub-group 内的通道号
uint32_t sgsz = sg.get_local_range()[0];       // sub-group 大小
```

| 类别          | 函数（SYCL 2020 `sycl::` 命名空间）                                                                                         | 作用                                         |
| ----------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| **广播**      | `group_broadcast(sg, x, id)`                                                                                        | 把通道 `id` 的值广播给所有通道                         |
| **归约**      | `reduce_over_group(sg, x, plus<>())`                                                                                | 所有通道求和（或 min/max 等），**每个通道都得到结果**          |
| **前缀扫描**    | `inclusive_scan_over_group(sg, x, plus<>())`、`exclusive_scan_over_group`                                            | 通道间前缀和，见《[Scan](/0145_PARA_Patterns_Scan)》 |
| **判断**      | `any_of_group`、`all_of_group`、`none_of_group`                                                                       | 通道间的"任意/全部/无"                              |
| **shuffle** | `select_from_group(sg, x, id)`（读取指定通道的值）、`shift_group_left/right(sg, x, delta)`、`permute_group_by_xor(sg, x, mask)` | 通道间的数据交换/重排                                |
| **掩码/投票**   | `sub_group_mask`（`ballot` 风格）                                                                                       | 得到满足条件的通道位掩码                               |
| **块读写扩展**   | `sg.load/store`（向量化连续加载，Intel 扩展）                                                                                   | 一个 sub-group 协作读写一整块连续内存                   |

表中三列：「类别」，「函数」，「作用」。较旧的 Intel 扩展命名是
`sub_group.shuffle/…`、`sycl::ext::oneapi::experimental`
等，以所用编译器版本的文档为准。

## 示例

### 用 sub-group 做归约

``` cpp
h.parallel_for(sycl::nd_range<1>(N, 64), [=](sycl::nd_item<1> it) [[sycl::reqd_sub_group_size(16)]] {
    auto sg = it.get_sub_group();
    float v = in[it.get_global_id(0)];
    float s = sycl::reduce_over_group(sg, v, sycl::plus<float>());     // sub-group 内求和，无需局部内存与屏障
    if (sg.get_local_id()[0] == 0) out[it.get_global_id(0) / 16] = s;  // 通道 0 写出
});
```

对比用局部内存的树形归约（每轮一次屏障），sub-group 归约只用**几条 shuffle 指令**。更大的 work-group
归约可以**先用 sub-group 归约、再把每个 sub-group
的结果放局部内存做第二级归约**（两级归约，见《[Reduction](/0144_PARA_Patterns_Reduction)》）。

### shuffle 交换邻居数据（Stencil）

``` cpp
float left  = sycl::shift_group_right(sg, v, 1);      // 取左邻居通道的值（边界通道需另行处理）
float right = sycl::shift_group_left(sg, v, 1);
out[i] = c0 * v + c1 * (left + right);                 // 沿 sub-group 方向的 3 点 stencil，无局部内存
```

见《[Stencil 优化](/0139_OPT_Case_Stencil)》。注意 sub-group
**边界**处的通道需要从全局内存或相邻 sub-group 获取数据。

## sub-group 大小的选择

``` cpp
[[sycl::reqd_sub_group_size(16)]]            // 内核属性：要求 sub-group 大小为 16
```

| 大小              | 特点                                                                                                                        |
| --------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **较小（如 8）**     | 每个 sub-group 占用资源少，**寄存器压力大的内核**或需要灵活分支的内核更合适；发散代价低                                                                       |
| **较大（如 16/32）** | 每条指令处理更多数据，**吞吐更高**，适合**规则、访存连续**的内核；寄存器占用更多                                                                              |
| **查询可用值**       | `device.get_info<sycl::info::device::sub_group_sizes>()`                                                                  |
| **可移植性**        | 不同厂商/硬件的 sub-group 大小不同（Intel 8/16/32，NVIDIA 32，AMD 32/64），**代码不要假设固定大小**，应使用 `get_local_range()`/`get_max_local_range()` |

表中两列：「大小」，「特点」。Intel GPU 编译器常自动选择；可根据内核特征（寄存器使用、发散）手动指定并实测。硬件见硬件系列《[Xe
核与
XMX](https://junxnone.github.io/xwiki/#/0394_Hardware_GPU_iGPU_Xe)》《[SIMT](https://junxnone.github.io/xwiki/#/0390_Hardware_GPU_SIMT)》。

## 注意事项

1.  **所有通道必须到达同一个集合函数调用**（与 barrier 类似）：集合操作要求 sub-group
    内**参与的通道一致**，放在发散分支里会导致未定义行为或错误结果。**避免在分支内调用**，或保证分支条件对整个
    sub-group 一致；
2.  **分支发散**：sub-group 内通道走不同路径时，硬件用掩码**串行执行各路径**，吞吐下降；用
    `any_of_group`/ballot 提前判断，合并相同路径；
3.  **尾部与越界**：sub-group 不满时（work-group 大小不是 sub-group
    的倍数，或全局范围不整除），部分通道无效，需要用掩码/条件处理，见《[掩码与尾部处理](/0135_PARA_SIMD_Mask)》；
4.  **数据类型**：支持的类型有限（整型、浮点、部分向量类型），低精度/复数类型需要转换；
5.  **性能依赖硬件实现**：某些函数在不同设备上映射为不同指令序列，要实测；
6.  **与 CUDA
    对应**：`__shfl_sync`/`__shfl_xor_sync`、`__reduce_add_sync`、`__ballot_sync`、`__any_sync`，见《[Shared
    Memory](/0177_GPU_CUDA_SharedMemory)》；
7.  **可读性与可移植**：用 SYCL 2020 标准函数，避免依赖厂商扩展。

## 小结

  - Sub-group = **硬件 SIMD 单位**，提供**寄存器间**的
    **shuffle/broadcast/reduce/scan/any-all** 函数；
  - 优点：**低延迟、不占局部内存、无需 work-group 屏障**；典型用途：**归约、扫描、stencil 邻居交换、投票**；
  - 要点：**所有通道一致调用、避免发散、不假设固定 sub-group 大小**；
  - 可用 `reqd_sub_group_size` 指定大小并实测。

## Reference

  - [SYCL 2020 Specification: Group
    functions](https://registry.khronos.org/SYCL/specs/sycl-2020/html/sycl-2020.html)
