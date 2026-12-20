---
simd: '0782'
title: Q-Day Cutover and Two-Stage Recovery Verify
authors:
  - 0xNyk (Vardek / Builderz)
category: Standard
type: Core
status: Draft
created: 2026-12-20
feature: 6AkNGopBhamQrwXV51XbJGC7mziBgrYrj3yvBc4TepdC
---

## Summary

This SIMD specifies the validator-side Q-Day emergency cutover protocol and
two-stage recovery signature verification pipeline for Solana (Agave v5.0+),
closing the "After the restart (out of scope)" gap in
`solana-program/pq-key-registry` v1 (`a1fb25a3`). It introduces:

1. Two coordinated Q-Day feature gates: `qday_disable_ed25519` (hard-rejecting
   100% of Ed25519 signatures across Legacy, v0, v1, and TxV2 scheme `0x00`)
   and `qday_registry_recovery` (enabling TxV2 recovery scheme `0xFE`).
2. A **Two-Stage DoS-Safe Recovery SigVerify Architecture** that enforces
   bounded Merkle proof depth (`TREE_HEIGHT = 5`), canonical `EncodedKeySet`
   validation, wire-budget bounds, and inline post-quantum signature
   verification **statelessly before any AccountsDB lookup** (Stage 1),
   deferring snapshot-frozen PDA `[b"registry", wallet]` verification to Bank
   pre-execution checks (Stage 2).
3. Validator-layer wire-budget tiering for SLH-DSA schemes, alignment with
   `pq-key-registry` `#67` signature-authenticated updates (replacing legacy
   commit-reveal), and explicit custody semantics clarifying that PDAs are
   off-curve and quantum-safe from day 1 (only the legacy Ed25519 authorities
   controlling PDAs, Stake accounts, or BPF Upgradeable programs register
   recovery roots).

## Motivation

### 1. Missing Validator Recovery Specification

Anza's `solana-program/pq-key-registry` v1 (`a1fb25a3`, Dec 2026) stores a
114-byte PDA `[b"registry", wallet]` committing each Ed25519 wallet to a
32-leaf SHA-256 Merkle root of post-quantum keys (default key set: 1x
ML-DSA-44, 1x FN-DSA-R3-512, 1x SLH-DSA-SHA2-128s). However,
`docs/PROTOCOL.md:684-713` explicitly marks post-restart validator
verification as out of scope. Without a concrete validator spec, three severe
risks remain:

- **Stateful AccountsDB SigVerify DoS:** Naively loading `registry(wallet)`
  inside Agave's stateless `sigverify` stage (`perf/src/sigverify.rs`) lets
  an unauthenticated QUIC flood force expensive AccountsDB PDA reads on every
  forged packet before rejecting invalid signatures.
- **Cross-Fork Replay During Restart:** Omitting a hard-fork domain tag and
  cluster `fork_id` from the recovery signing payload permits replay across
  competing Q-Day restart candidates.
- **SLH-DSA Wire-Budget Overflow:** Under SIMD-0742 (8,192 B max TxV2 size),
  the default recovery witness is `174 B + pk + sig`. **SLH-DSA-SHA2-128s**
  requires **8,062 B** (32 B pk + 7,856 B sig + 174 B overhead), leaving only
  **130 B** for the transaction header, blockhash, account keys, and
  instructions (minimum 1-instruction SOL sweep envelope >= 168 B). Thus
  **SLH-DSA-128s is unspendable under 8,192 B** and requires Solana 3.0's
  12,288 B cap (+4,226 B headroom). Furthermore, **SLH-DSA-192s (16,446 B)**
  and **SLH-DSA-256s (30,030 B)** overflow even 12,288 B.

### 2. Pre-Q-Day Registry Evolution and Custody Scope

- **Signature-Authenticated Updates (`pq-key-registry` `#67` / `#68`):**
  Legacy v1 bearer `unlock` hashes were vulnerable to leader front-running if
  Ed25519 weakened before cutover. Open upstream PR `pq-key-registry` `#67`
  drops `lock` and `lock_nonce`, shrinking the Registry account from 114 B to
  82 B while keeping `account_version = 1`, and open PR `#68` removes
  `key_index`. Validator cutover rules accept both the 114 B v1 layout and the
  82 B `#67` layout, and must match the final merged `#67`/`#68` schema before
  activation.
- **PDA vs. Authority Custody Scope:** Program Derived Addresses (PDAs) are
  off-curve and quantum-safe from day 1, so PDAs themselves never register PQ
  keys. Instead, only the legacy Ed25519 authorities controlling PDAs, Stake
  accounts, Squads/Realms signers, or BPF Upgradeable programs register PQ
  recovery roots in `pq-key-registry`.

## Alternatives Considered

1. **Single-Stage Stateful SigVerify in `perf/src/sigverify.rs`:** Loading
   `[b"registry", wallet]` from AccountsDB during packet ingestion breaks
   Agave's stateless parallel sigverify pipeline and creates an unauthenticated
   disk-I/O DoS vector.
2. **Storing Full Post-Quantum Public Keys On-Chain Pre-Q-Day:** Storing raw
   ML-DSA-44 (1,312 B) or SLH-DSA public keys in the registry PDA increases
   rent cost and account bloat across millions of wallets, whereas a 32-byte
   Merkle root keeps registry state compact and reveals keys only upon
   recovery spend.
3. **Registering PDAs Directly in `pq-key-registry`:** PDAs have no Ed25519
   private key and cannot be forged by Shor's algorithm; registering PDAs
   directly is unnecessary and complicates `NotTopLevel` EOA spoof protection.

## New Terminology

- **Q-Day Cutover Snapshot Slot:** The last pre-forgery slot chosen by social
  consensus at which validator operators snapshot AccountsDB and activate
  `qday_disable_ed25519` and `qday_registry_recovery`.
- **Stage 1 (Stateless Recovery SigVerify):** Parallel CPU verification of
  recovery witness bounds, inline PQ signature, and candidate `expected_root`
  with zero AccountsDB I/O.
- **Stage 2 (Snapshot-Frozen Registry Verification):** Bank-level lookup of
  PDA `[b"registry", wallet]` against the snapshot-frozen registry table,
  executed strictly for transactions that passed Stage 1.

## Detailed Design

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in RFC 2119 and RFC 8174.

### 1. Feature Gates

- `qday_disable_ed25519` (`6AkNGopBhamQrwXV51XbJGC7mziBgrYrj3yvBc4TepdC`):
  MUST reject 100% of Legacy, v0, v1, and TxV2 scheme `0x00` (Ed25519)
  signatures at both `perf/src/sigverify.rs` and
  `runtime/src/bank/check_transactions.rs`.
- `qday_registry_recovery` (`68iggGEyKAi8Jsa6LupsLtqRyHWigevESYTKKdo18co1`):
  Enables TxV2 recovery scheme discriminant `0xFE` and the two-stage recovery
  pipeline in `solana-runtime-transaction`.

### 2. Recovery Wire Format (TxV2 Scheme `0xFE`)

A post-Q-Day recovery signer carries scheme discriminant `0xFE` followed by:

- `key_set`: canonical `EncodedKeySet` bytes (10 B for default set)
- `scheme_id`: `u16` LE (`0x0101` ML-DSA-44, `0x0201` FN-DSA-R3-512 /
  FN-DSA-512, `0x0301` SLH-DSA-SHA2-128s)
- `key_index`: `u16` LE
- `merkle_proof`: fixed array of `TREE_HEIGHT = 5` SHA-256 sibling hashes
  (160 B)
- `public_key`: `scheme_id.public_key_len()` bytes
- `signature`: `<= scheme_id.max_signature_len()` bytes

Domain-separated signing payload (blocking cross-fork replay):

```text
domain_payload = SHA256(
    tag("solana-qday-recovery/v1/hard-fork")
    || fork_id:[32]
    || wallet:[32]
    || serialized_tx_message
)
```

### 3. Two-Stage DoS-Safe Verification Boundary

#### Stage 1: Stateless Pre-AccountsDB (`stage1_verify_stateless`)

Executed in parallel across CPU cores before any bank or AccountsDB lock:

1. Require `features.qday_registry_recovery == true`.
2. Reject in O(1) if `merkle_proof.len() != 5`.
3. Parse `CanonicalKeySet::parse(key_set)` (strictly increasing scheme IDs,
   non-zero counts, <= 32 keys, contains >= 1 ML-DSA-44) and resolve
   `leaf_idx = key_set.leaf_index(scheme_id, key_index)`.
4. Validate exact `public_key.len()` and bounded `signature.len()`.
5. Enforce wire budget: `witness_bytes + 160 <= max_tx_bytes` (rejects
   SLH-DSA-128s under 8,192 B, admits under 12,288 B).
6. Verify inline PQ signature over `domain_payload` against inline
   `public_key` (real FIPS 204 ML-DSA-44, FIPS 206 FN-DSA-512, or FIPS 205
   SLH-DSA-SHA2-128s).
7. Recompute `expected_root = registered_root(wallet, key_set,
   recompute_tree_root(leaf_hash, merkle_proof, leaf_idx))` using exact
   `pq-key-registry` v1 SHA-256 tags.

If any step fails, the packet MUST be dropped with **0 AccountsDB lookups**.

#### Stage 2: Stateful Snapshot-Frozen Check (`stage2_verify_against_snapshot`)

Executed in `Bank::check_transactions_before_execution` strictly for packets
passing Stage 1:

1. Derive PDA `[b"registry", wallet]` under `PQ_KEY_REGISTRY_PROGRAM_ID`.
2. Read the snapshot-frozen account from AccountsDB.
3. Verify `account.owner == PQ_KEY_REGISTRY_PROGRAM_ID`,
   `account_version == 1`, valid account length (`114` bytes for v1 or `82`
   bytes for `pq-key-registry` `#67`, which drops `lock` and `lock_nonce`),
   `reg.wallet == wallet`, and `reg.root == stage1.expected_root`.
4. Enforce replay-protection nonce checks (`ReplayNonceMismatch` on reuse).
5. Grant signer privilege for `wallet` to execute recovery instructions (SOL
   sweep, SPL Token / Token-2022 transfer, Stake `Authorize`,
   `BPFLoaderUpgradeable::SetAuthority`) migrating control to a native
   SIMD-0759 post-quantum address.

### 4. Registry Scope, Wire-Budget Tiering, and Custody Rules

1. **Registry Update Mechanism:** Open upstream PRs `pq-key-registry` `#67`
   (82 B layout, `account_version = 1`, dropping `lock`/`lock_nonce`) and
   `#68` (removing `key_index`) replace legacy commit-reveal with
   signature-authenticated updates. Both PRs are open upstream and their final
   merged account layout and `key_index` schema MUST match before activation.
2. **Wire-Budget Tier Metadata (`WireBudgetTier`):**
   - `Fits8Kb`: FN-DSA-512 (1,737 B padded / 1,823 B R3 max), ML-DSA-44
     (3,906 B), ML-DSA-65 (5,435 B), ML-DSA-87 (7,393 B).
   - `Requires12Kb`: SLH-DSA-SHA2-128s / SHAKE-128s (8,062 B; leaves only
     130 B under 8,192 B).
   - `Exceeds12Kb`: SLH-DSA-192s (16,446 B) and SLH-DSA-256s (30,030 B).
3. **PDA Off-Curve Custody Rule:** PDAs are off-curve and quantum-safe from
   day 1. PDAs MUST NOT register PQ keys; only the legacy Ed25519 authorities
   controlling PDAs, Stake accounts, or BPF Upgradeable programs register
   recovery roots in `pq-key-registry`.

### 5. Compiled Rust Q-Day Simulator Verification and Benchmarks

Reproducible standalone Rust `--release` harness at
[0xNyk/solana-qday-simulator](https://github.com/0xNyk/solana-qday-simulator)
(`cargo run --release`, 8-core Intel Xeon, `rustc 1.85.1`, 200ms slots)
using real NIST PQ crates (`fips204`, `tide-fn-dsa`, `fips205`) and
`ed25519-dalek`, alongside the Agave v5.0 patch (`apfitzge/agave#23`,
`420/420` unit tests passing):

- **4-Phase Cutover Across 5 Legacy Ed25519 Fixtures:** Native SOL wallet,
  SPL Token ATA, Token-2022 TransferFee ATA, Stake Account, and BPF Loader
  Upgradeable `ProgramData`. All **5/5** fixtures recovered cleanly across
  ML-DSA-44, FN-DSA-512, and SLH-DSA-SHA2-128s with 100% ledger invariants
  and **5/5** replay attempts blocked via `ReplayNonceMismatch`.
- **Stateful DoS Verification (1,000 Adversarial Txs):** **1,000/1,000**
  rejected (100.0%). All **800** Stage-1 drops (400 Ed25519 drains, 200
  forged PQ signatures, 200 bad proof depths) triggered **0 AccountsDB
  lookups**. Only the 200 valid-signature wrong-root txs reached Stage 2 and
  failed cleanly on `RegistryRootMismatch`.

#### Exact 8 KB (SIMD-0742) vs. 12 KB (Solana 3.0) Wire Matrix

| Scheme | Witness (B) | Total Wire (B) | 8 KB Cap | 12 KB Cap |
|---|---:|---:|:---:|:---:|
| FN-DSA-512 (0x02) | 1,737 | 1,906-1,992 | 5/5 PASS | 5/5 PASS |
| ML-DSA-44 (0x01) | 3,906 | 4,075-4,161 | 5/5 PASS | 5/5 PASS |
| SLH-DSA-128s (0x03) | 8,062 | 8,231-8,317 | 0/5 FAIL | 5/5 PASS |

Under 8,192 B, SLH-DSA-SHA2-128s overflows all 5 fixtures by `39 B` to
`125 B`; under 12,288 B, all 5 pass with `3,971 B` to `4,057 B` headroom.

#### Two-Stage Latency and 8-Core Throughput (200ms Slots)

| Scheme | Stage 1 p50 | Stage 2 p50 | Total p50 | 8-Core tx/s | /200ms (50%) |
|---|---:|---:|---:|---:|---:|
| FN-DSA-512 | 16.64 us | 0.24 us | 16.88 us | 398,815 | 39,881 |
| ML-DSA-44 | 97.56 us | 0.24 us | 97.81 us | 79,292 | 7,929 |
| SLH-DSA-128s | 278.44 us | 0.30 us | 278.73 us | 27,467 | 2,747 |

Stage 2 AccountsDB lookup adds only `0.24-0.30 us` p50 (<1.5% of total
latency), proving zero-cost DoS isolation for honest recovery traffic.

## Impact

- **Validators:** Provides an auditable, DoS-safe Q-Day hard-fork recovery
  path with zero AccountsDB amplification during hostile packet floods.
- **Wallets and Custody Providers:** Enables hardware wallets, MPC setups,
  Squads multisigs, and Realms treasuries to pre-register PQ recovery roots
  for their controlling Ed25519 authorities before Q-Day.
- **Users:** Preserves 100% recovery across Native SOL, SPL Token, Token-2022,
  Stake authorities, and Upgradeable Program authorities after Ed25519 kill.

## Security Considerations

- **Stateless DoS Isolation:** Stage 1 rejects invalid proof depths,
  non-canonical key sets, oversized witnesses, and forged PQ signatures
  before any Bank or AccountsDB touch.
- **Cross-Fork Replay Protection:** Binding `fork_id` and `wallet` inside
  `domain_payload` prevents a recovery signature on one restart fork from
  being replayed on an alternative restart candidate.
- **Recovery Replay Protection:** Stage 2 enforces nonce progression
  (`ReplayNonceMismatch`) so recovered accounts cannot be replayed.
- **Pre-Q-Day Update Security:** `pq-key-registry` `#67` signature-authenticated
  updates replace legacy commit-reveal to prevent bearer-unlock front-running.

## Backwards Compatibility

- Pre-Q-Day behavior is 100% unchanged while `qday_disable_ed25519` and
  `qday_registry_recovery` remain inactive.
- Stage 2 accepts both legacy v1 (114 B) and `pq-key-registry` `#67` (82 B,
  `account_version = 1`) account layouts from the Q-Day snapshot, subject to
  finalizing against merged upstream `pq-key-registry` `#67` and `#68`.

## Conformance

Reference implementation in `apfitzge/agave#23` (`420/420` unit tests
passing) and standalone compiled Rust simulator at
[0xNyk/solana-qday-simulator](https://github.com/0xNyk/solana-qday-simulator)
reproduce 100% Ed25519 rejection, 0 AccountsDB lookups on all Stage-1
adversarial drops, 5/5 recovery across all 3 PQ schemes, and 5/5 replay
rejection.
