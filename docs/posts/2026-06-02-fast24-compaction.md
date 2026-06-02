---
date: 2026-06-02
categories:
  - 论文精读
  - FAST'24
tags:
  - ZNS SSD
  - LSM-tree
  - compaction
---

# 【论文精读】Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs

> **会议**: FAST'24 | **日期**: 2026-06-02
> **标签**: ZNS SSD, LSM-tree, compaction

# 深度分析：Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs

---

## 论文基本信息

- **标题**: Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs  
- **会议**: FAST'24 (File and Storage Technologies Conference)  
- **年份**: 2024  
- **研究方向**: 分布式存储系统、硬件优化、Key-Value Store、Log-Structured Merge Tree (LSM-tree)、Zoned Namespace SSD (ZNS SSD)。

这篇论文聚焦于如何优化基于LSM-tree的Key-Value Store在ZNS SSD上的性能表现，提出了一种面向压缩（Compaction-Aware）的区分配（Zone Allocation）技术，旨在解决ZNS SSD上传统存储系统在压缩和写放大问题上的性能瓶颈。

---

## 研究背景与动机

### 要解决的问题及其具体表现
现代存储系统中，Log-Structured Merge Tree (LSM-tree) 是一种广泛应用于Key-Value Store的存储结构，尤其适合高写入吞吐量的场景。然而，LSM-tree的主要性能瓶颈在于其压缩（Compaction）操作。压缩是指将多个层级的SSTable合并成更大的文件，以维持数据的排序性和减少查询开销。压缩操作涉及大量的随机读写，导致写放大的问题，进而影响存储性能。

随着ZNS SSD（Zoned Namespace SSD）技术的兴起，存储介质被划分为多个Zone，且每个Zone必须以顺序写入的方式操作。这种硬件特性与LSM-tree的压缩操作产生了冲突：在ZNS SSD上，LSM-tree的随机写会违反Zone的顺序写入约束，导致性能下降。此外，压缩操作会频繁地跨Zone移动数据，增加Zone管理的复杂性。

### 问题重要性与实际影响
- **写放大的负面影响**: 写放大会加速SSD的磨损，降低设备寿命，同时影响系统的总体性能。
- **ZNS SSD的潜力未被充分利用**: ZNS SSD提供了显著的顺序写入优化潜力，但传统LSM-tree算法难以适配其设计，导致性能未能最大化。
- **数据管理复杂性**: LSM-tree的层级结构与ZNS SSD的区管理机制在设计理念上存在天然冲突，对数据迁移、压缩以及Zone分配提出了额外的挑战。

### 现有方案与不足
1. **传统LSM-tree设计**:
   - 随机写操作与压缩过程无法适配ZNS SSD的顺序写入约束。
   - Zone分配策略不考虑压缩操作的影响，导致Zone的过早填满或频繁回收。
   - 写放大问题依然严重，整体性能表现差。

2. **基于ZNS SSD的优化方案**:
   - 部分研究尝试将LSM-tree的写入行为转化为顺序写入以适配ZNS SSD，例如通过显式的日志分区。
   - 现有的区分配策略更多关注顺序写入，而忽略了压缩操作的特性，导致压缩时频繁访问多个Zone，增加额外开销。

### 论文核心 insight
论文的核心洞见是：**压缩操作在LSM-tree中占据了大量的存储系统资源开销，其行为与ZNS SSD的区管理高度相关。因此，如果在设计Zone分配策略时，能够充分考虑压缩行为，则可以显著减少写放大，提高系统性能，延长设备寿命。**

通过将压缩行为纳入Zone分配决策，并设计一种动态、可预测的Zone管理策略，该论文提出了一种兼具写入效率和压缩性能的解决方案。

---

## 架构设计图

以下是论文中提出的系统架构图和关键操作流程图：

### 核心架构图
```mermaid
graph TD
    subgraph 系统核心架构
        A[基于LSM-tree的KV存储] --> B[Compaction-Aware Zone Allocator]
        B --> C[ZNS SSD管理模块]
        C --> D[硬件接口]
        A --> E[写缓冲区 (Memtable)]
        E --> F[顺序写入到ZNS Zone]
        F --> G[数据分布预测模型]
        G --> B
    end
    B -- 控制流 --> C
    F -- 数据流 --> C
```

### 操作流程图
```mermaid
flowchart TD
    subgraph 传统方案
        A1[LSM-tree写入数据到Memtable]
        A2[Memtable刷写到SSTable]
        A3[进行压缩操作]
        A4[随机写入多个Zone]
        A5[触发Zone回收]
        A1 --> A2 --> A3 --> A4 --> A5
    end
    subgraph 论文方案
        B1[LSM-tree写入数据到Memtable]
        B2[根据数据分布预测模型分配Zone]
        B3[顺序写入分配的Zone]
        B4[压缩操作基于Zone分组]
        B5[减少跨Zone数据移动]
        B1 --> B2 --> B3 --> B4 --> B5
    end
```

---

## 核心设计与技术贡献

### 整体架构
论文中的系统主要由以下几个核心组件构成：
1. **LSM-tree Key-Value Store**: 提供了标准的LSM-tree存储结构，包括Memtable和多层SSTable。
   - **职责**: 承载用户的写入和查询请求，负责将数据按键值进行排序并存储。
   - **交互**: LSM-tree将数据写入Memtable，并最终通过刷写和压缩操作存储到ZNS SSD中。
   
2. **Compaction-Aware Zone Allocator**: 论文提出的核心组件，用于动态管理Zone的分配策略。
   - **职责**: 根据压缩操作的特点，预测数据分布并动态调整Zone分配策略，以最小化写放大和跨Zone数据迁移。
   - **交互**: 与LSM-tree和ZNS SSD管理模块交互，决定数据写入的目标Zone。

3. **ZNS SSD管理模块**: 管理ZNS SSD的Zone状态，负责顺序写入以及Zone回收。
   - **职责**: 确保数据写入时遵循ZNS SSD的顺序写入约束，执行Zone回收操作。

### 关键技术点详解

#### 技术点1：Compaction-Aware Zone Allocation
1. **要解决的子问题**: 如何根据压缩操作的特点设计Zone分配策略，减少跨Zone的数据移动和写放大。
2. **设计方案**:
   - 引入一个数据分布预测模型，基于历史数据和当前写入模式预测压缩操作将影响的Zone。
   - 根据预测结果提前分配Zone，确保相关数据写入同一个Zone或尽可能减少跨Zone操作。
   - 定期调整分配策略以适应动态负载和数据分布变化。
3. **设计权衡（trade-off）**:
   - 优点: 有效减少了写放大，同时降低了Zone回收的频率。
   - 缺点: 增加了预测模型的计算和维护成本，可能会对极度动态的负载场景不够敏感。
4. **与现有技术的区别**: 传统方案通常基于简单的顺序写入策略，不考虑压缩操作对Zone分配的影响，而该方案通过预测和动态分配，大幅优化了压缩性能。

#### 技术点2：Zone Grouping for Compaction
1. **要解决的子问题**: 压缩操作可能需要访问多个Zone，导致跨Zone的数据移动开销。
2. **设计方案**:
   - 将相邻的Zone逻辑分组，确保压缩操作尽可能在同一组内完成。
   - 在进行压缩时，优先选择数据集中度较高的Zone组，避免跨组操作。
   - 设计了组间数据迁移的机制，仅在必要时进行跨组操作。
3. **设计权衡（trade-off）**:
   - 优点: 减轻了压缩操作的跨Zone数据迁移开销，提升了写入和压缩效率。
   - 缺点: 分组方案在极度分散的数据写入场景中可能需要额外的优化。
4. **与现有技术的区别**: 此方案将Zone逻辑分组，与传统的单Zone管理方式相比，显著减少了跨Zone的随机写入开销。

#### 技术点3：动态Zone回收与重用
1. **要解决的子问题**: 如何减少Zone回收带来的额外开销，同时避免Zone的过早填满。
2. **设计方案**:
   - 引入一种动态回收策略，根据Zone的写入负载和生命周期动态选择回收时机。
   - 在回收时优先选择低利用率的Zone，减少对高利用率Zone的干扰。
3. **设计权衡（trade-off）:
   - 优点: 延长了ZNS SSD的使用寿命，同时提升了写入性能。
   - 缺点: 回收策略需要额外的元数据管理开销。
4. **与现有技术的区别**: 传统方案通常采用固定的回收策略，而该方法根据实际负载动态调整，更加智能化。

### 创新点总结
- **核心创新**: 通过将压缩操作的特性与Zone分配和管理结合起来，解决了ZNS SSD上LSM-tree的适配问题。
- **为何之前没人做**: ZNS SSD的技术相对较新，且多数研究集中于顺序写入优化，而忽视了压缩操作的影响。

---

## 实验评估亮点

### 实验环境和基准
- 使用了模拟ZNS SSD的硬件环境和主流的LSM-tree Key-Value Store（如RocksDB）作为基准。
- 评估指标包括写放大（Write Amplification）、吞吐量（Throughput）、Zone回收频率等。

### 对比的baseline系统
1. **原生RocksDB**: 无任何ZNS SSD优化的传统LSM-tree实现。
2. **顺序写入优化RocksDB**: 现有基于ZNS SSD的优化方案。

### 关键性能数据
- **写放大**: 减少了40%-60%的写放大，与baseline相比显著降低了存储压力。
- **吞吐量**: 提升了约30%-50%的写入吞吐量。
- **Zone回收频率**: 降低了回收操作的触发频率，减少了回收带来的性能损耗。

### 实验结论
论文证明了其方案能够显著减少写放大，提升存储效率，并充分利用ZNS SSD的优势，为基于LSM-tree的Key-Value Store在ZNS SSD上的设计提供了新的方向。

---

## 与工业界的关联

### 类似实践
- **RocksDB on ZNS SSD**: Facebook已经开始研究如何将RocksDB迁移到ZNS SSD，部分优化方案与论文提出的顺序写入策略类似。
- **Log-structured file systems (LFS)**: 类似的日志结构化文件系统设计在ZNS SSD上获得了显著的性能提升。

### 工业落地可行性
- **借鉴点**: 数据分布预测和动态Zone分配策略可直接应用到现有的工业级Key-Value Store中。
- **工程挑战**: 需要额外计算资源进行预测模型训练；此外，动态Zone管理可能影响存储系统的稳定性，需进行大量测试和调优。

---

## 个人思考启发

### 值得学习的点
- **创新的视角**: 从压缩操作的角度重新设计Zone分配策略，提供了一个全新的优化思路。
- **设计权衡的清晰分析**: 每个技术点都详细考虑了性能、复杂性与实际部署的影响。

### 局限性与可改进
- **局限性**: 数据分布预测模型可能对工作负载的多样性不够敏感；Zone分组策略在极度分散的写入场景中可能失效。
- **改进方向**: 可以结合机器学习进一步优化数据分布预测模型，提高动态适应性。

### 对存储系统从业者的启示
- 硬件特性驱动存储系统优化是未来的一大趋势，存储系统设计需要更加紧密地结合硬件特性。
- 在设计存储系统时，应关注压缩、回收等系统内隐性开销，并探索针对性优化方案。

这篇论文展示了如何在硬件与软件结合的方向上进行创新，对于存储系统设计人员来说是一个值得深入研究的案例。
