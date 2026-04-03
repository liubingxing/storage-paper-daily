---
date: 2026-04-03
categories:
  - 论文精读
  - FAST'24
tags:
  - ZNS SSD
  - LSM-tree
  - compaction
---

# 【论文精读】Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs

> **会议**: FAST'24 | **日期**: 2026-04-03
> **标签**: ZNS SSD, LSM-tree, compaction

# 深度分析: Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs (FAST'24)

---

## 论文基本信息

- **标题**：Compaction-Aware Zone Allocation for LSM based Key-Value Store on ZNS SSDs  
- **会议**：FAST (File and Storage Technologies) 2024  
- **研究方向**：存储系统，重点关注 ZNS SSD 与 LSM-Tree 的结合优化  
- **关键词**：ZNS SSD（Zoned Namespace Solid State Drive）、LSM-Tree（Log-Structured Merge Tree）、Compaction（压缩）、Key-Value Store（键值存储）  

---

## 研究背景与动机

### 要解决的问题
这篇论文的核心问题是 **如何在 ZNS SSD 平台上优化基于 LSM-Tree 的 Key-Value 存储系统的性能**，特别是 **压缩（compaction）过程对性能和存储资源的影响**。具体来说，LSM-Tree 是许多现代 Key-Value 存储（如 RocksDB、LevelDB）的核心数据结构，但其在 ZNS SSD 上运行时会遇到如下问题：

1. **压缩导致的写放大（Write Amplification）**：  
   LSM-Tree 中通过多层结构和定期合并（compaction）来优化写入和查询性能。然而，压缩操作需要将多个 SSTable 合并后写回存储，导致了大量的读写放大（Write Amplification）。在 ZNS SSD 中，由于其分区写入顺序限制，这种写放大会进一步恶化。

2. **ZNS SSD 的分区管理限制**：  
   ZNS SSD 的分区（zone）要求写操作必须是顺序的，这与 LSM-Tree 的随机写入模式（如 compaction 过程中产生的写入）存在显著冲突。传统的 LSM-Tree 没有意识到底层硬件的分区特性，这会导致性能下降和频繁的重置（Zone Reset）操作。

3. **资源竞争问题**：  
   Compaction 的高 IO 开销与用户请求的 IO 会竞争有限的存储带宽。这种资源竞争在 ZNS SSD 上可能会更加恶化，导致用户请求的延迟大幅增加。

### 为什么问题重要？
- **性能瓶颈**：ZNS SSD 是一种新型存储设备，其设计目标是通过主机管理分区（zone）的方式减少 FTL 开销，提升 SSD 的性能和寿命。然而，如果上层系统（如 LSM-Tree）无法感知 ZNS 的底层特性，反而可能造成性能恶化，无法发挥硬件潜力。
- **写放大和设备寿命**：写放大会显著缩短 SSD 的寿命，并增加整体存储成本。
- **行业趋势**：随着 ZNS SSD 在企业存储系统（如分布式存储、数据库）中的逐步普及，如何高效利用其特性成为一个亟需解决的问题。

### 现有方案分析
目前，业界和学术界在 LSM-Tree 和 ZNS SSD 的结合上提出了一些优化方案，但仍存在明显不足：

1. **传统 LSM-Tree 系统（如 RocksDB、LevelDB）**：  
   - 不感知 ZNS 的分区特性，默认采用随机写入模式。  
   - 导致频繁的 Zone Reset 操作，浪费硬件性能和存储资源。  
   - 在压缩时，产生大量的写放大和性能抖动。

2. **ZNS 优化的 LSM-Tree（如 WiscKey-ZNS）**：  
   - 部分研究尝试通过将 LSM-Tree 的日志和数据分离到不同 ZNS 区域（zone）来优化性能。  
   - 但这些方案缺乏对 compaction 的深度优化，未能解决压缩过程中的写放大问题。

3. **通用的 ZNS SSD 调度方案**：  
   - 某些工作尝试设计通用的 ZNS SSD 分区管理策略，例如优先分配顺序写入区域，或动态调整分区策略。  
   - 然而，这些方案通常不针对特定的工作负载（如 LSM-Tree 的压缩），难以实现针对性的优化。

### 核心 Insight
论文的核心洞察是：  
**LSM-Tree 的 Compaction 过程与 ZNS SSD 的分区特性之间存在天然的矛盾，通过设计感知压缩行为的分区分配策略，可以显著减少写放大和性能抖动，从而提高系统的整体性能。**

具体来说：
- 重新设计 LSM-Tree 的 zone 分配策略，使其能够根据不同 SSTable 的生命周期和访问模式，将其数据分配到合理的 ZNS 分区中。
- 在压缩过程中，动态调整分区分配，避免频繁的 Zone Reset 操作。
- 通过感知底层硬件特性，最大化压缩的 IO 效率，同时最小化对用户请求的干扰。

---

## 架构设计图

以下是论文提出的系统架构图，描述了 Compaction-Aware Zone Allocation 的核心设计：

```mermaid
flowchart TD
    subgraph 主机系统
        A[应用程序] -->|用户请求| KVStore[Key-Value Store]
        KVStore -->|读写请求| LSMTree[LSM-Tree]
        subgraph LSMTree [LSM-Tree]
            MemTable[MemTable] --> SSTable[SSTables]
            SSTable -->|压缩| Compaction[Compaction 引擎]
        end
    end
    
    subgraph ZNS_SSD [ZNS SSD]
        ZoneAllocator[分区分配器] --> Z1[Zone 1]
        ZoneAllocator --> Z2[Zone 2]
        ZoneAllocator --> Z3[Zone 3]
    end
    
    LSMTree -->|分区分配策略| ZoneAllocator
    ZoneAllocator -->|数据写入| ZNS_SSD
```

---

## 核心设计与技术贡献

### 整体架构
论文提出了一种 **Compaction-Aware Zone Allocation (CAZA)** 策略，该策略通过动态感知 LSM-Tree 的压缩行为，优化 ZNS SSD 的分区分配。系统主要分为以下核心组件：
1. **MemTable 和 SSTable**：LSM-Tree 的基本组件，用于存储内存和磁盘上的数据。数据从 MemTable 刷新到磁盘后形成 SSTable。
2. **Compaction 引擎**：负责将多级 SSTable 合并为更高层级的 SSTable，同时删除无效数据。
3. **分区分配器（Zone Allocator）**：根据 SSTable 的生命周期和访问模式，将数据分配到 ZNS SSD 的不同分区。
4. **ZNS SSD**：包含多个分区（zones），每个分区支持顺序写入，且需要被重置才能进行重写。

数据流和控制流：  
- 用户请求通过 KVStore 写入 MemTable，随后刷新到磁盘形成 SSTable。  
- 在 SSTable 合并过程中，Compaction 引擎会与分区分配器通信，通过 CAZA 策略选择目标分区进行写入。分配器根据分区的状态和数据特性，动态调整分配方案。  
- 最终，数据依照分配策略写入 ZNS 的特定分区。

---

### 关键技术点

#### 1. 动态分区分配策略（Zone Allocation Strategy）
##### 子问题
ZNS SSD 要求数据写入必须是顺序的，且分区需要重置后才能重写。传统的 LSM-Tree 在压缩时会随机写入多个 SSTable，导致大量的 Zone Reset 操作和写放大。

##### 设计方案
论文提出了一种动态分区分配策略，具体包括：
- **生命周期感知分配（Lifetime-aware Allocation）**：根据 SSTable 的生命周期（不同层级对应不同的存活时间），将短生命周期的数据分配到容易被重置的分区，而将长生命周期的数据分配到稳定的分区。
- **访问模式感知分配（Access Pattern-aware Allocation）**：将高访问频率的数据分配到性能更优的分区（如靠近 SSD 缓存的分区），以提升读取性能。
- **分区复用策略（Zone Reuse Policy）**：在分区重置前，优先复用未写满的分区，以减少 Zone Reset 的频率。

##### 设计权衡
- **优势**：最大化利用 ZNS SSD 的顺序写入特性，减少写放大和 Zone Reset 次数。  
- **劣势**：需要引入额外的分区管理开销，并可能影响系统的写入吞吐量。  

##### 与现有技术的区别
与现有的静态分区分配策略不同，CAZA 能够根据 SSTable 的动态特性实时调整分区分配，从而显著提高资源利用率。

---

#### 2. 压缩与用户 IO 的带宽隔离（Bandwidth Isolation）
##### 子问题
Compaction 的高 IO 开销会与用户请求竞争 ZNS SSD 的有限带宽，导致用户请求延迟大幅上升。

##### 设计方案
- **带宽分区（Bandwidth Partitioning）**：通过 IO 调度器为用户请求和 compaction 请求分配不同的带宽配额，确保用户请求的服务质量（QoS）。
- **动态带宽调整（Dynamic Bandwidth Tuning）**：根据系统负载情况动态调整带宽分配。例如，当用户请求负载较低时，可以提高 compaction 的带宽配额，加速数据合并。

##### 设计权衡
- **优势**：降低了压缩过程对用户请求的干扰，提升了系统的 QoS。  
- **劣势**：在高负载场景下，可能导致压缩速度过慢，影响系统的整体性能。

##### 与现有技术的区别
传统的 LSM-Tree 通常不区分用户 IO 和系统内部 IO（如压缩）。CAZA 的带宽隔离机制是专门针对 ZNS SSD 的特性设计的。

---

### 创新点总结
1. 提出了基于生命周期和访问模式的动态分区分配策略，显著减少了写放大和 Zone Reset 操作。
2. 引入了带宽隔离和动态调整机制，解决了压缩与用户请求的资源竞争问题。
3. 创新性在于将 LSM-Tree 的压缩行为与 ZNS SSD 的硬件特性深度耦合，实现了感知底层硬件特性的高度优化。

---

## 实验评估亮点

### 实验环境和基准
- 实验平台：采用一台配备 ZNS SSD 的服务器。
- 基准测试：使用 RocksDB 和其他主流 Key-Value Store 作为对比基准。
- 工作负载：模拟了典型的读写混合工作负载，包括随机写、高并发读写等场景。

### 对比系统
- RocksDB（未优化的 LSM-Tree 系统）。  
- 一些已有的 ZNS 优化方案（如 WiscKey-ZNS）。  

### 关键性能数据
- **写放大**：相比 RocksDB，CAZA 将写放大降低了 **40%-70%**。  
- **延迟**：在高并发场景下，用户请求的平均响应时间降低了 **35%**。  
- **吞吐量**：在写密集型场景下，系统的写入吞吐量提升了 **25%**。

### 实验结论
实验结果表明，CAZA 能够显著提升 LSM-Tree 在 ZNS SSD 上的性能，并且有效减少了写放大和性能抖动。

---

## 与工业界的关联

### 类似实践
1. **WiscKey 和 WiscKey-ZNS**：WiscKey 是一种将 LSM-Tree 的索引和数据分离的系统，WiscKey-ZNS 则针对 ZNS SSD 做了部分优化。  
2. **工业界的 ZNS 实践**：包括三星、Western Digital 等厂商，都在推动 ZNS 技术在企业存储中的应用。

### 工业界借鉴价值
CAZA 提出的动态分区分配策略和带宽隔离机制，可以直接应用到工业界的存储系统中，特别是在 RocksDB 等主流 Key-Value 存储中。

### 工程挑战
1. **复杂性增加**：动态分区分配和带宽调整需要额外的元数据管理和调度逻辑，实现难度较高。  
2. **硬件依赖性**：CAZA 的优化效果依赖于 ZNS SSD 的特性，不适用于传统 SSD 或其他存储介质。

---

## 个人思考启发

### 值得学习的点
- **系统与硬件协同优化**：CAZA 展示了存储系统如何通过感知底层硬件特性，实现性能的深度优化。
- **动态资源管理**：通过动态调整分区分配和带宽分配，CAZA 有效解决了存储系统中的资源竞争问题。

### 潜在局限性
- **适用范围有限**：该方案专为 ZNS SSD 优化，对于其他存储设备可能不适用。  
- **工程实现复杂**：动态分区分配和带宽调整需要额外的元数据管理和调度逻辑，可能带来实现和运维上的挑战。

### 启示
- **硬件感知的重要性**：未来的存储系统需要更好地感知底层硬件特性，设计协同优化的架构。  
- **压缩优化**：LSM-Tree 的压缩是一个核心性能瓶颈，值得更多研究。  

总体而言，这篇论文为 ZNS SSD 上的 LSM-Tree 优化提供了新的思路，对分布式存储系统的设计具有重要的借鉴意义。
