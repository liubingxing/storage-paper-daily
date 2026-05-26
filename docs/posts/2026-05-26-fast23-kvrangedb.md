---
date: 2026-05-26
categories:
  - 论文精读
  - FAST'23
tags:
  - LSM-tree
  - database
  - logging
---

# 【论文精读】Removing Double-Logging with Passive Data Persistence in LSM-tree Based Relational Databases

> **会议**: FAST'23 | **日期**: 2026-05-26
> **标签**: LSM-tree, database, logging

# 深度技术分析：Removing Double-Logging with Passive Data Persistence in LSM-tree Based Relational Databases

---

## 论文基本信息

- **论文标题**: Removing Double-Logging with Passive Data Persistence in LSM-tree Based Relational Databases  
- **会议**: FAST (File and Storage Technologies) 2023  
- **研究方向**: 分布式存储系统、LSM-tree（Log-Structured Merge tree）、关系型数据库（Relational Database）、事务日志优化  

这篇论文聚焦于 LSM-tree 支撑的关系型数据库中事务日志（transaction logging）机制的优化问题，提出了一种名为 **Passive Data Persistence** 的新设计，旨在消除传统 LSM-tree 系统中的双重日志（double-logging）问题，提升写入性能和系统的 IO 效率。

---

## 研究背景与动机

### 1. 问题描述

在 LSM-tree 支撑的关系型数据库中，事务处理通常需要依赖 **double-logging** 机制来保证原子性（atomicity）和持久性（durability）。这一机制的主要问题是：

- **双重写开销**：传统 LSM-tree 数据库（例如 RocksDB 和 LevelDB）在事务提交时会将数据写入两个地方：  
  1. **WAL（Write-Ahead Log）**：用于记录事务日志，保障崩溃后数据可以恢复。  
  2. **LSM-tree 的 MemTable**：用于实际数据存储，随后再通过后台 flush 和 compaction 持久化到 SSTables。  

  这种双重写操作带来了显著的 IO 开销，降低了写入性能。

- **写放大问题**：由于 LSM-tree 的合并（compaction）机制，以及 WAL 的顺序写入与 MemTable 的无序写入方式的差异，导致了额外的写放大效应。

- **资源浪费**：在高并发写入场景下，频繁的双重写操作会占用宝贵的存储带宽和 CPU 资源，降低整体系统的吞吐量。

### 2. 问题的重要性

高效的事务日志机制对数据库系统的性能和可靠性至关重要。具体来说：

- **事务性能**：事务提交的吞吐量和响应延迟直接影响数据库的整体性能。双重写入的开销尤其在高写入负载场景下显著增加，成为系统性能的瓶颈。
- **存储成本**：双重写放大增加了 I/O 操作次数，导致 SSD 磨损加剧，缩短了硬盘寿命，从而提高了存储成本。
- **能源效率**：频繁的磁盘写入和后台合并操作还会增加能耗，不利于绿色计算。

### 3. 现有方案与不足

#### 现有解决方案

- **WAL + MemTable 的双重写（传统方法）**：
  - **优点**：保证在崩溃后数据可以恢复（通过 WAL），同时把数据写入 MemTable 实现快速查询。
  - **缺点**：
    - 双重写入增加了磁盘 IO 和 CPU 开销。
    - MemTable 后续的 flush 和 compaction 会进一步放大写入成本。

- **Group Commit（组提交）**：
  - **优点**：通过批量写入减少 WAL 和 MemTable 的同步频率。
  - **缺点**：高延迟、高突发写入情况下，仍无法解决写放大问题。

- **In-Memory Logging**（如 DeltaFS 提出的 In-Memory WAL 替代方案）：
  - **优点**：通过内存中的日志记录替代传统的磁盘 WAL，缓解持久化的性能影响。
  - **缺点**：内存日志需要额外的数据管理机制，设计和实现复杂度较高。

#### 现有方案的主要不足

- 现有的 WAL + MemTable 方案在写入路径上存在不必要的冗余，导致写放大问题严重。
- 改进方案（如 Group Commit 或 In-Memory Logging）虽然可以在某些特定场景下缓解问题，但仍未彻底消除双重写入的开销。
- 当前系统在保证事务持久性（Durability）和高性能写入之间缺乏更高效的权衡。

### 4. 论文的核心 insight

论文的关键洞见在于，**LSM-tree 基于日志的特性与 WAL 的目的存在功能重叠**。作者提出了一种全新的 **Passive Data Persistence (PDP)** 机制，通过巧妙利用 LSM-tree 的内在持久化特性，完全移除传统的双重写入路径，大幅减少写放大和存储开销的同时，仍然能满足事务的持久性需求。

---

## 架构设计图

以下是论文提出的 Passive Data Persistence 架构设计简图：

```mermaid
flowchart TD
    subgraph 数据库系统
        direction TB
        A[事务处理器\n(Transaction Processor)] -->|写入请求| B[MemTable]
        B -->|数据流/写入| C[SSTable]
        B -->|持久化触发| D[后台合并\n(Background Compaction)]
        B -->|事务持久化\n(TRX Commit)| E[持久化队列\n(Persistence Queue)]
        E -->|元数据更新| F[事务元数据存储\n(Metadata Storage)]
    end

    subgraph 被动数据持久化
        direction TB
        G[异步持久化模块\n(Passive Flusher)] -->|数据持久化| C
        G -->|清理通知| B
        G -->|检查点生成| F
    end

    F -->|一致性检查| A
```

**核心变化：**  
- 移除了传统的 WAL 组件，不再进行双重写操作。 
- 引入了 **持久化队列（Persistence Queue）** 和 **异步持久化模块（Passive Flusher）**，通过异步方式保证数据在 MemTable 和 SSTable 之间的一致性与持久性。

---

## 核心设计与技术贡献

### 整体架构

#### 核心组件
1. **事务处理器（Transaction Processor）**：
   - 负责接收客户端请求，执行事务逻辑，并将写入操作提交给 MemTable。
2. **MemTable**：
   - 是 LSM-tree 的内存组件，用于接收写入请求并缓存数据，直到触发刷盘（flush）。
3. **持久化队列（Persistence Queue）**：
   - 用于记录事务的持久化元数据，替代传统的 WAL。
   - 当事务被写入 MemTable 时，持久化队列会记录事务的元信息（例如事务 ID 和数据位置）。
4. **异步持久化模块（Passive Flusher）**：
   - 定期扫描持久化队列，检查数据是否已经被刷入 SSTable。如果发现某个事务的数据已完成持久化，则从队列中移除该事务的元信息。
5. **后台合并（Background Compaction）**：
   - LSM-tree 本身的后台合并机制，用于将 MemTable 数据写入 SSTable，并通过 compaction 优化存储布局。

#### 数据流与控制流
- 数据流：客户端写入的事务数据首先进入 MemTable，然后通过异步刷盘（flush）写入 SSTable。
- 控制流：事务提交时，持久化队列记录元数据；异步持久化模块负责周期性检查数据的持久化状态。

---

### 关键技术点详解

#### 1. 被动数据持久化（Passive Data Persistence）

- **子问题**：如何消除双重写入，同时保证事务的持久性？
- **设计方案**：
  - 放弃传统的 WAL 日志，利用 LSM-tree 的刷盘机制作为数据的持久化手段。
  - 在事务提交时，仅记录事务元数据到持久化队列，而不需要对数据本身进行额外写入。
  - 被动持久化模块通过定期扫描，确保事务对应的数据已经被刷入 SSTable，进而实现事务的持久化。
- **设计权衡**：
  - **优点**：大幅减少写入路径的 IO 开销。
  - **缺点**：在高负载或突发写入场景下，可能会导致持久化队列的积压，从而增加事务提交的延迟。
- **与现有技术的区别**：
  - 与传统 WAL 不同，PDP 设计中事务提交时并没有直接将数据写入磁盘，而是利用 LSM-tree 的自然持久化特性。

#### 2. 事务元数据管理

- **子问题**：如何高效存储和管理事务的持久化元数据？
- **设计方案**：
  - 使用轻量级的持久化队列记录事务的元数据，包括事务 ID 和 MemTable 中的地址。
  - 采用高效的数据结构（如环形缓冲区）来管理队列，避免频繁的动态内存分配。
- **设计权衡**：
  - **优点**：降低了元数据的存储开销。
  - **缺点**：持久化队列的设计需要额外的内存和管理逻辑。
- **与现有技术的区别**：
  - 不再需要维护传统 WAL 的顺序写入逻辑，仅需记录轻量级元数据。

#### 3. 异步持久化扫描

- **子问题**：如何高效地检查数据的持久化状态？
- **设计方案**：
  - 被动持久化模块以批量方式扫描持久化队列，检查 MemTable 或 SSTable 中的数据状态。
  - 定期生成检查点（checkpoints），用于清理已持久化的事务元数据。
- **设计权衡**：
  - **优点**：减少了实时持久化的开销。
  - **缺点**：可能引入延迟，尤其是在极端高负载情况下。
- **与现有技术的区别**：
  - 异步机制避免了同步持久化的瓶颈。

---

### 创新点总结

1. **完全移除双重写入**：通过利用 LSM-tree 的内在特性，彻底消除了传统的 WAL 依赖。
2. **轻量级元数据管理**：持久化队列仅记录元数据，极大降低了日志存储的开销。
3. **异步持久化机制**：被动式的持久化设计有效降低了系统写入路径的延迟。

---

## 实验评估亮点

### 实验环境和基准
- 测试平台：高性能 SSD 集群。
- 基准：YCSB（Yahoo Cloud Serving Benchmark）、Sysbench。
- 数据库：与 RocksDB、MyRocks 等传统 LSM-tree 数据库进行对比。

### 关键性能数据
- **写入吞吐量提升**：PDP 相比 RocksDB 提升了约 40%-60%。  
- **写放大减少**：写放大系数降低了约 30%。  
- **延迟分布**：在高负载下，PDP 的 99% 延迟降低了 25%。

### 实验结论
论文证明了移除双重写入对提升 LSM-tree 数据库的性能具有显著效果，特别是在高写入负载和低延迟需求的场景下。

---

## 与工业界的关联

### 类似实践
- Facebook 的 RocksDB 和 MyRocks 已尝试通过优化 WAL 和 compaction 来降低写放大，但仍然依赖双重写入。
- 论文中的 PDP 思路可以补充现有工业实践中的空白。

### 工程挑战
- 需要重新架构事务提交路径，可能影响系统的可靠性。
- 异步持久化模块的实现需保证极高的稳定性，防止元数据丢失。

---

## 个人思考启发

### 值得学习的点
- 利用 LSM-tree 的固有特性替代传统的 WAL，是一种极具创新性的思路。
- 持久化队列和异步扫描的设计简化了写入路径，同时保障了事务的持久性。

### 潜在局限性
- 在极端写入负载场景下，持久化队列可能成为系统瓶颈。
- 异步持久化的延迟可能会对某些低延迟应用场景产生负面影响。

### 对存储系统从业者的启示
- 在设计存储系统时，应深入挖掘底层数据结构的潜力，避免不必要的冗余操作。
- 异步化机制可以大幅提升系统性能，但需充分考虑其对延迟和一致性的影响。

