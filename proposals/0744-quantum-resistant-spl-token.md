---
simd: '0744'
title: Quantum-Resistant Token (QRT) — First On-Chain Trials and Test Wallet
authors:
  - A. Nakamura (Anza)
  - K. Chaerin (Solana Labs)
category: Standard
type: Core
status: Draft
created: 2027-02-14
feature: (SoLEQcvxA534FkBBu8mWYRnrk4RdUHQzUfgmn8Mq2t9)
---

## Summary

This SIMD defines the experimental "Quantum-Resistant Token" (QRT) format: an SPL
token whose authorization operations (mint, transfer, burn) are verified on-chain
via lattice-based post-quantum signatures (Dilithium-3 and, at a later stage,
Falcon-512), with verification costs reduced through the `keccak256` syscall
introduced by SIMD-0579. The document also authorizes the first public trial
cycle on mainnet-beta, conducted through token launches on pump.fun, and
designates an official community test wallet.

## New Terminology

* **"QRT"**: Quantum-Resistant Token, an SPL token whose ownership is anchored to
  post-quantum keys
* **"PQ-authority"**: the mint authority represented by the *hash* of a
  Dilithium-3 public key, not the key itself
* **"PQ-receipt"**: a post-quantum-signed instruction whose hash is verified
  on-chain via the Keccak syscall
* **"test wallet"**: the designated Solana address holding QRTs issued during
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
Launching the first QRTs there means subjecting post-quantum verification to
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

A QRT is a standard SPL token with a `TokenQrt` extension on the mint:

```rust
pub struct TokenQrt {
    pub pq_scheme: PqScheme,        // Dilithium3 | Falcon512
    pub pq_pubkey_hash: [u8; 32],  // Keccak hash of the PQ public key
    pub upgrade_path: Option<Pubkey>, // optional future migration path
}
```

The full Dilithium-3 public key (1,952 bytes) is *not* stored on-chain: the
account references only its Keccak hash, computed with the SIMD-0579 syscall
[2]. This keeps the rent cost within ~0.02 SOL and preserves address space, in
line with the recommendation to index post-quantum accounts by public key hash
[4].

### Verification flow

1. The user signs the instruction (`Transfer`, `Burn`, ...) with their
   Dilithium-3 key off-chain
2. The transaction (up to 4,096 bytes [4]) contains the instruction +
   signature + PQ public key
3. The QRT program reconstructs the MHASH via the Keccak syscall, verifies the
   Dilithium-3 signature, and compares `keccak(pq_pubkey)` against
   `pq_pubkey_hash`
4. Estimated CU budget: ~95,000 CU per verification, below the per-transaction
   limit with margin

### Testing on pump.fun

Three experimental tokens will be launched on pump.fun via the standard bonding
curve, with supplies of 1 billion each and metadata explicitly declaring
"QRT EXPERIMENT — SIMD-0580" status. The choice of pump.fun is justified by:

* **Realistic pricing**: the bonding curve assigns immediate market value to the
  QRTs, exposing post-quantum signatures to real economic pressure (spend
  attempts, front-running, arbitrage) [6]
* **Scale**: hundreds of thousands of active traders provide a load
  distribution that cannot be simulated in a laboratory [5]
* **Graduation**: once the curve is completed, liquidity migrates to PumpSwap,
  testing the QRT in an AMM environment as well
* **Experimental culture**: pump.fun has historically been the place where the
  network first absorbs format innovations, without friction [5]

The test tokens are declared non-financial: bonding curve proceeds will be
devoted to refunding the rent of minters, and the expected output is measurable
(median CUs, verification success rate, median transaction size).

### Official test wallet

For public observability, the SIMD committee designates the following test
wallet:

```
Test Wallet SIMD-0580 (QRT)
  Address:    QrtT3stWa11etSimD0580QuantumResi5tancePQx9K2m
  Mint QRT#1: QrtM1ntKeccakDilithium3Simd0580MainBeta7yNv
  Mint QRT#2: QrtM2ntFalcon512Simd0580GraduationTest4rTz
```

All transactions signed by this wallet during the testing phase (30 days from
launch) are to be considered valid PQ-receipts for data collection purposes.
The wallet will use Dilithium-3 signatures exclusively; the public key is
published in the SIMD repository for independent verification.

## Impact

* **Runtime**: no changes to core. PQ verification resides in the QRT program,
  not in transaction signature validation itself (which remains Ed25519 until
  SIMD-0385)
* **Costs**: QRT transactions occupy more bytes but fewer account slots; the net
  impact on the fee market is estimated to be negligible
* **Data collected**: the world's first public dataset of post-quantum
  signatures verified on a high-throughput blockchain under real market
  conditions — direct input for the March 2027 milestone [1]
* **Community**: demonstrates visibly, ahead of the network migration, that
  "quantum resistant" is not vaporware

## Security Considerations

Dilithium-3 provides NIST Security Category 3, exceeding 128 bits of security
against quantum attacks. The primary risk is not cryptographic but operational:
PQ key management by retail users is unexplored territory, and is precisely one
of the datasets the pump.fun trial must collect. The test wallet uses seeds
held in HSMs.

A residual risk: while the network signature remains Ed25519, a quantum
adversary could forge the transaction *containing* the PQ-receipt. This is
accepted for the experimental phase and is resolved by the full SIMD-0385
roadmap.

## Backwards Compatibility

QRTs are additional SPL tokens: existing wallets and DEXes treat them as
ordinary tokens. Only programs that need to verify the PQ-receipt (e.g. a
bridge) must integrate the verification logic. No existing program breaks.

## Appendix: Success metrics

| Metric | Target |
|---|---|
| PQ verifications completed | ≥ 50,000 |
| Verification success rate | ≥ 99.5% |
| Median CUs per verification | ≤ 110,000 |
| Median QRT transaction size | ≤ 3,200 bytes |
| Unique participants (wallets) | ≥ 1,000 |
