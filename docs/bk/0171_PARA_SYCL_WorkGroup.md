-----

| Title     | PARA SYCL WorkGroup                                |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:48:33Z`                             |
| Updated @ | `2026-11-30T10:48:33Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/171) |

-----

# Work-Group 与 Sub-Group

**SYCL** 把 GPU 的并行执行抽象为**多层次的线程组织**：**ND-Range → Work-Group → Sub-Group
→ Work-Item**。理解这三个层次与硬件（EU/SM、向量引擎）的对应，是写出高效 GPU
内核的基础。已有的执行空间说明见《[NDRange](/0018_PARA_NDRange)》，SYCL
概念见《[SYCL Concepts](/0029_PARA_SYCL_Concepts)》。

## 层次结构

``` mermaid
flowchart TB
    ND["ND-Range（整个全局执行空间，如 1024×1024）"] --> WG["Work-Group 0 … N（如 16×16 = 256 个 work-item）<br/>组内可同步、共享『局部内存』"]
    WG --> SG["Sub-Group 0 … K（如 16 个 work-item）<br/>硬件 SIMD 执行单位，可用 shuffle/reduce"]
    SG --> WI["Work-Item（最小执行单位，一个线程/一个 SIMD 通道）"]
```

图中：

  - **ND-Range**：整个内核的全局索引空间，由 `global_range`（总 work-item 数）与
    `local_range`（每个 work-group 的大小）定义；
  - **Work-Group**：一组**可以同步（barrier）并共享局部内存**的
    work-item，**映射到一个计算单元**（Intel 的
    Xe-core/子切片、NVIDIA 的 SM）；不同 work-group 之间**不能同步**；
  - **Sub-Group**：work-group 内的一组 work-item，**映射到硬件的 SIMD 单位**（Intel 的
    SIMD8/16/32，NVIDIA 的 warp=32，AMD 的
    wavefront=32/64），**锁步执行**，可使用高效的**组内通信**函数，见《[Sub-Group
    函数](/0175_PARA_SYCL_SubGroup)》；
  - **Work-Item**：最基本的并行执行单位，执行一份内核代码的标量实例。

## 索引与代码

``` cpp
sycl::queue q;
q.submit([&](sycl::handler& h) {
    h.parallel_for(sycl::nd_range<2>({1024, 1024}, {16, 16}),     // global=1024×1024, local(work-group)=16×16
        [=](sycl::nd_item<2> it) {
            size_t gx = it.get_global_id(1), gy = it.get_global_id(0);   // 全局下标
            size_t lx = it.get_local_id(1),  ly = it.get_local_id(0);    // 组内下标
            size_t gid = it.get_group(0);                                 // work-group 编号
            auto sg = it.get_sub_group();                                 // 所在 sub-group
            // sg.get_local_id()：sub-group 内的通道号；sg.get_max_local_range()：sub-group 大小
        });
});
```

| 概念            | 获取方式                                                         |
| ------------- | ------------------------------------------------------------ |
| 全局 ID         | `it.get_global_id(dim)`                                      |
| 局部（组内）ID      | `it.get_local_id(dim)`                                       |
| work-group 编号 | `it.get_group(dim)`                                          |
| work-group 大小 | `it.get_local_range(dim)`                                    |
| sub-group     | `it.get_sub_group()`，`sg.get_local_id()`，`sg.get_group_id()` |

表中两列：「概念」，「获取方式」。关系：全局 ID = `group_id × local_range + local_id`。SYCL 的
`range`/`nd_range` 的**最快变化维度是最后一个维度**（维度 0 是最慢的），与 CUDA 的 x/y/z
顺序相反，见《[SYCL](/0031_PARA_SYCL)》。

## 与 CUDA/硬件的对应

| SYCL                   | CUDA          | 硬件                   | 说明                                                             |
| ---------------------- | ------------- | -------------------- | -------------------------------------------------------------- |
| **ND-Range**           | Grid          | 整个 GPU               | 全局范围                                                           |
| **Work-Group**         | Thread Block  | 一个 SM / Xe-core（子切片） | 可同步、共享局部内存                                                     |
| **Sub-Group**          | Warp          | SIMD 单位（8/16/32 通道）  | 锁步执行                                                           |
| **Work-Item**          | Thread        | 一个 SIMD 通道           | 最小单位                                                           |
| **局部内存（local memory）** | Shared Memory | SM 内的片上存储（SLM）       | work-group 内共享，见《[Shared Memory](/0177_GPU_CUDA_SharedMemory)》 |
| **私有内存（private）**      | 寄存器/本地        | 寄存器文件                | work-item 私有                                                   |
| **全局内存**               | Global Memory | 显存                   | 所有 work-item 可访问                                               |

表中四列：SYCL 术语、CUDA
对应、「硬件」，「说明」。硬件细节见硬件系列《[SIMT](https://junxnone.github.io/xwiki/#/0390_Hardware_GPU_SIMT)》《[Xe
核与 XMX](https://junxnone.github.io/xwiki/#/0394_Hardware_GPU_iGPU_Xe)》。

## Work-Group 大小的选择

work-group 大小影响**占用率**、**寄存器/局部内存用量**、**同步开销**：

| 考虑                                            | 说明                                                                                                                     |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **上限**                                        | 设备有最大 work-group 大小（`device.get_info<sycl::info::device::max_work_group_size>()`，常为 256–1024），内核的寄存器/局部内存用量可能进一步限制     |
| **必须整除 global range**（SYCL 2020 的 `nd_range`） | global 要是 local 的整数倍；否则要补齐并在内核里判断越界                                                                                    |
| **与 sub-group 大小对齐**                          | work-group 大小应是 sub-group 大小的**整数倍**，避免部分 sub-group 空转                                                                 |
| **足够的并行度**                                    | 一个计算单元要**同时驻留多个 work-group/sub-group**才能隐藏访存延迟（占用率），见《[GPU 性能优化](/0046_GPU)》                                           |
| **局部内存与重用**                                   | 需要在组内共享数据（分块）时，work-group 要足够大才能摊薄加载；但过大限制并发 work-group 数                                                              |
| **二维形状**                                      | 16×16、32×8 等；**最快变化维度（最后一维）应连续访存**，保证合并访问，见硬件系列《[GPU 显存](https://junxnone.github.io/xwiki/#/0391_Hardware_GPU_Memory)》 |
| **不指定时**                                      | 用 `range`（非 `nd_range`）的 `parallel_for`，由运行时选择 work-group 大小，简单但无法用局部内存与屏障                                             |

表中两列：「考虑」，「说明」。常见经验起点：**128–256**（1D）或 **16×16**（2D），再按实测调整。

## 查询设备信息

``` cpp
auto d = q.get_device();
std::cout << d.get_info<sycl::info::device::name>() << "\n"
          << "max wg size: " << d.get_info<sycl::info::device::max_work_group_size>() << "\n"
          << "sub-group sizes: ";
for (auto s : d.get_info<sycl::info::device::sub_group_sizes>()) std::cout << s << " ";   // 如 8 16 32
```

内核可用 `[[sycl::reqd_sub_group_size(16)]]` 指定 sub-group
大小，`[[sycl::reqd_work_group_size(1,1,256)]]` 声明 work-group
大小，帮助编译器优化寄存器分配与屏障。

## 小结

  - **ND-Range → Work-Group → Sub-Group → Work-Item** 四层；对应 CUDA 的
    Grid/Block/Warp/Thread；
  - **Work-group**：可同步、共享**局部内存**，映射到一个计算单元；**Sub-group**：硬件 SIMD
    锁步单位，支持高效组内通信；
  - work-group 大小要**整除、对齐 sub-group、兼顾占用率与局部内存**；
  - 用 `nd_item` 获取各层索引。

## Reference

  - [SYCL 2020 Specification: nd\_range /
    nd\_item](https://registry.khronos.org/SYCL/specs/sycl-2020/html/sycl-2020.html)
