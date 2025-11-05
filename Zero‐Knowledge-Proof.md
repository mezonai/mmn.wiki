
<img width="1189" height="797" alt="image" src="https://github.com/user-attachments/assets/90c1e06a-c7b7-435e-baea-6f993ccf8d6f" />


# Zero-Knowledge Proof (ZKP) Authentication & Transaction Flow

This section describes how **Zero-Knowledge Proof (ZKP)** is used in **Mezon Mainnet (MMN)** to enable **ZK-Login** and **privacy-preserving transaction authentication**.  
The mechanism allows users to prove their identity and authorization **without revealing sensitive credentials** (e.g., private keys or JWT contents) to the blockchain network.

---

## Overview

ZK-Login bridges the **off-chain authentication world** (JWTs from Mezon’s identity system) with **on-chain verification** on MMN.  
When a user logs in to Mezon and performs a blockchain action, the client and ZK proving service jointly produce a **zero-knowledge proof** that attests:

- The user is authenticated by a trusted issuer (verified JWT).  
- The action is bound to an **ephemeral key pair** generated on the client.  
- The blockchain node can validate this proof **without ever seeing the JWT**.

This ensures **non-custodial, privacy-preserving login** compatible with blockchain transactions.

---

## Key Components

| Component | Role |
|------------|------|
| **User (U)** | Initiates login and actions on Mezon. |
| **Client (Wallet)** | Handles JWT login, ephemeral key generation, and proof submission to the blockchain. |
| **ZK Proving Service (P)** | Verifies the JWT and generates a zero-knowledge proof linking the user’s identity to the ephemeral key. |
| **MMN Node (N)** | Verifies both the signature (using the ephemeral key) and the ZK proof (using a pre-published verifying key). |

---

## ZK-Login Flow

1. **User → Client:**  
   The user logs into Mezon and obtains a **JWT** issued by Mezon’s identity system.

2. **Client (Local):**  
   Generates a short-lived **ephemeral key pair** `(eph_pk, eph_sk)` that will be used to sign blockchain transactions securely.

3. **Client → ZK Proving Service:**  
   Sends a request containing the **userId**, **blockchain address**, **ephemeral public key (eph_pk)**, and the **JWT**.

4. **ZK Proving Service:**  
   - Verifies the **JWT** signature and validity fields (`iss`, `aud`, `exp`, etc.).  
   - Ensures the request is authentic and not expired.

5. **Proving Service → Client:**  
   Returns a **ZK proof** and **public inputs**, including the derived blockchain address, ephemeral public key, and expiration metadata.

6. **Client → MMN Node:**  
   Submits a blockchain transaction containing:
   - The signed payload (`signature(eph_sk)`),  
   - The generated **ZK proof**,  
   - The **public inputs** for verification.

7. **MMN Node (Verification):**
   - Verifies the transaction signature using the **ephemeral public key (`eph_pk`)**.  
   - Verifies the **ZK proof** using the on-chain verifying key (stored or hardcoded in the protocol).

8. **MMN Node → Client:**  
   Accepts the transaction into the **mempool**, propagates it to the **leader**, and follows the normal consensus path (vote → commit).

---

## Key Properties

- **Privacy-Preserving:** The JWT is never revealed to the blockchain; only a proof of validity is shared.  
- **Short-Lived Keys:** Ephemeral keys ensure each login session is isolated and unlinkable.  
- **Decentralized Verification:** Any node can independently verify proofs without external authentication calls.  
- **Security:** Prevents account impersonation even if the JWT or session data leaks off-chain.  
