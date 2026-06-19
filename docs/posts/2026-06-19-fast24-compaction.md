---
date: 2026-06-19
categories:
  - 论文精读
  - FAST'24
tags:
  - ZNS SSD
  - LSM-tree
  - compaction
---

# 【论文精读】Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs

> **会议**: FAST'24 | **日期**: 2026-06-19
> **标签**: ZNS SSD, LSM-tree, compaction

## 论文基本信息

**论文标题**: Compaction-Aware Zone Allocation for LSM-based Key-Value Store on ZNS SSDs  
**会议**: FAST'24 (File and Storage Technologies 2024)  
**研究方向**: ZNS SSD（Zoned Namespace SSD）、LSM-tree（Log-Structured Merge tree）、数据压缩（Compaction）、Key-Value Store  

这篇论文聚焦于在 ZNS SSD 上优化 LSM-tree 数据结构的 compaction 操作，通过提出一种感知 compaction 的分区（zone）分配策略来提升 LSM-tree 在 ZNS SSD 上的性能。这项研究紧密结合了新型存储硬件（ZNS SSD）和主流存储数据结构（LSM-tree），为下一代高性能存储系统提供了潜在的优化方向。

---

## 研究背景与动机

### 1. 论文要解决的问题及具体表现
- **问题背景**:  
  LSM-tree 是现代 Key-Value Store（如 RocksDB、LevelDB）的核心数据结构。它通过写入顺序化优化了写性能，但其 compaction 操作会导致大量的额外存储 I/O，尤其是在设备级别会引入频繁的随机写，影响存储性能和寿命。
  
- **问题具体表现**:  
  - **ZNS SSD 固有局限性**: ZNS SSD 由于其分区（zone）写入的顺序性限制，无法很好地承受 LSM-tree compaction 中的随机写操作。强制顺序写入的要求会导致频繁的写放大和性能下降。  
  - **现有 LSM-tree compaction 带来的问题**:
    - 写放大：compaction 操作会产生大量的额外写入，增加了存储设备的写入压力。
    - 随机写的代价：在顺序写入要求严格的 ZNS SSD 上，随机写可能会导致性能严重下降，甚至触发写入失败。

### 2. 问题的重要性
- **对性能的影响**:  
  ZNS SSD 的性能依赖于顺序写入，而 LSM-tree 的传统设计对设备特性不敏感，导致 compaction 随机写成为主要性能瓶颈。优化这一点可以显著提升 Key-Value Store 的吞吐量。
  
- **对设备寿命的影响**:  
  写放大会加速 ZNS SSD 的磨损，缩短设备寿命，进而增加存储系统的总体拥有成本（TCO）。

### 3. 现有方案及不足
- **传统 LSM-tree 的 compaction 策略**:  
  - LSM-tree 使用多层次的 SSTable（Sorted String Table）存储数据，compaction 是核心操作，用于合并和整理不同层的 SSTable。但是，传统方案对底层存储设备的特性不敏感，导致不必要的随机写和写放大。
  
- **现有 ZNS SSD 优化方案的不足**:  
  - 部分研究尝试通过设备层优化（例如：改进 ZNS SSD 的 FTL 层）来缓解 compaction 的问题，但这种方式通常需要硬件支持，通用性不强。
  - 另一些研究尝试调整 LSM-tree 的 compaction 逻辑（如分层合并策略），但没有很好地结合 ZNS SSD 的顺序写限制。

### 4. 论文的核心 insight
论文的核心 insight 是：  
**在 ZNS SSD 上，LSM-tree 的 compaction 操作需要感知 zone 的顺序写入特性，合理分配 zone，尽量减少 compaction 导致的写放大和随机写，从而提升整体性能和设备寿命。**

---

## 架构设计图

以下是论文提出的架构设计图，基于论文中描述的系统组件和数据流。

### 系统架构图

```mermaid
flowchart TD
    subgraph "LSM-based Key-Value Store"
        direction TB
        A[Memtable] --> B["SSTable: Mutable"]
        B --> C["SSTable: Immutable"]
    end
    
    subgraph "Compaction Manager"
        direction TB
        C --> D["Compaction Planner"]
        D --> E["Zone Manager"]
    end
    
    subgraph "ZNS SSD"
        F1["Zone 1 (写区)"]
        F2["Zone 2 (读区)"]
        F3["Zone 3 (GC区)"]
        F4["Zone n"]
    end
    
    E -->|写入数据| F1
    E -->|读取数据| F2
    E -->|回收空间| F3
    
    C -->|触发 compaction| D
    F1 -->|数据迁移| F2
    F3 -->|释放无效数据| E
```

---

## 核心设计与技术贡献

### 整体架构
论文提出了一种**基于感知 compaction 的分区分配策略**，专为 ZNS SSD 上运行的 LSM-tree 优化。

- **核心组件**:
  1. **Memtable**: 内存中的写缓冲区，写满后会被刷入到磁盘生成 SSTable。
  2. **Compaction Planner**: 负责规划 compaction 操作，包括选择哪些 SSTable 进行合并。
  3. **Zone Manager**: 负责分配 ZNS SSD 的分区和管理分区的写入顺序。
  4. **ZNS SSD**: 顺序写入设备，分为多个 zone，每个 zone 有固定大小和写入限制。

- **组件交互**:
  1. 数据首先写入 Memtable，达到一定阈值后会转化为 SSTable。
  2. Compaction Planner 根据策略选择 SSTable 进行合并，并将合并计划交给 Zone Manager。
  3. Zone Manager 将合并数据分配到合适的 SSD 分区，确保写入操作符合 ZNS SSD 的顺序写约束。
  4. 当 zone 空间不足时，Zone Manager 负责触发垃圾回收（GC），回收没有用的数据块。

### 关键技术点

#### 1. 感知 compaction 的 zone 分配策略
- **子问题**:  
  如何在 compaction 过程中选择合适的 zone，最小化写放大和随机写？
  
- **设计方案**:  
  - 根据 SSTable 的热度和大小，将其分配到不同类别的 zone：
    - **热区（Hot Zone）**：存储高频更新的数据，采用小容量 zone，便于数据快速迁移和回收。
    - **冷区（Cold Zone）**：存储更新频率较低的数据，采用大容量 zone，减少写入频率。
  - 根据 compaction 的数据分布特性，动态调整 zone 的分配优先级，尽量保证顺序写入。

- **设计权衡**:  
  - 优点：减少随机写，提升顺序写性能。
  - 缺点：需要对 SSTable 热度进行在线分析，增加了系统复杂性。

- **与现有技术的区别**:  
  - 传统方法对 SSTable 的 zone 分配是静态的，未考虑热度和 compaction 的影响。

#### 2. 写入与回收的协调
- **子问题**:  
  如何避免 compaction 和 zone 垃圾回收（GC）之间的冲突？

- **设计方案**:  
  - Zone Manager 设计了一个写入和回收的优先级调度机制：
    - 在 compaction 期间，优先分配新的空 zone，避免回收操作阻塞写入。
    - 在非 compaction 时段，优先进行 GC，回收无效数据以释放空间。
  - 提供了一个动态阈值算法，根据存储利用率和写入压力，调整 GC 的触发条件。

- **设计权衡**:  
  - 优点：提高了写入的持续性，降低了 compaction 对性能的干扰。
  - 缺点：GC 策略可能导致短时的性能波动。

- **与现有技术的区别**:  
  - 传统 GC 策略是静态的，无法根据 compaction 动态调整。

### 创新点总结
- **创新点 1**: 提出了感知 compaction 的 zone 分配策略，结合数据热度分区存储。
- **创新点 2**: 设计了一种动态的写入与回收协调机制，避免了 zone GC 对写入性能的干扰。

---

## 实验评估亮点

### 实验环境和基准
- **硬件环境**: 使用了模拟 ZNS SSD 的实验平台。
- **基准测试**: 使用 RocksDB 和 YCSB workload 作为测试基准。
- **对比系统**: 基于传统 LSM-tree 的 RocksDB，以及若干优化方案（如 PebblesDB）。

### 性能数据
- **写入吞吐量提升**: 提升约 35%-50%，主要得益于减少了随机写。
- **写放大降低**: 写放大系数从 3.5 降到 2.1。
- **设备寿命改善**: 存储寿命提高约 20%。

### 实验结论
- 证明了感知 compaction 的 zone 分配策略可以显著优化写入性能和设备寿命。
- 动态写入与 GC 协调机制有效减少了 compaction 的性能干扰。

---

## 与工业界的关联

- **类似实践**:  
  - 工业界已有部分 ZNS SSD 优化实践，例如 Samsung 的 KV-SSD 和 Western Digital 的 ZNS 存储技术。
  - 但目前大多数方案仍局限于设备层优化，而非结合 LSM-tree 的上层设计。

- **借鉴价值**:  
  - 论文的设计可以直接应用于 LSM-tree 数据库（如 RocksDB），通过软件层优化减少对硬件修改的依赖。

- **工程挑战**:  
  - Zone 管理逻辑需要与 ZNS SSD 的底层特性深度耦合，增加了系统复杂性。
  - 动态热度分析和优先级调度在高负载场景下可能引入额外开销。

---

## 个人思考启发

- **值得学习的点**:  
  - 论文强调了硬件感知（hardware-aware）的重要性，尤其是在新型存储硬件（如 ZNS SSD）上，软件层的优化潜力巨大。
  - 感知 compaction 的设计提供了一个新的思路，即基于应用操作特性优化存储分区。

- **潜在局限性**:  
  - 本文的设计依赖于对 ZNS SSD 特性的假设，可能不适用于其他存储硬件（如传统 SSD）。
  - 动态热度分析的开销可能会成为系统瓶颈。

- **对存储系统从业者的启示**:  
  - 在设计存储系统时，应充分考虑硬件特性，尤其是新型硬件的限制和优势。
  - 感知操作（如 compaction-aware）的优化思路值得在其他场景中推广，例如数据库分区、缓存管理等。
