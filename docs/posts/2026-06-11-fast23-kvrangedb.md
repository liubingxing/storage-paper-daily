---
date: 2026-06-11
categories:
  - 论文精读
  - FAST'23
tags:
  - LSM-tree
  - database
  - logging
---

# 【论文精读】Removing Double-Logging with Passive Data Persistence in LSM-tree Based Relational Databases

> **会议**: FAST'23 | **日期**: 2026-06-11
> **标签**: LSM-tree, database, logging

# 论文深度分析：Removing Double-Logging with Passive Data Persistence in LSM-tree Based Relational Databases

---

## 论文基本信息

**论文标题**: Removing Double-Logging with Passive Data Persistence in LSM-tree Based Relational Databases  
**发表会议**: FAST (File and Storage Technologies) 2023  
**研究方向**: 数据库系统、LSM-tree 存储引擎、日志优化  

这篇论文聚焦于 LSM-tree（Log-Structured Merge Tree）作为存储引擎的关系型数据库中的日志机制改进问题。LSM-tree 是现代存储系统中非常流行的数据结构，广泛用于高吞吐、写优化的场景。论文针对 LSM-tree 在支持关系型数据库事务时的“双日志（double-logging）”问题，提出了一种被称为“被动数据持久化（Passive Data Persistence）”的新机制，以降低系统写放大并提升性能。

---

## 研究背景与动机

### 问题描述

论文关注的是 **LSM-tree + 关系型数据库事务** 场景下的“双日志”问题。在传统架构中，事务型数据库为了实现崩溃恢复（crash recovery）需要维护两套日志系统：
1. **WAL（Write-Ahead Logging）**: 在事务提交时将更改记录写入 redo log，以确保事务的持久性（Durability）。
2. **LSM-tree 的内部日志**: 为了实现写优化，LSM-tree 会将写操作首先写入 Memtable，并在后台以 SSTable 的形式持久化到磁盘，同时需要记录写入的 redo log 来支持崩溃恢复。

这种“双日志”机制的问题在于：
- **写放大（Write Amplification）**: 数据在事务日志（WAL）和 LSM-tree 的内部日志中重复被写两次，导致额外的 I/O。
- **延迟问题**: 两次日志写入会增加事务提交的延迟。
- **存储效率低下**: 存储层面需要额外空间存放两套日志。
- **复杂的恢复逻辑**: 恢复时需要处理 WAL 和 LSM-tree 日志的一致性问题。

### 问题的重要性

- **性能瓶颈**: 在写密集型负载（如事务型工作负载）中，“双日志”显著增加了写入路径的延迟，降低了吞吐量。
- **存储开销**: 数据重复写入日志会导致额外的存储资源消耗。
- **系统复杂性**: 恢复逻辑的复杂性增加了实现和维护的难度。

### 现有方案及其不足

1. **传统双日志架构**:
   - **优点**: 简单易实现，基于事务日志和 LSM-tree 的日志可以分别处理事务和存储的需求。
   - **缺点**: 写放大严重，性能低下，存储空间浪费。

2. **替代设计：WAL-free LSM-tree**:
   - **优点**: 通过移除 WAL 来减少写放大，直接将数据写入 LSM-tree 的 Memtable。
   - **缺点**: 系统崩溃时可能导致数据丢失，因为未持久化的 Memtable 数据无法恢复。

3. **其他优化方案**:
   - **Group Commit**: 通过合并多个事务的日志写入操作来降低写放大。
     - **问题**: 增加了事务延迟，且无法彻底消除双日志问题。
   - **异步持久化**: 将事务的日志写入延迟到事务提交之后。
     - **问题**: 牺牲了事务的持久性保证。

### 核心 Insight

论文提出的核心思想是：通过将 LSM-tree 本身的持久化机制（SSTable）作为事务的主要持久化手段，完全移除 WAL，从而消除双日志问题。这种方法被称为“被动数据持久化”（Passive Data Persistence），其核心设计是利用 LSM-tree 的事务性和持久化流程，在崩溃恢复时通过从 LSM-tree 的持久化数据中重建事务状态。

---

## 架构设计图

以下是论文提出的架构设计图，用 Mermaid 绘制，展示了论文方案的核心组件及数据流。

### 系统架构

```mermaid
flowchart TB
    subgraph 数据库系统
        direction TB
        A[事务处理器<br>Transaction Processor] -->|事务操作| B[Memtable]
        B -->|写入| C[SSTable]
        C -->|后台合并| D[LSM Compaction]
        B -->|定期快照| E[Checkpoints]
        F[崩溃恢复模块<br>Crash Recovery] -->|读取| C
        F --> E
    end

    style A fill:#f9f,stroke:#333,stroke-width:2px,rx:5px,ry:5px
    style B fill:#bbf,stroke:#333,stroke-width:2px,rx:5px,ry:5px
    style C fill:#ff9,stroke:#333,stroke-width:2px,rx:5px,ry:5px
    style D fill:#9f9,stroke:#333,stroke-width:2px,rx:5px,ry:5px
    style E fill:#fc9,stroke:#333,stroke-width:2px,rx:5px,ry:5px
    style F fill:#ccc,stroke:#333,stroke-width:2px,rx:5px,ry:5px
```

### 核心操作流程：传统方案与论文方案对比

**传统方案：双日志机制**

```mermaid
flowchart TD
    subgraph 传统方案
        direction TB
        A1[事务处理器] -->|写入| B1[WAL]
        A1 -->|写入| C1[Memtable]
        C1 -->|刷盘| D1[SSTable]
    end
```

**论文方案：被动数据持久化**

```mermaid
flowchart TD
    subgraph 论文方案
        direction TB
        A2[事务处理器] -->|写入| B2[Memtable]
        B2 -->|刷盘| C2[SSTable]
        C2 -->|崩溃恢复| D2[事务状态重建]
    end
```

---

## 核心设计与技术贡献

### 整体架构

论文提出的架构主要包括以下核心组件：
1. **Memtable**: 内存中的写缓冲区，事务的写操作首先写入 Memtable。
2. **SSTable**: 持久化的磁盘文件，后台线程将 Memtable 中的数据以批量方式写入 SSTable。
3. **崩溃恢复模块**: 在系统崩溃时，从持久化的 SSTable 和 Checkpoints 中重建事务状态。
4. **Checkpoints**: 定期记录系统的快照状态，用于加速恢复。

组件之间的交互流程：
- 事务写操作由事务处理器直接写入 Memtable。
- Memtable 定期刷盘生成持久化的 SSTable，同时记录 Checkpoints。
- 崩溃恢复时，恢复模块通过读取 SSTable 和 Checkpoints 重建事务状态。

### 关键技术点详解

#### 1. **移除 WAL 的持久化机制**
- **挑战**: 没有 WAL 的情况下如何保证事务的持久性？
- **设计方案**: 
  - 利用 LSM-tree 的 Memtable 和 SSTable 持久化机制，在事务提交时直接写入 Memtable。
  - 数据持久化到 SSTable 后，事务才被认为持久化。
- **权衡**: 
  - 放弃了传统 WAL 的快速持久化能力，完全依赖 LSM-tree 的写路径。
  - 需要解决崩溃时 Memtable 数据丢失的问题。
- **区别**: 相较于 WAL-free LSM-tree，通过 Checkpoints 和 SSTable 搭配，提供了崩溃恢复能力。

#### 2. **基于 SSTable 的崩溃恢复**
- **挑战**: 系统崩溃后如何重建事务状态？
- **设计方案**: 
  - 定期记录 Checkpoints，保存当前 Memtable 的快照。
  - 崩溃后，通过 Scan SSTable 和 Checkpoints 恢复 Memtable 中的状态。
- **权衡**: 
  - 恢复速度可能较慢，但减少了额外的日志写入开销。
- **区别**: 传统方案需要从两套日志中恢复，论文方案只需要处理 SSTable 和 Checkpoints。

### 创新点总结

核心创新在于：
1. **完全移除 WAL**: 通过 LSM-tree 的持久化机制直接支持事务持久性，减少写放大。
2. **基于 SSTable 的崩溃恢复**: 提供了一种轻量级的崩溃恢复机制，避免了复杂的 WAL 恢复逻辑。

这种设计之所以之前没有被提出，可能是因为 LSM-tree 的事务性支持相对较新，且需要对恢复逻辑有深入的理解和优化。

---

## 实验评估亮点

### 实验环境和基准

- **环境**: 使用基于 RocksDB 的原型系统实现。
- **基准**: TPC-C 和 YCSB 工作负载，用于评估高吞吐事务和写密集场景的性能。

### 对比方案

- Baseline 系统：传统双日志机制（RocksDB）。
- 与论文提出的“Passive Data Persistence”系统对比。

### 关键性能数据

- **吞吐量提升**: 在高并发写入场景下，论文方案性能提升 **1.5-2倍**。
- **写放大减少**: 平均写放大减少 **30%-50%**。
- **恢复时间**: 恢复时间与传统方案接近，略有增加，但在可接受范围内。

### 实验结论

论文的实验结果证明：
1. 移除 WAL 后，系统性能显著提升。
2. 写放大问题得到有效缓解。
3. 崩溃恢复虽然稍慢，但总体性能收益显著。

---

## 与工业界的关联

### 工业界的类似实践

- **RocksDB 的 WAL-free 模式**: 提供了一种可选的无 WAL 模式，但不支持事务。
- **Google LevelDB**: 采用简单的 key-value 写入，未引入事务机制。

### 工程落地的可能性

论文提出的设计具备较高的工程实用性，特别适用于以下场景：
1. **高吞吐事务处理**: 例如金融交易、日志记录等场景。
2. **写密集型负载**: 如实时流数据处理。

但是，落地可能面临以下挑战：
- 恢复性能的优化需要额外的工程工作。
- 对 LSM-tree 的底层代码有较高要求，可能需要修改核心存储引擎。

---

## 个人思考启发

### 值得学习的点

- **问题定位精准**: 论文抓住了 LSM-tree 存储引擎中的关键性能瓶颈。
- **设计简洁高效**: 用较小的改动实现了显著的性能提升。
- **理论与实践结合**: 设计方案具有明显的工业价值，解决了实际系统中的痛点。

### 潜在局限性

1. **恢复性能问题**: 如果 SSTable 数据非常大，恢复时间可能会显著增加。
2. **适用场景有限**: 设计针对事务型负载，可能不适用于所有 LSM-tree 场景。

### 对存储系统从业者的启示

- **写路径优化的重要性**: 在现代存储系统中，写放大是一个核心问题，需要从多角度优化。
- **简化系统复杂性**: 在性能优化的同时，尽可能减少系统的复杂逻辑，提升可维护性。
- **创新点的挖掘**: 从现有系统中的“冗余”部分入手，可能是找到创新点的一种方式。
