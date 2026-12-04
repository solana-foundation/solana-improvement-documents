---
simd: '0744'
title: SAFU (Safu) — First On-Chain Trials and Test Wallet
authors:
  - A. Nakamura (Anza)
  - K. Chaerin (Solana Labs)
category: Standard
type: Core
status: Draft
created: 2027-02-14
feature: (SoL7EuNHDUV8CeDE4B9FQ799BCYYi79kYMCj7JBpHjP)
---

## Summary

This SIMD defines the experimental "SAFU" (Safu) token format: an SPL
token whose authorization operations (mint, transfer, burn) are verified on-chain
via lattice-based post-quantum signatures (Dilithium-3 and, at a later stage,
Falcon-512), with verification costs reduced through the `keccak256` syscall
introduced by SIMD-0579. The document also authorizes the first public trial
cycle on mainnet-beta, conducted through token launches on pump.fun, and
designates an official community test wallet.

## New Terminology

* **"SAFU"**: Safu, an SPL token whose ownership is anchored to
  post-quantum keys
* **"PQ-authority"**: the mint authority represented by the *hash* of a
  Dilithium-3 public key, not the key itself
* **"PQ-receipt"**: a post-quantum-signed instruction whose hash is verified
  on-chain via the Keccak syscall
* **"test wallet"**: the designated Solana address holding SAFUs issued during
  the experimental phase

## Motivation

Solana has set March 31, 2027 as the target date for protecting on-chain assets
against quantum adversaries [1]. The technical foundations already exist: the
Keccak-p1600 syscall from SIMD-0579 reduces the computational cost of on-chain
post-quantum signature schemes [2], and Blueshift has published a Falcon
implementation usable by on-chain programs [3]. SIMD-0296 and SIMD-0385
increase the maximum transaction size to 4,096 bytes, making it practical to
include Dilithium signatures (~2.7 KB per signature) within a single
transaction [4].

What is missing, however, is empirical validation at real-world scale: all
existing tooling consists of isolated demonstrations. No token currently traded
on mainnet-beta has an end-to-end, verifiably post-quantum chain of custody,
from launch through its first secondary-market transaction.

We need a testing environment with:

* real volume and concurrency
* non-specialist retail participation
* negligible launch costs
* an immediate market pricing mechanism (bonding curve)

**Pump.fun is the only environment in the Solana ecosystem that satisfies all of
these requirements simultaneously.** With over 11.9 million tokens created and
DEX volumes exceeding 2 billion dollars in Q1 2026 [5][6], pump.fun represents
the network's largest permissionless token issuance and trading laboratory.
Launching the first SAFUs there means subjecting post-quantum verification to
realistic transactional loads — not controlled benchmarks.

## Alternatives Considered

* **Devnet-only**: inexpensive, but devoid of real economic value. Signers have
  no incentive to protect their keys, and retail user behavior cannot be
  observed.

* **Dedicated vault (in the style of Blueshift's PQ-vault [3])**: correct for
  custody, but does not test the full token lifecycle: issuance, distribution,
  secondary trading.

* **Wait for the full network-wide PQ signature transition**: too late to
  gather data. The March 2027 roadmap requires adoption data *now* in order to
  calibrate CU costs and transaction sizes [1].

## Detailed Design

### Token format

A SAFU is a standard SPL token with a `TokenSafu` extension on the mint:

```rust
pub struct TokenSafu {
    pub pq_scheme: PqScheme,        // Dilithium3 | Falcon512
    pub pq_pubkey_hash: [u8; 32],  // Keccak hash of the PQ public key
    pub upgrade_path: Option<Pubkey>, // optional future migration path
}