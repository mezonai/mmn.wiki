
<img width="1627" height="632" alt="image" src="https://github.com/user-attachments/assets/7f753a53-9fdc-43cd-8d01-3ecad517b7fe" />


# Mezon Integration Architecture

This section illustrates how the **Mezon ecosystem applications** (desktop, mobile, and backend services) integrate with the **Mezon Mainnet (MMN)** blockchain layer.  
It describes the communication flow between client interfaces, the backend system, and the blockchain core through JSON-RPC and gRPC protocols.

---

## Overview

The integration architecture ensures that **on-chain transactions**, **state queries**, and **off-chain services** work together seamlessly.  
It connects user-facing applications with the blockchain through secure RPC calls while keeping the backend server responsible for business logic and data persistence.

---

## Components

| Layer | Description |
|-------|--------------|
| **Client Side** | Includes desktop and mobile applications that directly communicate with the blockchain via **JSON-RPC**. Users can send transactions, check balances, or view state data. |
| **Mezon Mainnet (MMN)** | The Layer-1 blockchain network that processes transactions, runs consensus, and maintains the global ledger and state. |
| **Mezon Backend** | Off-chain backend services that handle application-level features, authentication, analytics, and integrations. It can listen to MMN events via gRPC and read blockchain state via JSON-RPC. |
| **Application Database** | Stores off-chain data such as user profiles, campaign info, or app-specific metadata that is not directly stored on-chain. |

---

## Data Flow

1. **Client → MMN (JSON-RPC):**  
   - The desktop or mobile client submits transactions or queries blockchain data through the JSON-RPC API.  

2. **MMN Internal Flow:**  
   - Transactions are received by the **Mempool**, validated through the **Consensus Engine**, and committed into **Storage** (blocks, ledger, and state).  

3. **Backend → MMN (gRPC Listener):**  
   - The backend server listens to blockchain events and block updates via a **gRPC stream**, allowing it to react to on-chain events in real time.  

4. **Backend → MMN (Read State via JSON-RPC):**  
   - The backend may also query state directly via JSON-RPC to display up-to-date blockchain data to users.  

5. **Backend → Database:**  
   - Off-chain information (user accounts, donation campaigns, metadata, etc.) is stored in the application database.

---

## Integration Highlights

- **Hybrid Architecture:** Combines on-chain state (secured by MMN consensus) and off-chain application logic.  
- **Protocol Separation:** Uses JSON-RPC for client and backend queries; gRPC for high-throughput event streaming and system integration.  
- **Scalable Design:** Enables multiple Mezon apps (chat, donation, staking, etc.) to interact consistently with the mainnet.  
- **Security & Reliability:** Blockchain ensures data integrity, while backend enforces authentication and application-level rules.

