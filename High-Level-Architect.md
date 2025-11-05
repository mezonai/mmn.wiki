<img width="1645" height="866" alt="image" src="https://github.com/user-attachments/assets/68613c8c-6721-4eba-9028-c31044e15704" />

# 🏗️ High-Level Architecture

The **Mezon Mainnet** architecture is designed as a distributed, modular **Layer-1 blockchain network** with built-in peer discovery, consensus, and data indexing subsystems.  
It consists of multiple validator nodes, a **bootnode** for peer discovery, and a separate **read-only explorer/indexer system** for analytics and public API access.

---

## 🧩 Core Components Overview

### **1. Bootnode**

**Purpose:**  
Acts as the entry point for network discovery.  
All new nodes connect to the bootnode to obtain the peer list and establish P2P connections.

**Responsibilities:**
- Maintains and shares the list of active peers.  
- Enables decentralized node discovery and network bootstrap.  
- Does not participate in consensus or transaction execution.

---

### **2. Validator Nodes (Node 1, Node 2, Node 3)**

Each validator node runs the full blockchain stack on independent servers (e.g., **Server A**, **Server B**, and **Server C**).  
All nodes communicate over a **P2P network** and reach agreement through the consensus protocol.

Each node includes the following subsystems:

| Layer | Description |
|-------|--------------|
| **API Layer (gRPC)** | Handles external requests, transaction submissions, and internal service communication. |
| **Mempool** | Stores unconfirmed transactions waiting to be validated and included in a block. |
| **Consensus** | Manages validator communication and block proposal/voting. Ensures network consistency and agreement. |
| **Block Executor** | Executes transactions and applies state transitions upon finalized blocks. |
| **Storage (Block + State)** | Persists blockchain data, including historical blocks and the latest world state. |
| **P2P Network** | Connects nodes in a mesh topology, synchronizing blocks, transactions, and consensus messages. |

**Flow:**

```
API → Mempool → Consensus → Block Executor → Storage
```


The **P2P layer** interconnects all validators and synchronizes consensus activities in real time.

---

### **3. Explorer & Indexer System**

This subsystem is **read-only** and isolated from the validator nodes.  
It provides **public APIs and data analytics** for the blockchain explorer and third-party integrations.

| Component | Role |
|------------|------|
| **Orchestrator** | Continuously syncs blockchain data from validator nodes via gRPC and writes to the PostgreSQL database. |
| **PostgreSQL Database** | Stores structured blockchain data such as blocks, transactions, and account states. |
| **Explorer API** | Provides public read-only REST/gRPC endpoints for web explorers and dashboards. |
| **Indexer API** | Serves analytical and query-optimized access for developers and monitoring tools. |

**Flow:**


The **P2P layer** interconnects all validators and synchronizes consensus activities in real time.

---

### **3. Explorer & Indexer System**

This subsystem is **read-only** and isolated from the validator nodes.  
It provides **public APIs and data analytics** for the blockchain explorer and third-party integrations.

| Component | Role |
|------------|------|
| **Orchestrator** | Continuously syncs blockchain data from validator nodes via gRPC and writes to the PostgreSQL database. |
| **PostgreSQL Database** | Stores structured blockchain data such as blocks, transactions, and account states. |
| **Explorer API** | Provides public read-only REST/gRPC endpoints for web explorers and dashboards. |
| **Indexer API** | Serves analytical and query-optimized access for developers and monitoring tools. |

**Flow:**

```
Node API (gRPC) → Orchestrator → PostgreSQL DB → Explorer / Indexer APIs
```


---

## 🌐 Network Topology Summary

- All validator nodes interconnect through a full-mesh **P2P network**.  
- The **bootnode** assists with peer discovery but does not validate blocks.  
- The **indexer system** connects via **gRPC** to validator APIs for real-time synchronization.  
- The design separates **read/write** paths for performance and security:  
  - Validators handle consensus and on-chain execution.  
  - Indexer handles read-only data aggregation.