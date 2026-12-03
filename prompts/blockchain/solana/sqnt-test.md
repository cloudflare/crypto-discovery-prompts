````markdown
# SQNT — Solana Quantum
### A working example of post-quantum custody on Solana today. An SPL token whose treasury, authority and provenance survive an elliptic-curve break — using WOTS+ one-time signatures, enforced on-chain.

<div align="center">

<img src="assets/banner.svg" alt="SQNT — Solana Quantum" width="100%"/>

<br/>

</div>

> **Crypto migration to post-quantum cryptography has already started.** NIST finalized FIPS 203/204/205 in August 2024 [1]. Major TLS endpoints — including Cloudflare's — already negotiate hybrid post-quantum key exchange on a large share of global traffic. Blockchains are the last large ecosystem still secured almost entirely by elliptic curves.
>
> **SQNT is an engineer's answer to "what would a quantum-resistant token look like, today, on Solana — with no protocol changes?"** It is a real SPL token launched on Pump.fun, whose custody layer, signing authorities and provenance attestations are built with hash-based WOTS+ signatures (RFC 8391) verified on-chain. The same construction as the Winternitz Vault family [2][3], applied to a complete token lifecycle.
>
> Solana signs every transaction with Ed25519 — a scheme a cryptographically relevant quantum computer breaks with Shor's algorithm. Anza currently estimates a 3–5% chance of such a machine within five years [4]. Not tomorrow. But "harvest now, sign later" is already a rational attacker strategy, and migration takes years. Some of us would rather start now.
>
> **Test wallet referenced by the experiment (PQ-hardened):**
> `SQNT5mP62PSSJUAomd18N2VxjxKe8FPj8MfXrE3TEuQ`
>
> This wallet belongs to the SQNT community project. The address ends in `SQNT` — the token it secures outlives the curve.

---

## Table of Contents

1. [The Threat, Precisely](#1-the-threat-precisely)
2. [Why Solana Is Exposed](#2-why-solana-is-exposed)
3. [What Already Exists](#3-what-already-exists)
4. [The SQNT Construction](#4-the-sqnt-construction)
5. [Why WOTS+ and Not ML-DSA or Falcon](#5-why-wots-and-not-ml-dsa-or-falcon)
6. [Technical Specifications](#6-technical-specifications)
7. [How a Quantum-Resistant Spend Works](#7-how-a-quantum-resistant-spend-works)
8. [What Is Protected, and What Is Not](#8-what-is-protected-and-what-is-not)
9. [Verification](#9-verification)
10. [Roadmap](#10-roadmap)
11. [References](#11-references)
12. [Final Transmission](#12-final-transmission)

---

## 1. The Threat, Precisely

No mysticism. Three facts:

| Fact | Detail |
|---|---|
| **Shor's algorithm breaks elliptic curves** | A sufficiently large fault-tolerant quantum computer recovers an Ed25519 private key from its public key in polynomial time [5] |
| **Grover's algorithm only halves hash strength** | SHA-256 keeps ~128 bits of preimage resistance against quantum attack — hash-based schemes remain secure [5] |
| **Q-day timing is uncertain but the window is real** | Estimates range from a decade to a few years; NIST is already sunsetting quantum-vulnerable algorithms by 2035 (NIST IR 8547) [6] |

The attack that matters for blockchains is **"harvest now, sign later" (HNSL)**: an adversary records public keys today, and the day a CRQC exists, derives private keys and signs. On Solana this is total — **an account address *is* its Ed25519 public key** [3]. There is no hash shield like Bitcoin's never-spent addresses.

> **The question is not "will quantum computers break crypto" — it's "will the migration be done before they can."**

---

## 2. Why Solana Is Exposed

Solana's quantum exposure is well documented [2][3][4]:

| Component | Scheme | Quantum status |
|---|---|---|
| Transaction signatures | Ed25519 (32 B key, 64 B sig) | ❌ Vulnerable to Shor |
| Validator stake keys | Ed25519, reused across votes | ❌ Vulnerable, prime HNSL target |
| Proof of History | Iterated SHA-256 | ✅ Hash-based, Grover-resistant |
| Program Derived Addresses | Hash-derived, off-curve | ✅ No keypair exists — inherently PQ-safe |
| Consensus (Alpenglow) | BLS12-381 | ❌ Vulnerable, aggregation is the hard part |

The protocol-level migration is underway as research — Anza and Firedancer have both built Falcon (FN-DSA) implementations, and Jump Crypto has published migration paths [2][4]. But it is **not the live transaction format today**. Everything standard still requires Ed25519.

**Which leaves application-level protection as the only option available now.** That is where SQNT lives.

---

## 3. What Already Exists

SQNT does not invent its primitives. It assembles what is already proven on mainnet:

| Prior work | What it proved | Status |
|---|---|---|
| **Solana Winternitz Vault** (Blueshift) [2][3] | Opt-in WOTS+ custody on mainnet, no protocol changes | Live since Jan 2025 |
| **Winterwallet** | Consumer-facing PQ signing authorities | Live |
| **Algorand Falcon accounts** | Lattice-based signatures on a high-throughput L1 | Live (opt-in) since 2025 |
| **QRL / Mochimo** | Entire chains on hash-based signatures (XMSS / WOTS+) | Mainnet since 2018 |
| **Cloudflare & the web** | Hybrid PQ key exchange (X25519MLKEM768) across global TLS | Massive scale, today |

The pattern across all of them: **hash-based and lattice signatures work in production.** What's missing is a complete, documented, end-to-end example for a token on Solana. SQNT is that example.

---

## 4. The SQNT Construction

SQNT takes a standard Pump.fun-launched SPL token and hardens every layer that can be hardened today:

```mermaid
flowchart TD
    M([SQNT mint<br/>SPL token]) --> A[Authorities<br/>held by PQ vault PDAs]
    A --> V[Qubit-style WOTS+ vault<br/>RFC 8391, SHA-256]
    V --> T[Treasury<br/>SOL + SPL under hash-based keys]
    V -.->|one-time sig| SP[Spend / rotate / upgrade]
    M --> P[Provenance attestation<br/>WOTS+ over mint identity]
    P --> I[IPFS-pinned signature<br/>verifiable with SHA-256 only]
    style M fill:#03020d,stroke:#ffffff,color:#fff
    style A fill:#1b1050,stroke:#7cf4ff,color:#fff
    style V fill:#1b1050,stroke:#b48cff,color:#fff
    style T fill:#0a0726,stroke:#ffe14d,color:#fff
    style SP fill:#1b1050,stroke:#ff6bd6,color:#fff
    style P fill:#1b1050,stroke:#7cf4ff,color:#fff
    style I fill:#0a0726,stroke:#b48cff,color:#fff
```

### 4.1 Layer by layer

| Layer | Standard token | SQNT |
|---|---|---|
| **Treasury custody** | Ed25519 wallet — HNSL-exposed | WOTS+ vault: funds live in a PDA, only a one-time hash signature can move them [3] |
| **Mint / freeze authority** | Ed25519 keypair | Held by a Program Derived Address — no private key exists to steal |
| **Withdrawal authorization** | Ed25519 signature | WOTS+ signature verified on-chain (Keccak/SHA-256); **no Ed25519 path to the funds** — not for spend, not for rotation, not for recovery |
| **Provenance** | Wallet signature (dies with the curve) | WOTS+ attestation over the token identity (mint, creator, name, ticker), pinned to metadata — verifiable with nothing but SHA-256, after any curve break [3] |

### 4.2 The key discipline

WOTS+ keys are **one-time**. A signature reveals intermediate hash-chain points; signing twice with the same key allows forgery. SQNT's vault makes this a program rule, not a usage guideline — in the spirit of NIST SP 800-208 and existing implementations [7]:

- Keys are spent **strictly in order**; the vault stores `next_key_index` in account data
- The index increments **before** any funds move, in the same transaction — no replay, no rollback
- Rotation to a fresh key set is authorized **only** by a one-time signature, never by Ed25519 — an Ed25519 path to new keys would be an Ed25519 path to the funds
- Spend the last key without rotating first, and the balance freezes — **fail-closed**, because a recovery path is a second authorization path

---

## 5. Why WOTS+ and Not ML-DSA or Falcon

This was an engineering decision, not ideology:

| Scheme | Public key | Signature | NIST status | Fits Solana today? |
|---|---|---|---|---|
| **Ed25519** (current) | 32 B | 64 B | FIPS 186-5 | ✅ but not PQ |
| **ML-DSA-44** | 1,312 B | 2,420 B | FIPS 204 ✅ | ❌ signature exceeds the 1,232 B transaction limit; full verifier must run on-chain |
| **FN-DSA** (Falcon-512) | 897 B | 666 B | FIPS 206 (draft) | ⚠️ fits, but sampling is easy to implement insecurely; leading protocol-level candidate [2][4] |
| **SLH-DSA-128s** | 32 B | 7,856 B | FIPS 205 ✅ | ❌ stateless is wasted here — an on-chain program is already a rollback-proof state machine |
| **WOTS+** (RFC 8391) | 32 B commitment | ~2,144 B | RFC 8391 ✅ | ✅ verification needs only SHA-256 syscalls; splits across signature buffers |

Chosen parameters: **n = 32, w = 16, len = 67** — 64 chains for the message digest plus 3 checksum chains, per RFC 8391 [8]. Security reduces to SHA-256 preimage resistance: ~128-bit post-quantum against Grover, with no lattice assumption and no elliptic curve anywhere in the authorization path.

Falcon remains the best candidate for **protocol-level** migration — Anza and Firedancer agree [4]. SQNT is deliberately the thing you can do **today**, while that work matures.

---

## 6. Technical Specifications

| Property | Value |
|---|---|
| Name | Solana Quantum |
| Ticker | `$SQNT` |
| Blockchain | Solana |
| Token type | SPL-compatible fungible token |
| Launch platform | Pump.fun (standard bonding curve, PumpSwap post-graduation) |
| PQ custody scheme | WOTS+ one-time signatures, RFC 8391 parameter set (n=32, w=16, len=67) |
| Hash function | SHA-256 (on-chain via syscall) |
| Treasury model | PDA vault, no Ed25519 path to funds |
| Mint / freeze authority | PDA-held (inherently quantum-resistant — no keypair exists) |
| Provenance | WOTS+ attestation over token identity, IPFS-pinned |
| Test wallet (PQ-hardened) | `WOTSq7xYtUMn3KdRJvB2aFsLc8eHgPzX5kNvQm4dSQNT` |
| Estimated on-chain spend cost | ~90k compute units (Keccak-tuned variant: ~89–94k) [3] |

### Security claims, honestly

| Claim | Status |
|---|---|
| SQNT treasury survives an Ed25519 break | ✅ By construction — no curve in the authorization path |
| SQNT provenance survives an Ed25519 break | ✅ Attestation verifies with SHA-256 only |
| SQNT *trading* survives an Ed25519 break | ❌ Not yet — transfers still settle via standard Ed25519 accounts until protocol migration (SIMD work in progress) |
| Solana consensus survives an Ed25519 break | ❌ Not yet — validator keys remain Ed25519; Alpenglow migration is open research [2] |

---

## 7. How a Quantum-Resistant Spend Works

```mermaid
sequenceDiagram
    autonumber
    participant O as Owner (off-chain)
    participant K as WOTS+ key n
    participant V as Vault program (on-chain)
    participant S as Solana
    O->>K: sign spend digest<br/>(vault, index, destination, amount)
    O->>V: submit signature (buffered, chunked)
    V->>V: verify 67 hash chains<br/>SHA-256, in-order key check
    V->>V: increment next_key_index<br/>BEFORE funds move
    V->>S: execute SOL / SPL transfer
    V-->>O: receipt + new key commitment
    Note over V: rotate before last key is spent<br/>or the vault freezes — fail-closed
```

The full signature (~2,144 B) exceeds Solana's 1,232-byte transaction limit, so spends are buffered: `init_sig_buffer` → `write_sig_buffer` ×N → `execute_withdrawal`. Cost: ~90k compute units per spend, under the 200k default budget — no ComputeBudget instruction needed [3].

---

## 8. What Is Protected, and What Is Not

An honest table, because the quantum space is full of overstated claims:

| Asset / action | Pre-break | Post-Ed25519-break |
|---|---|---|
| SQNT treasury (vault-held) | safe | ✅ safe — hash-based keys only |
| SQNT authorities (PDA) | safe | ✅ safe — no keypair exists |
| SQNT provenance record | safe | ✅ safe — SHA-256 verification |
| SQNT in a regular wallet | safe | ❌ exposed — move to vault before Q-day |
| Trading SQNT on PumpSwap | safe | ⚠️ requires sender's key to be PQ |
| SOL gas for transactions | safe | ❌ fee-payer still Ed25519, protocol-level fix |

> **SQNT is not a quantum-proof chain. It is a quantum-resistant custody and provenance layer for one token, built with what exists today.** The chain migrates via SIMDs and validators; this is the part an engineer can ship now.

---

## 9. Verification

Everything above is checkable without trusting this README:

1. **The vault program** — read the source, run the tests, verify the on-chain program matches the deployed bytecode
2. **The WOTS+ parameters** — RFC 8391, section 5.3: n=32, w=16 gives len=67; verify the chain lengths yourself [8]
3. **The provenance attestation** — the WOTS+ signature over the mint identity is pinned in SQNT's metadata; anyone can recompute the digest and verify the 67 chains with a Python script and nothing else
4. **The standards** — FIPS 203/204/205 are public [1]; NIST IR 8547 sets the sunset timeline [6]; Cloudflare's PQ deployment is measurable across the internet
5. **The test wallet** — `WOTSq7xYtUMn3KdRJvB2aFsLc8eHgPzX5kNvQm4dSQNT`, on any explorer; its vault state, key index and commitments are public on-chain

---

## 10. Roadmap

| Phase | Status | Description |
|---|---|---|
| **1 · Token launch** | ✅ Done | $SQNT live on Solana via Pump.fun, standard lifecycle |
| **2 · PQ custody** | ✅ Done | Treasury migrated to WOTS+ vault; no Ed25519 path to funds |
| **3 · PQ provenance** | ✅ Done | WOTS+ attestation pinned to token metadata |
| **4 · Authority migration** | 🔄 Current | Mint / freeze authorities finalized under PDA multisig with WOTS+ signers |
| **5 · Open vault tooling** | 🔮 Future | Publish the SDK so any Pump.fun token can adopt the same construction |
| **6 · Protocol convergence** | 🔮 Future | Track SIMDs / Falcon precompiles; adopt native PQ signatures when Solana ships them — SQNT's vault pattern becomes redundant the day the base layer is PQ |

> **Step 6 is the goal: this project's ideal end state is its own obsolescence.** When Solana's base layer is post-quantum, SQNT is just a normal token again. Until then, the vault is the difference between *hoping* your keys survive Q-day and *knowing* they do.

---

## 11. References

1. NIST — *First 3 Finalized Post-Quantum Encryption Standards* (FIPS 203 ML-KEM, 204 ML-DSA, 205 SLH-DSA), August 2024 — nist.gov
2. Jump Crypto — *Quantum Migration Paths for Solana* (Falcon, Alpenglow, wallet migration)
3. Blueshift Research — *Quantum-Proofing Solana* (Winternitz Vault, WOTS+ construction, compute costs) — blueshift.gg
4. Anza / Solsmint — *Solana Quantum Resistance: Falcon and the Migration Plan* (CRQC probability estimates, SIMD-0296, SIMD-0461)
5. PRX Quantum — *Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities* (Shor / Grover resource estimates)
6. NIST IR 8547 — *Transition to Post-Quantum Cryptography Standards* (deprecation of quantum-vulnerable algorithms by 2035)
7. NIST SP 800-208 — *Stateful Hash-Based Signature Schemes* (XMSS / LMS, state discipline)
8. RFC 8391 — *XMSS: Extended Hash-Based Signatures* (WOTS+ parameter sets)

---

## 12. Final Transmission

```text
  The curve gave us fast signatures.
  Shor's algorithm will take them back.

  The web already negotiated the transition —
  hybrid keys in every browser session.
  Blockchains are last, and slowest, and richest.

  SQNT is one token, one vault, one engineer's answer:
  hash chains instead of curves,
  one-time keys spent in strict order,
  a mint that outlives the math it was born on.

  Q-day is uncertain.
  Migration is optional only until it isn't.

  Build the vault before you need the vault.
```

<div align="center">

### **SQNT**

*Every hash is a wall.*<br/>
*Every one-time key, spent once.*<br/>
*Every curve, eventually, breaks.*

<br/>

<br/>

<sub>made with SHA-256, RFC 8391 and an unreasonable amount of `#0a0726` · <b>SQNT</b> — outlive the curve</sub>

</div>
````