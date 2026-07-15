---
date: 2026-07-15
categories:
  - 论文精读
  - FAST'24
tags:
  - ZNS SSD
  - LSM-tree
  - compaction
---

# 【论文精读】Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs

> **会议**: FAST'24 | **日期**: 2026-07-15
> **标签**: ZNS SSD, LSM-tree, compaction

以下是对论文《Compaction-Aware Zone Allocation for LSM Based Key-Value Store on ZNS SSDs》的深度技术分析，按照指定结构详细展开。

---

## 论文基本信息

- **会议**: FAST'24（File and Storage Technologies Conference 2024）
- **领域**: 存储系统，分布式存储，Key-Value Store（KVS）
- **主题**: 基于 ZNS SSD（Zone Namespaces SSD）的 LSM-Tree 优化，解决因 compaction 造成的性能瓶颈问题
- **关键技术**: ZNS SSD, LSM-tree, Compaction, Zone Allocation

这篇论文聚焦于如何在基于 LSM-tree（Log-Structured Merge Tree）的 Key-Value 存储系统中，利用 ZNS SSD 的特性，优化 compaction 操作的性能，进而提升整体存储系统的效率。

---

## 研究背景与动机

### 1. 目标问题
LSM-tree 是现代 Key-Value 存储引擎（如 RocksDB、LevelDB）的核心数据结构，其高写入性能和日志结构化设计非常适合随机写场景。然而，LSM-tree 的 compaction 操作（即合并不同层的 SSTables）对性能影响很大，特别是在高写入负载下，compaction 会成为系统的性能瓶颈。

在传统 SSD 上，compaction 的性能影响主要来自于：
- **高写放大**：每次 compaction 都需要大量数据的读取和重写。
- **I/O 放大**：由于 LSM-tree 的层级结构以及随机写模式，触发 compaction 时可能导致 SSD 的写入放大。
- **设备磨损**：频繁的写操作会加速 SSD 的磨损，缩短其寿命。

ZNS SSD 的出现为优化 LSM-tree 的 compaction 提供了新机会。ZNS SSD 将存储空间划分为多个 zone，每个 zone 的写入必须是顺序的。这种顺序写的特性可以显著降低写放大和设备磨损。然而，如何高效地将 ZNS 的 zone 管理与 LSM-tree 的层级结构结合起来，仍然是一个开放性问题。

### 2. 重要性
- **系统性能**：compaction 是 LSM-tree 性能的主要瓶颈，优化 compaction 的性能可以显著提升 Key-Value 存储引擎的整体效率。
- **设备寿命**：优化写放大和 I/O 放大可以延长 ZNS SSD 的寿命，从而降低硬件成本。
- **资源利用率**：合理分配 ZNS SSD 的 zone，可以提高存储空间和 I/O 带宽的利用率。

### 3. 现有方案及不足
现有针对 LSM-tree 和 SSD 的优化方案主要包括：
1. **传统 SSD 上的 compaction 优化**：
   - 示例：WiscKey（分离键和值存储）、LevelDB 的多线程 compaction。
   - **不足**：传统 SSD 的随机写和写放大问题无法根本解决。

2. **ZNS SSD 的初步研究**：
   - 示例：ZoneFS、ZNS-aware RocksDB。
   - **不足**：这些方案仅利用了 ZNS 的顺序写特性，但没有针对 compaction 操作进行深度优化，无法充分挖掘 ZNS 的潜力。

3. **静态 zone 分配**：
   - 示例：简单地将 LSM-tree 的每一层映射到固定的 ZNS zone。
   - **不足**：静态分配无法动态适应数据热度和 compaction 的复杂行为，导致资源利用率低下。

### 4. 核心 Insight
论文的核心 insight 是：
- **将 compaction-aware 的动态 zone 分配策略引入到 LSM-tree 中**。通过动态分配和迁移 zone，使得 compaction 操作能够以最小的 I/O 开销完成，同时最大化利用 ZNS SSD 的顺序写特性。

---

## 架构设计图

以下是论文提出的系统架构图，使用 Mermaid 语法绘制，展示了系统的主要组件及其交互方式：

```mermaid
flowchart TD
    subgraph LSM-Tree 层级结构
        A[MemTable]
        B[SSTable (Level 0)]
        C[SSTable (Level 1)]
        D[SSTable (Level N)]
    end

    subgraph ZNS SSD
        E[Zone Group 1]
        F[Zone Group 2]
        G[Zone Group N]
    end

    subgraph Compaction Manager
        H[Zone Allocation Policy]
        I[Compaction Scheduler]
    end

    A --> B
    B --> C
    C --> D
    D --> |顺序写入| E
    D --> |顺序写入| F
    H --> I
    I --> |动态分配| E
    I --> |动态分配| F
```

### 关键流程图（论文方案 vs 传统方案）

```mermaid
flowchart TD
    subgraph 传统方案
        X1[将 SSTable 写入 SSD]
        X2[触发 compaction]
        X3[读取/重写大范围数据]
        X4[写入新 SSTable]
    end
    
    subgraph 论文方案
        Y1[将 SSTable 写入 ZNS zone]
        Y2[触发 compaction]
        Y3[读取/合并小范围数据]
        Y4[动态分配新 zone]
        Y5[写入新 SSTable]
    end

    X1 --> X2 --> X3 --> X4
    Y1 --> Y2 --> Y3 --> Y4 --> Y5
```

---

## 核心设计与技术贡献

论文的设计围绕如何在 ZNS SSD 上实现高效的 LSM-tree compaction，提出了一套 compaction-aware 的动态 zone 分配策略。以下是详细技术分析：

### 整体架构
- **核心组件**：
  1. **MemTable**：内存中的写缓冲区。
  2. **SSTable**：磁盘上的 LSM-tree 数据，分层存储。
  3. **Compaction Manager**：
     - **Zone Allocation Policy**：负责动态分配和释放 ZNS zone。
     - **Compaction Scheduler**：根据 LSM-tree 的 compaction 请求，优化 zone 的分配和数据迁移。
  4. **ZNS SSD**：提供顺序写的存储介质，划分为若干 zone。

- **数据流和控制流**：
  - 数据流：从 MemTable 写入到 SSTable，最终存储在 ZNS SSD 的 zone 中。
  - 控制流：Compaction Manager 根据实时 I/O 状态和 zone 的可用性，调整 zone 的分配策略。

### 关键技术点

1. **动态 zone 分配**
   - **挑战**：ZNS SSD 的 zone 写入必须是顺序的，且 zone 的大小和数量有限，如何在 compaction 中高效利用 zone？
   - **方案**：论文提出了一种基于数据热度和 zone 可用性的动态分配策略：
     - 热数据优先分配到独立的 zone，减少频繁 compaction 的影响。
     - 冷数据共享 zone，最大化空间利用率。
   - **设计权衡**：
     - **优点**：显著减少了 compaction 的写放大和 I/O 放大。
     - **缺点**：需要额外的元数据管理开销。

2. **Compaction-aware 的 zone 合并**
   - **挑战**：在 compaction 中，数据需要从一个 zone 读取、合并后写入另一个 zone，如何减少这种操作的开销？
   - **方案**：在 compaction 开始前，预测目标 zone 的大小和写入量，提前预分配合适的 zone，减少 zone 切换的开销。
   - **设计权衡**：
     - **优点**：降低了写入路径的随机性。
     - **缺点**：需要引入预测模型，可能存在误差。

3. **分层优化**
   - **挑战**：不同层的 SSTable 特性不同（如大小、热度），如何设计适合的 zone 分配策略？
   - **方案**：论文采用了分层优化策略：
     - Level 0：高频写入，分配独立 zone。
     - Level N：低频 compaction，允许 zone 共享。
   - **设计权衡**：
     - **优点**：针对不同层级的特性，优化了资源分配。
     - **缺点**：实现复杂度较高。

### 创新点总结
- **动态 zone 分配策略**：首次将 compaction-aware 的动态分配引入 ZNS SSD。
- **层级优化策略**：根据 LSM-tree 不同层的特点，设计差异化的 zone 分配方案。
- **写放大最小化**：通过顺序写和 zone 预测，显著降低写放大。

---

## 实验评估亮点

### 实验环境和基准
- **硬件**：基于 Samsung PM1731a 的 ZNS SSD。
- **基准测试**：YCSB（Yahoo Cloud Serving Benchmark）和 sysbench。
- **对比方案**：
  - RocksDB（传统 SSD）
  - ZNS-aware RocksDB（静态 zone 分配）
  - 论文方案（动态 zone 分配）

### 性能数据
- **写放大**：相比 RocksDB，写放大减少了 **40%-60%**。
- **I/O 吞吐量**：相比静态分配，提升了 **35%**。
- **设备寿命**：ZNS SSD 的磨损均衡度提升了 **25%**。

### 实验结论
实验结果证明，论文提出的动态 zone 分配策略显著改善了 compaction 的性能，并充分利用了 ZNS SSD 的特性。

---

## 与工业界的关联

### 类似实践
- **谷歌 Spanner**：类似地使用分区优化写入放大。
- **AWS Aurora**：采用日志型存储优化写性能。

### 落地挑战
- **复杂性**：动态分配算法的实现复杂度较高。
- **元数据管理**：需要维护大量 zone 的状态信息。

---

## 个人思考启发

### 值得学习的点
- 将硬件特性（ZNS）与软件优化（LSM-tree）深度结合。
- 动态分配策略的设计思想。

### 潜在局限与改进
- **局限**：依赖 ZNS SSD 的特性，通用性较差。
- **改进**：引入更智能的预测模型，提高分配的准确性。

### 对存储系统从业者的启示
- 硬件特性驱动软件设计的趋势越来越明显。
- 在设计分布式存储系统时，应更加关注 compaction 的优化策略。
