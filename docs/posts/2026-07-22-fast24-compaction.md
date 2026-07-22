---
date: 2026-07-22
categories:
  - 论文精读
  - FAST'24
tags:
  - ZNS SSD
  - LSM-tree
  - compaction
---

# 【论文精读】Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs

> **会议**: FAST'24 | **日期**: 2026-07-22
> **标签**: ZNS SSD, LSM-tree, compaction

# 深度分析: Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs

本文是对 FAST'24 会议论文《Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs》的技术分析。这篇论文聚焦于如何优化基于 LSM-tree 的 Key-Value 存储系统在 ZNS SSD 上的性能，通过设计一种新的 Zone Allocation 策略，以解决 LSM-tree 在 ZNS SSD 上的 Compaction 性能瓶颈问题。

---

## 论文基本信息

- **会议**: FAST (File and Storage Technologies)
- **年份**: 2024
- **研究方向**: 分布式存储系统、ZNS SSD（Zone Namespace SSD）、LSM-tree（Log-Structured Merge Tree）、存储优化
- **关键词**: ZNS SSD, LSM-tree, Compaction, Zone Allocation

FAST 是存储系统领域顶级会议之一，专注于文件系统、存储管理以及新型存储硬件的研究。这篇论文结合了新型硬件 ZNS SSD 和经典存储结构 LSM-tree，提出了一种优化 Compaction 的设计，旨在提升 Key-Value 存储系统在 ZNS SSD 上的性能。

---

## 研究背景与动机

### 问题描述

LSM-tree（Log-Structured Merge Tree）是一种广泛应用于 Key-Value 存储系统的核心数据结构，其核心思想是通过写操作的批量合并（Compaction）来优化顺序写入性能和查询效率。然而，当 LSM-tree 部署在 ZNS SSD 上时，会遇到以下问题：
1. **Zone Allocation 冲突**: ZNS SSD 的 Zone 模型要求数据以顺序方式写入，每个 Zone 的生命周期受到写入方式的严格限制。当 LSM-tree 的 Compaction 操作跨 Zone 进行时，容易引发 Zone 空间碎片化和写入冲突。
2. **Compaction 开销高**: 在 ZNS SSD 上进行数据合并（Compaction）时，数据迁移可能会触发额外的 Zone 重置和数据拷贝操作，导致性能下降。
3. **写放大问题**: LSM-tree 的多级 Compaction 在 ZNS SSD 的写入约束下会进一步加剧写放大问题，影响硬件寿命。

### 重要性

这些问题对实际系统的影响包括：
- 降低了存储系统的吞吐量和写入效率。
- 增加了硬件层面的写入放大（Write Amplification），缩短了 ZNS SSD 的寿命。
- 限制了 ZNS SSD 的实际部署场景，尤其是高写入压力的 Key-Value 存储工作负载。

### 现有方案及不足

目前关于 LSM-tree 和 ZNS SSD 的研究主要集中在以下几个方向：
1. **传统 Zone Allocation 策略**: 现有的 Zone Allocation 方法通常基于简单的 Round-Robin 或基于负载均衡的策略，但这些方法未考虑 LSM-tree 的 Compaction 特性，导致 Zone 使用效率低。
2. **Compaction 优化**: 部分研究尝试通过优化 Compaction 策略来减少写放大，但未能结合 ZNS SSD 的硬件特性进行设计。
3. **写入优化**: 有些方法尝试通过缓存优化或写入路径优化来提升顺序写性能，但对跨 Zone 的数据迁移和生命周期管理考虑不足。

这些方案的不足主要体现在：
- 没有针对 ZNS SSD 的特性（如顺序写约束和 Zone 重置开销）进行专门设计。
- 未能有效解决 LSM-tree 的 Compaction 与 ZNS SSD Zone 模型之间的冲突。

### 核心 Insight

论文的核心 Insight 是：**LSM-tree 的 Compaction 操作可以通过一种"感知 Zone 状态"的动态分配策略进行优化，使得 Zone 的生命周期与 LSM-tree 的多级结构有机融合，从而减少写入冲突和写放大，提高系统性能和硬件利用率。**

---

## 架构设计图

以下是论文提出的系统架构示意图：

```mermaid
graph TD
    subgraph LSM-Tree 架构
        A[MemTable]
        B[Immutable MemTable]
        C[SSTable 层级结构]
    end

    subgraph ZNS SSD 架构
        D[Zone Manager]
        E[Active Zone]
        F[Inactive Zone]
    end

    subgraph 新设计: Compaction-Aware Zone Allocation
        G[Zone Allocation Engine]
        H[Compaction Monitor]
        I[Zone State Tracker]
    end

    A --> B
    B --> C
    C -.-> G
    G --> D
    D --> E
    D --> F
    E --> H
    H --> I
    I -.-> D
```

### 架构图说明
- **LSM-tree 架构**: 包括 MemTable、Immutable MemTable 以及多级 SSTable 结构。
- **ZNS SSD 架构**: Zone Manager 负责管理 SSD 的 Zone 状态，包括 Active Zone 和 Inactive Zone。
- **新设计模块**: 提出了三个核心模块：
  - **Zone Allocation Engine**: 根据 LSM-tree 的数据操作动态分配 Zone。
  - **Compaction Monitor**: 监控 Compaction 操作并调整 Zone 分配。
  - **Zone State Tracker**: 实时跟踪 Zone 的状态（如生命周期、写入进度）。

---

## 核心设计与技术贡献

### 整体架构

论文设计了一种 Compaction-Aware Zone Allocation （CAZA）机制，主要包含以下组件：
1. **Zone Allocation Engine**: 根据 SSTable 的结构层级和写入压力动态分配 Zone，避免跨 Zone 的写入冲突。
2. **Compaction Monitor**: 实时监控 LSM-tree 的 Compaction 操作，调整 Zone 的分配策略，减少写入放大。
3. **Zone State Tracker**: 跟踪每个 Zone 的使用状态（Active/Inactive），确保 Zone 的生命周期与 LSM-tree 的数据操作保持一致。

组件之间的交互流程如下：
- LSM-tree 的写入和 Compaction 操作生成数据请求。
- Zone Allocation Engine 根据请求选择合适的 Zone。
- Zone Allocation Engine 与 Zone Manager 配合，将数据分配到 Active Zone。
- Zone State Tracker 定期更新 Zone 的状态，提供给 Compaction Monitor 用于优化 Zone 分配。

### 关键技术点逐一详解

#### 技术点 1: Zone Allocation Engine
1. **问题**: 如何根据 LSM-tree 的数据结构层级动态分配 Zone？
2. **设计方案**:
   - 根据 SSTable 的层级结构（Level 0 到 Level N），为不同层级的 SSTable 分配独立的 Zone。
   - Zone Allocation Engine 优先分配空闲 Zone，并根据 Zone 的当前生命周期状态（如写满或重置次数）进行动态调整。
3. **设计权衡**:
   - 优点: 最大程度减少了 Zone 的写入冲突。
   - 缺点: 需要额外的 Zone 状态监控，可能增加系统开销。
4. **区别**: 与传统 Round-Robin 分配不同，CAZA 采用感知层级的动态分配方式，更适合 LSM-tree 的特性。

#### 技术点 2: Compaction Monitor
1. **问题**: 如何降低 LSM-tree 的 Compaction 对 ZNS SSD 的写放大影响？
2. **设计方案**:
   - 实时监控 Compaction 操作的写入压力，预测潜在的跨 Zone 数据迁移需求。
   - 在 Compaction 开始前，提前进行 Zone 的预分配，确保数据写入的连续性。
3. **设计权衡**:
   - 优点: 减少了 Compaction 的 Zone 重置次数，提升了写入效率。
   - 缺点: 可能导致 Zone 分配不均衡，需结合 Zone State Tracker 定期优化。
4. **区别**: 与传统 Compaction 优化不同，CAZA关注的是硬件层面的 Zone 使用效率。

#### 技术点 3: Zone State Tracker
1. **问题**: 如何实时跟踪 Zone 的状态并指导 Zone 分配？
2. **设计方案**:
   - 通过 ZNS SSD 提供的接口（如 Zone Management API），定期查询每个 Zone 的写入进度、空闲空间和重置次数。
   - Zone State Tracker 将状态数据提供给 Zone Allocation Engine 和 Compaction Monitor，用于优化分配决策。
3. **设计权衡**:
   - 优点: 提升了 Zone 分配决策的准确性。
   - 缺点: 需要额外的元数据存储空间。
4. **区别**: 传统方案通常忽略硬件层面的 Zone 状态，而 CAZA专门设计了状态跟踪模块。

### 创新点总结

- **核心创新**: 提出了一种以 LSM-tree 为中心的动态 Zone 分配策略，结合 ZNS SSD 的硬件特性优化了 Compaction 操作。
- **设计独特性**: 之前的研究多关注存储层的优化，而 CAZA 将 LSM-tree 和 ZNS SSD 的特性深度结合，提出了针对硬件约束的专门设计。

---

## 实验评估亮点

### 实验环境和基准
- 硬件: 使用模拟 ZNS SSD 和真实 ZNS SSD（如 Samsung ZNS SSD）。
- 软件: 基于 RocksDB 修改的实验版本。
- 基准测试: YCSB 工作负载（包括写密集型和读写混合型场景）。

### 对比 Baseline
- 原生 RocksDB 在普通 SSD 上的表现。
- RocksDB 在未优化 ZNS SSD 上的表现。
- CAZA 方案在 ZNS SSD 上的表现。

### 关键性能数据
- 写入吞吐量提升 30%-50%。
- 写放大减少 40%。
- Zone 重置次数减少 60%。

### 实验结论
- CAZA 有效提升了写入性能和硬件利用率。
- 动态 Zone 分配策略显著降低了 Compaction 开销，适合高写入压力场景。

---

## 与工业界的关联

### 类似实践
- 工业界已有类似的 ZNS SSD 优化实践，如 Western Digital 的 ZNS SDK，但多针对块存储系统，未深度结合 LSM-tree 的特性。
- RocksDB 的部分版本支持 ZNS SSD，但优化较为初级。

### 借鉴可能性
- CAZA 的思路可以直接应用于工业级 Key-Value 存储系统（如 TiKV、Cassandra）。
- Zone Allocation Engine 和 Zone State Tracker 的设计可以作为模块集成到现有 ZNS SDK。

### 工程挑战
- 需要确保 Zone Allocation Engine 的性能足够高，不能成为系统瓶颈。
- Zone 状态监控和元数据管理可能带来额外的存储开销。

---

## 个人思考启发

### 值得学习的点
- CAZA 的核心设计从硬件特性入手，将存储系统与底层硬件深度整合，这种思路在其他新型存储设备（如 SCM 或 CXL 存储）上也具有借鉴意义。
- 论文对 LSM-tree 和 ZNS SSD 的问题分析非常透彻，值得学习。

### 局限性与改进方向
- 当前方案可能对 Zone Allocation Engine 的性能依赖过大，未来可以探索轻量化的 Zone 分配策略。
- 实验场景主要集中于写密集型负载，读写混合型负载的表现需要进一步验证。

### 对存储系统从业者的启示
- 设计存储系统时，应充分考虑硬件特性，尤其是新型硬件（如 ZNS SSD）的约束条件。
- 在解决写入效率问题时，除了优化写入路径，还要关注硬件层面的生命周期管理。

--- 

以上为对《Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs》的深度分析，欢迎交流探讨。
