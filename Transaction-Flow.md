<img width="1201" height="821" alt="image" src="https://github.com/user-attachments/assets/51f386ba-66d0-416b-b59d-2a2bfecf6247" />

# Transaction Flow

This section describes the **end-to-end lifecycle of a transaction** within the Mezon Mainnet, from submission by a client to final inclusion in a confirmed block.  
It shows how different components — Entry Nodes, Leaders, Validators, BlockStore, and the Indexer — cooperate to ensure fast, secure, and verifiable transaction processing.

---

## Overview

Transactions in Mezon Mainnet follow a **pipeline-based flow** optimized for both low latency and deterministic finality.  
Clients interact with an **Entry Node** (EN) through the JSON-RPC interface.  
From there, the transaction propagates through the consensus layer, is executed by the **Leader**, validated by **Validators**, and finalized into the blockchain state.

---

## Components Involved

| Component | Role |
|------------|------|
| **Client (Wallet / SDK)** | The user-facing interface or SDK that constructs, signs, and submits transactions. |
| **Entry Node (EN)** | The public RPC gateway. Performs initial validation (stateless + light state checks), anti-spam filtering, and transaction admission into the mempool. |
| **Leader** | The designated validator responsible for proposing the next block during its assigned slot. Executes transactions and assembles a block. |
| **Validators (V)** | All active validators re-execute and verify the proposed block, then submit attestations or votes for consensus. |
| **BlockStore / StateDB (BS)** | Persists the finalized blocks, receipts, and updated world state. |
| **Indexer (IX)** | Consumes events from the blockchain, indexes finalized transactions and blocks, and serves read APIs for explorers and analytics. |

---

## Detailed Transaction Lifecycle

1. **Client → Entry Node:**  
   The client requests the **latest nonce** for its address using `getNonce(address, includePending=true)` to ensure transaction order correctness.

2. **Entry Node → Client:**  
   Returns the next available nonce.

3. **Client → Entry Node:**  
   Sends the signed transaction payload, including zero-knowledge proof (if applicable).

4. **Entry Node:**  
   Performs **stateless validation** — signature check, chain ID match, format verification, and ZK proof validation.

5. **Entry Node:**  
   Applies **anti-spam and quota checks** to prevent DoS and spam flooding.

6. **Entry Node:**  
   Runs **light state validation**, such as nonce and balance hints (without full state access).

7. **Entry Node:**  
   Admits valid transactions into the **mempool**, tagging them as `pending` or `future` (if nonce gap exists).

8. **Entry Node → Leader:**  
   Forwards high-priority transactions directly to the current **Leader** for faster inclusion (fast path).

9. **Entry Node → Validators:**  
   Gossips transactions to peer validators for network-wide propagation.

10. **Leader:**  
    Picks transactions based on **priority** and **conflict avoidance** (e.g., nonce or account conflicts).

11. **Leader:**  
    Executes transactions and builds a **block proposal** within the current **slot (~0.4s)**.

12. **Leader → Validators:**  
    Broadcasts the block proposal for verification.

13. **Validators:**  
    Independently re-execute transactions and validate the proposed block state transition.

14. **Validators → Leader:**  
    Send back **attestations or votes** confirming block validity.

15. **Leader → BlockStore:**  
    Commits the block, receipts, and updated state into persistent storage.

16. **Leader → Entry Node:**  
    Notifies Entry Nodes to **prune mempool entries** for the sender’s nonce and earlier.

17. **BlockStore → Indexer:**  
    Streams finalized block and transaction events to the Indexer subsystem.

18. **Indexer:**  
    Updates (`upsert`) transaction and block tables into canonical form for public query access.

19. **Entry Node → Client:**  
    Sends **transaction status updates**, including pending, committed, and finalized states.

---

## Key Properties

- **Low Latency:** Fast-path forwarding ensures sub-second inclusion for valid transactions.  
- **Deterministic Finality:** Each slot produces at most one canonical block.  
- **Robust Validation:** Multi-layered checks (stateless → light state → consensus execution).  
- **Event Streaming:** Indexer receives real-time updates for explorers and analytics dashboards.  
