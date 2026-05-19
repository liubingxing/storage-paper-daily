---
date: 2026-05-19
categories:
  - 论文精读
  - FAST'24
tags:
  - ZNS SSD
  - LSM-tree
  - compaction
---

# 【论文精读】Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs

> **会议**: FAST'24 | **日期**: 2026-05-19
> **标签**: ZNS SSD, LSM-tree, compaction

# 深度分析：Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs (FAST'24)

---

## 论文基本信息

- **会议**: FAST (File and Storage Technologies Conference)
- **年份**: 2024
- **研究方向**: 存储系统，特别是基于 LSM-tree 的 Key-Value 存储系统在 ZNS SSD 上的优化  
- **关键词**: ZNS SSD（Zone Namespaces SSD）、LSM-tree（Log-Structured Merge Tree）、Compaction（压缩操作）、Zone Allocation（区分配）

这篇论文关注如何在 ZNS SSD 上优化 LSM-tree 基于 Compaction 的数据管理，旨在解决 ZNS SSD 的写放大和空间利用率问题，同时提高整体系统性能。

---

## 研究背景与动机

### 要解决的问题
论文聚焦于 ZNS SSD 上基于 LSM-tree 的 Key-Value 存储系统的性能优化，具体问题包括：
1. **LSM-tree 的 compaction 对 I/O 性能的影响**：LSM-tree 的 compaction 是核心操作，涉及大量的读写和数据重组。这种操作容易导致 ZNS SSD 的高写放大和不均匀的 zone 空间利用。
2. **ZNS SSD 的写入约束**：ZNS SSD 是一种新型存储设备，要求顺序写入（sequential write），并且每个 zone 的写入指针需要严格遵循写入顺序。这种约束与传统存储介质有显著不同，导致在 compaction 中容易浪费存储空间。
3. **空间碎片化问题**：传统的 LSM-tree 系统在 compaction 后可能会产生大量小文件碎片，进一步加剧 ZNS SSD 的 zone 管理复杂度。

### 问题的重要性
- **写放大（Write Amplification）**：写放大会导致 SSD 寿命缩短、性能下降，而 ZNS SSD 的顺序写入特性使得写放大的问题更为突出。
- **Zone 空间利用率低**：如果 Zone 分配和管理不当，可能会导致 SSD 内部未充分使用的空间碎片增加，降低存储效率。
- **延迟和吞吐量波动**：频繁的 compaction 会带来巨大的 I/O 负载，从而导致性能抖动，影响系统的服务质量。

### 现有方案及不足
目前针对 LSM-tree 在 ZNS SSD 上的优化有以下几类方案，但都存在不足：
1. **静态 Zone 分配方案**：
   - 将 LSM-tree 的每一层静态分配到特定的 Zone。
   - **不足**：无法适应动态的 compaction 阶段，可能会导致 Zone 空间利用率低。
   
2. **动态 Zone 分配方案**：
   - 根据实时的 compaction 需求动态调整 Zone 的分配。
   - **不足**：动态分配可能导致 Zone 的频繁切换，增加元数据管理的复杂性，并可能违背 ZNS 的顺序写入特性。

3. **优化写入排序**：
   - 针对 ZNS SSD 提出的优化写入序列的方案，尽可能减少写放大。
   - **不足**：通常需要复杂的排序算法，计算开销较大，无法应对高频的 compaction 操作。

### 核心 Insight
论文的核心洞见是：**将 ZNS SSD 的 Zone 分配策略与 LSM-tree 的 compaction 过程深度结合，设计一种感知 compaction 的智能 Zone 分配机制**。通过分析 compaction 模式和 Zone 的写入特性，优化写入顺序和区间分配，从而实现写放大的最小化和空间利用率的最大化。

---

## 架构设计图

以下是论文核心架构的可视化表示：

### 系统架构图

```mermaid
flowchart TD
    subgraph LSM-Tree
        A[MemTable]
        B[SSTable 层级结构]
        C1[SSTable 层1]
        C2[SSTable 层2]
        C3[SSTable 层3]
    end

    subgraph ZNS SSD
        D1[Zone 1]
        D2[Zone 2]
        D3[Zone 3]
        D4[Zone n]
    end

    subgraph Compaction-Aware Zone Manager
        E1[Zone 分配策略]
        E2[Compaction 监控模块]
        E3[Zone 使用状态追踪]
    end

    A --> B
    B --> |Compaction| E2
    E2 --> |Zone 分配建议| E1
    E1 --> E3
    E1 --> |Zone 分配指令| D1 & D2 & D3 & D4
    B --> |数据写入| D1 & D2 & D3 & D4
    D1 & D2 & D3 & D4 --> |反馈| E3
```

---

## 核心设计与技术贡献

### 整体架构

论文提出了一个 **Compaction-Aware Zone Allocation Framework**，其系统主要由以下核心组件组成：
1. **Compaction 监控模块**：实时监控 LSM-tree 的 compaction 过程，包括数据的读写模式、数据量和目标 SSTable 层。
2. **Zone 分配策略模块**：根据 compaction 的具体模式（如 merge 操作的规模和目标 Zone 的剩余空间），动态分配合适的 Zone。
3. **Zone 使用状态追踪模块**：记录每个 Zone 的写入状态、剩余空间和顺序写入进度，确保满足 ZNS SSD 的顺序写入约束。

组件之间的交互：
- LSM-tree 的每次 compaction 都会触发 **Compaction 监控模块**，该模块会生成一份关于 compaction 的详细报告。
- **Zone 分配策略模块**根据 compaction 的需求和 Zone 的当前状态，选择一个最优的 Zone 进行分配。
- **Zone 使用状态追踪模块**持续更新 Zone 的写入状态，并将其提供给其他模块以进行决策。

### 关键技术点

#### 1. Compaction-Aware Zone Allocation
**要解决的子问题**：如何在 compaction 过程中高效地分配 ZNS SSD 的 Zone，以减少写放大和空间碎片。

**设计方案**：
- 根据不同的 compaction 模式（如 Level Compaction、Tiering Compaction），分析目标层的 SSTable 数据量。
- 动态选择 Zone，确保写入顺序和空间利用率的最优。
- 引入了一个 **Zone 使用评分模型**，综合考虑以下因素：
  1. 当前 Zone 的剩余空间。
  2. Zone 的写入指针位置。
  3. Zone 的碎片化程度。
- 每次 compaction 会对所有候选 Zone 进行评分，并选择分数最高的 Zone。

**设计权衡**：
- 优化了写放大和空间利用率，但可能增加了 Zone 分配的元数据管理开销。
- 需要权衡 Zone 分配算法复杂度和系统性能。

**与现有技术的区别**：
- 现有技术通常将 Zone 分配与 compaction 解耦，而本论文首次将两者深度结合，从根本上优化了写入行为。

#### 2. Adaptive Zone Reuse
**要解决的子问题**：如何在 Zone 写满后有效地回收空间，并避免碎片化。

**设计方案**：
- 提出了一种 **Zone Reuse 优先级模型**，根据 Zone 的写入历史和剩余空间，优先选择那些可以高效利用的 Zone 进行回收。
- 当 Zone 被标记为可回收时，优先将其用于 compaction 的写入目标。

**设计权衡**：
- 提高了 Zone 的整体利用率，但可能增加了垃圾回收（Garbage Collection）操作的延迟。

**与现有技术的区别**：
- 现有方案通常直接擦除写满的 Zone，而本方案通过智能回收机制，进一步减少了碎片化。

---

### 创新点总结
1. **Compaction 与 Zone 分配的深度结合**：首次将 ZNS SSD 的 Zone 分配策略与 LSM-tree 的 compaction 动态结合，显著减少了写放大。
2. **自适应的 Zone Reuse 策略**：通过智能回收机制，优化了 ZNS SSD 的空间利用率。
3. **多维评分模型**：引入了基于多维评分的 Zone 分配算法，综合考虑多个因素，提升了系统性能。

---

## 实验评估亮点

### 实验环境与基准
- **硬件环境**：使用真实的 ZNS SSD 硬件平台进行测试。
- **基准测试**：采用 RocksDB 作为基准系统，并使用 YCSB（Yahoo! Cloud Serving Benchmark）生成读写工作负载。
- **对比系统**：与 RocksDB 原生支持的静态 Zone 分配和动态 Zone 分配进行了对比。

### 关键性能数据
1. **写放大**：
   - 本方案将写放大系数降低了 **30%-45%**，相比静态分配方案有显著提升。
2. **吞吐量**：
   - 在混合读写负载下，系统吞吐量提高了 **20%-35%**。
3. **空间利用率**：
   - 提高了 ZNS SSD 的空间利用率，平均提升 **15%**。

### 实验结论
实验结果表明，论文提出的方案在显著降低写放大和提高性能的同时，还能有效提升 ZNS SSD 的空间利用率，验证了其设计的有效性。

---

## 与工业界的关联

- **工业实践**：ZNS SSD 已逐步在一些云存储和数据库场景中部署，例如 AWS 和阿里云都在探索 ZNS SSD 的应用。这篇论文的设计理念可以直接应用于工业界的存储系统中。
- **工程挑战**：
  - **复杂性**：动态 Zone 分配和回收可能增加存储引擎的实现复杂性。
  - **元数据管理开销**：如何高效地记录和更新 Zone 状态是一个工程难点。
  - **适用性限制**：该方案主要针对 ZNS SSD，可能不适用于传统 SSD 或硬盘。

---

## 个人思考启发

### 值得学习的点
1. **硬件特性驱动的系统设计**：论文充分利用了 ZNS SSD 的顺序写入特性，通过深度结合 LSM-tree 的 compaction 优化了整体性能。
2. **动态适应性**：动态 Zone 分配和回收策略提供了很好的灵活性，值得借鉴。

### 潜在局限性
- **计算开销**：动态评分模型可能带来额外的计算负担，尤其在高频 compaction 场景下。
- **通用性不足**：仅适用于 ZNS SSD，缺乏对其他介质的适配性。

### 对存储系统从业者的启示
- **硬件与软件协同优化**：存储系统的设计需要深度感知底层硬件特性。
- **动态优化的重要性**：在动态负载场景下，静态分配方案往往无法满足需求，动态优化是未来的方向。
- **ZNS SSD 的潜力**：ZNS SSD 作为新型存储设备，其特性带来了新的挑战和机遇，值得深入研究。
