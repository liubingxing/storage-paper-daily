---
date: 2026-07-06
categories:
  - 论文精读
  - FAST'24
tags:
  - ZNS SSD
  - LSM-tree
  - compaction
---

# 【论文精读】Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs

> **会议**: FAST'24 | **日期**: 2026-07-06
> **标签**: ZNS SSD, LSM-tree, compaction

# 深度分析：Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs

## 论文基本信息

- **会议**: FAST (File and Storage Technologies)
- **年份**: 2024
- **研究方向**: 存储系统，侧重于将 LSM-Tree（Log-Structured Merge Tree）架构的 Key-Value 存储引擎优化用于 ZNS (Zoned Namespace) SSD 的数据管理和性能提升。

本论文主要关注如何在 ZNS SSD 上优化 LSM-Tree 的设计，提出了一种 "Compaction-Aware Zone Allocation" 的方法。其研究重点在于解决 LSM-Tree 在 ZNS SSD 上的 Zone 管理与 Compaction（压实）过程之间的性能冲突问题。

---

## 研究背景与动机

### 问题描述

传统的 LSM-Tree 被广泛应用于 Key-Value 存储引擎中（如 RocksDB、LevelDB 等），其核心在于通过写入友好、高速的日志结构来支持高写入吞吐量。然而，LSM-Tree 的设计依赖于传统块存储设备模型，而这一模型并不完全适用于 ZNS SSD。

**具体问题表现**：
1. **ZNS SSD 的独特存储模型**：
   - ZNS SSD 将存储设备划分为多个 Zone，每个 Zone 必须以顺序写入的方式操作，同时不支持随机写入和覆盖写。
   - 删除数据时，Zone 必须按整个区域进行 Reset 操作才能重新写入，导致高额的管理成本。

2. **LSM-Tree 的 Compaction 行为与 ZNS 特性冲突**：
   - LSM-Tree 的 Compaction 是一种核心操作，通过合并多个 SSTable 文件和删除过期/重复数据来保持查询效率。然而，Compaction 会产生大量的随机写入和删除操作，与 ZNS SSD 的顺序写入约束存在冲突。
   - 随机写入会导致写放大（Write Amplification）和 Zone 空间碎片化问题，从而降低 SSD 的使用寿命和性能。

3. **传统分区策略不适配 ZNS 场景**：
   - 现有 Key-Value 存储引擎（如 RocksDB）通常在块存储设备上分区存储数据，而在 ZNS SSD 上，Zone 的静态分配可能导致空间利用率低下，且无法有效支持动态的 Compaction 操作。

---

### 问题的重要性

- **性能瓶颈**: 随着 ZNS SSD 的普及，如何优化 LSM-Tree 以适应其存储模型成为存储系统设计的关键问题。如果不能解决 LSM-Tree 随机写入与 ZNS 的顺序写入模型的冲突，将导致系统性能严重下降。
- **写放大与寿命问题**: ZNS SSD 的写放大效应会直接影响其使用寿命，而传统 LSM-Tree 的 Compaction 操作可能进一步加剧写放大。
- **空间利用率低**: Zone 的不合理分配会导致存储空间和性能的浪费，降低整个系统的可用性。

---

### 现有方案及不足

1. **传统 LSM-Tree**:
   - 在传统块存储设备上表现良好，但其随机写入和频繁的文件合并操作与 ZNS 的顺序写入模型不匹配。
   - 在 ZNS SSD 上运行时，会导致高写入放大和 Zone 空间碎片化。

2. **静态 Zone 分配方案**:
   - 许多现有方法尝试为每个 LSM-Tree 层分配固定数量的 Zone，以减少管理复杂性。
   - 但这种静态分配方法无法适应动态的 Compaction 行为，可能导致 Zone 使用不均衡和空间浪费。

3. **全局 Zone 管理器**:
   - 也有工作试图通过全局 Zone 管理策略优化存储，但这些方法通常忽视了 LSM-Tree 的层级结构和 Compaction 特性，未能充分优化性能。

---

### 核心 Insight

本论文的核心思想在于：**LSM-Tree 的 Compaction 行为是数据写入模式的主要驱动因素，因此需要设计一种与 Compaction 紧密耦合的 Zone 分配策略，从而优化 ZNS SSD 的空间和性能利用率。**

---

## 架构设计图

以下是论文的核心架构设计图，用 Mermaid 绘制。

### 系统架构图

```mermaid
flowchart TD
    subgraph Key-Value 存储引擎
        A[写入请求] --> |键值对存储| B[MemTable]
        B --> C[SSTable 文件生成]
        C --> |顺序写入| D[WAL 日志]
        C --> |顺序写入| E[ZNS SSD]
    end
    
    subgraph ZNS SSD
        E --> F[Zone 1]
        E --> G[Zone 2]
        E --> H[Zone N]
    end
    
    subgraph Compaction-Aware Zone Allocation
        D --> I[Zone 分配器]
        E --> J[动态 Zone 管理器]
        I --> J
    end
```

### 关键操作流程图（传统方案 vs 论文方案）

#### 传统方案中的 Compaction 行为
```mermaid
flowchart TD
    A[触发 Compaction] --> B[合并多个 SSTables]
    B --> C[随机写入新 SSTable]
    C --> D[产生碎片化]
    D --> E[触发 Zone Reset]
```

#### 论文方案中的 Compaction-Aware Zone Allocation
```mermaid
flowchart TD
    A[触发 Compaction] --> B[动态分配新 Zone]
    B --> C[顺序写入合并后的 SSTable]
    C --> D[释放旧 Zone 空间]
    D --> E[减少 Zone Reset]
```

---

## 核心设计与技术贡献

### 整体架构

论文提出了一种 "Compaction-Aware Zone Allocation" 的方法，核心架构由以下几个主要部分组成：

1. **Zone 分配器**:
   - 根据 LSM-Tree 的层级结构和 Compaction 模式，动态分配合适的 Zone。
   - 确保每一层的 SSTable 都存储在优化的 Zone 上，减少 Zone 的碎片化。

2. **动态 Zone 管理器**:
   - 负责跟踪每个 Zone 的使用状态，包括已使用空间、剩余空间和有效数据比例。
   - 在 Zone 满时，决定是否触发 Reset 操作或将数据迁移到其他 Zone 中。

3. **Compaction 触发器**:
   - 监控 LSM-Tree 的写入行为，智能预测何时触发 Compaction。
   - 将 Zone 的状态纳入 Compaction 的决策过程中，优化数据的合并顺序和目标区域。

---

### 关键技术点

#### 1. **基于 Compaction 的动态 Zone 分配**

- **要解决的子问题**:
  - LSM-Tree 的 Compaction 过程需要频繁合并和重写数据，导致 ZNS SSD 的 Zone 容易出现碎片化和空间浪费。
  
- **设计方案**:
  1. 为每一层的 SSTable 分配特定的 Zone，通过分析每层 Compaction 的写入模式，动态调整 Zone 的大小和数量。
  2. Compaction 过程中，优先选择数据分布最为均匀的 Zone，以降低 Zone Reset 的频率。

- **设计权衡**:
  - **优势**: 通过动态调整 Zone 分配，显著减少了空间碎片化和写放大问题。
  - **劣势**: 需要额外的元数据管理开销，用于记录每个 Zone 的状态和数据分布。

- **与现有技术的区别**:
  - 传统方法通常采用静态 Zone 分配，无法适应动态的写入和 Compaction 行为。
  - 本方法通过结合 Compaction 的特性，实现了更高效的 Zone 利用。

---

#### 2. **Zone 状态感知的 Compaction 优化**

- **要解决的子问题**:
  - Zone 的写入和空间管理与传统磁盘不同，如何在 Compaction 过程中减少 Zone 的重置次数？

- **设计方案**:
  1. 在触发 Compaction 时，首先查询动态 Zone 管理器获取当前可用的 Zone 状态。
  2. 优先选择剩余空间最多、有效数据最少的 Zone 作为目标写入区域。
  3. 合并后的数据直接写入目标 Zone，避免写入到已有数据的 Zone 中。

- **设计权衡**:
  - **优势**: 减少了 Zone Reset 的频率，延长了 SSD 的使用寿命。
  - **劣势**: Compaction 的调度逻辑更复杂，可能增加一定的延迟。

- **与现有技术的区别**:
  - 传统方法忽略了 Zone 空间状态，导致 Compaction 操作可能引发不必要的 Zone Reset。
  - 论文方案通过感知 Zone 状态，优化了数据迁移和写入的决策。

---

### 创新点总结

- **动态 Zone 分配与管理**: 根据 LSM-Tree 的写入和 Compaction 行为动态调整 Zone 分配，解决了传统静态分配中的低效问题。
- **Compaction 感知优化**: 将 ZNS SSD 的 Zone 管理与 LSM-Tree 的核心操作（Compaction）深度结合，显著提高了性能和空间利用率。

这些设计之前未被提出的原因可能包括：
1. ZNS SSD 是一种较新的存储介质，相关研究尚处于早期阶段。
2. 动态 Zone 管理需要对 LSM-Tree 和底层存储设备有深入理解，开发难度较高。

---

## 实验评估亮点

### 实验环境和基准

- **硬件环境**: 使用了支持 ZNS 的现代 SSD 设备。
- **基线系统**: 对比了未优化的 RocksDB 和其他几种现有的 Zone 分配策略。
- **工作负载**: 使用 YCSB（Yahoo! Cloud Serving Benchmark）生成典型的 Key-Value 存储访问模式，包括写密集型和混合型负载。

---

### 关键实验结果

1. **写放大效应**:
   - 论文方案相比传统 RocksDB，写放大降低了 **40%-60%**。
   - 原因在于动态 Zone 分配减少了随机写入和碎片化。

2. **性能提升**:
   - 在写密集型工作负载中，吞吐量提升了 **20%-35%**，主要得益于减少了 Zone Reset 的开销。
   - 在混合型工作负载中，延迟降低了 **25%-40%**。

3. **空间利用率**:
   - 论文设计的 Zone Allocation 策略能够使 ZNS SSD 的存储利用率提高了 **15%-25%**，显著减少了未使用的空间。

---

## 与工业界的关联

### 类似工业实践

- **RocksDB on ZNS SSD**: Facebook 等公司已开始探索如何将 RocksDB 优化用于 ZNS SSD，但目前的方案仍主要基于静态 Zone 分配。
- **Log-Structured Filesystem**: 工业界的 log-structured 文件系统（如 F2FS）与论文提出的方法有相似之处，但它们并未针对 LSM-Tree 的特性进行优化。

---

### 工程落地挑战

- **复杂性**: 动态 Zone 分配和 Compaction 感知优化需要维护大量元数据，可能带来实现和维护的复杂性。
- **硬件依赖性**: 需要支持 ZNS 的硬件设备，可能限制了普及性。

---

## 个人思考启发

### 值得学习的点

- 将应用层逻辑（LSM-Tree）与底层硬件特性（ZNS SSD）深度结合的设计思想，为存储系统的性能优化提供了新方向。
- 动态资源管理的理念，能够有效减少硬件浪费。

### 潜在局限和改进

- 对于多租户场景，如何在多个 Key-Value 存储实例之间公平分配 Zone，仍需进一步研究。
- 动态分配策略可能引入额外的延迟，未来可以探索更轻量级的实现。

### 对从业者的启示

- 在设计存储系统时，应深入理解底层硬件特性，并根据具体场景量身定制优化方案。
- 随着 ZNS SSD 等新硬件技术的普及，工业界需要针对这些硬件特性开发新的存储引擎。
