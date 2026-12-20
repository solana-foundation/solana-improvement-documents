---
simd: '0781'
title: PQ Witness Separation and Byte-Weighted Fees
authors:
  - 0xNyk (Vardek / Builderz)
category: Standard
type: Core
status: Draft
created: 2026-12-20
feature: PqWtDev111111111111111111111111111111111111
---

## Summary

This proposal closes three coupled denial-of-service and storage-economics
vulnerabilities introduced by large post-quantum (PQ) signatures in SIMD-0759
(TxV2, ML-DSA-44) and SIMD-0742 (8 KB transactions):

1. **Cost-Model Witness-Byte Pricing:** Charges `SIGNATURE_WITNESS_BYTE_COST
   = 4` compute units (CUs) per signature witness wire byte exceeding the
   65-byte Ed25519 baseline, physically capping 2-signer ML-DSA-44 spam in a
   60M CU block at 15,187 data shreds (46.35% of the 32,768 data-shred limit)
   and blocking shred starvation outright.
2. **Feature-Gated Byte-Weighted Signature Witness Fee:** Eliminates the
   58.34x witness byte-per-lamport subsidy (3,734 B ML-DSA-44 vs. 64 B
   Ed25519 at a flat 5,000 lamports) when `enable_pq_witness_byte_pricing`
   is active. Specifies both the static 1.0x parity baseline
   (`ceil(excess_witness_bytes / 64) * lamports_per_signature`) and the
   recommended congestion-aware convex witness fee curve (50 lamports/B base,
   `U_target = 50%`, `k = 20`, 21x cap), which cuts honest DeFi fees by
   35.4% below static parity while raising sustained shred-starvation attack
   cost 771x over flat fees (574,889 SOL/hr).
3. **Merkle-Committed Prunable PQ Witness Plane:** Separates typed signature
   witnesses (`scheme || bump || public_key || signature`) from base
   transaction messages into a prunable `EntryWitnessBundle` committed by a
   domain-separated SHA-256 Merkle root (`witness_root`), cutting
   post-finality blockstore growth by 75.6% on realistic 5,000 TPS DeFi
   blocks (96.8% to 98.3% on pure PQ spam entries) and RPC JSON-hex egress by
   82.4% while closing the gap where `Entry::hash_transactions` commits only
   to raw signature bytes.

All three changes are feature-gated behind `enable_pq_witness_byte_pricing`
and preserve exact backwards compatibility for Ed25519 Legacy, V0, V1, and V2
transactions.

## Motivation

### Measured Baseline on `apfitzge/agave` (`6f54b247`)

Under SIMD-0759, an ML-DSA-44 typed signature occupies **3,734 wire bytes**
(`1 B scheme + 1 B bump + 1,312 B public_key + 2,420 B signature`), compared
to **64 bytes** for Ed25519 (65 bytes in TxV2). In `apfitzge/agave`
(`5.0.0-alpha.2`):

- `fee/src/lib.rs` (`calculate_signature_fee`) charges a flat `5,000`
  lamports per signature regardless of scheme or wire size (a **58.34x**
  witness byte-per-lamport subsidy).
- `cost-model/src/cost_model.rs` (`get_signature_cost`) charges a flat
  `SIGNATURE_COST = 720` CUs per signature, and `INSTRUCTION_DATA_BYTES_COST`
  applies only to instruction data, never to signature bytes.
- `cost-model/src/shred_limit.rs` enforces
  `DEFAULT_MAX_DATA_SHREDS_PER_SLOT = 32,768`. In `agave-shred-wire-format`
  (32:32 chained Merkle shreds, `MERKLE_PROOF_ENTRIES = 6`), each 1,203-byte
  data shred carries **963 bytes** of serialized entry payload, yielding an
  exact hard slot ceiling of **31,555,584 bytes (31.56 MB/slot)**, or
  **13.63 TB/day** at 200ms slots.
- `transaction-status-client-types/src/lib.rs` (`UiSignature::MlDsa44`)
  hex-encodes both `signature` (4,840 chars) and `public_key` (2,624 chars)
  into JSON (~7,527 B for 1 sig, ~15,053 B for 2 sigs), amplifying 1 TB of raw
  ML-DSA-44 blockstore into **1.95 to 1.98 TB** of JSON RPC egress per client.

Direct measurement against `apfitzge/agave` crates (`solana-fee`,
`solana-cost-model`, `solana-entry`, `solana-transaction-status-client-types`,
`agave-shred-wire-format`) using minimal System Program transactions (150 CU
budget, 32 KiB loaded accounts, 64-tx `Entry` batches) confirms the baseline:

| Profile (Before) | Wire (B) | CU/Tx | Fee (lam) | Shred Tx/Slot | 60M CU% |
|---|---:|---:|---:|---:|---:|
| Ed25519 1-sig V1 | 187 | 1,179 | 5,000 | 167,960 | 330.0% |
| Ed25519 2-sig V1 | 284 | 1,899 | 10,000 | 110,769 | 350.6% |
| ML-DSA-44 1-sig | 3,857 | 1,179 | 5,000 | 8,179 | 16.1% |
| ML-DSA-44 2-sig | 7,624 | 1,899 | 10,000 | 4,138 | 13.1% |
| ML-DSA-44 3-sig | 11,391 | 2,619 | 15,000 | 2,770 | 12.1% |

| Profile (Before) | 100M CU% | Starves? | Slot SOL | SOL/TB | JSON/Wire |
|---|---:|---|---:|---:|---:|
| Ed25519 1-sig V1 | 198.0% | No | 0.8398 | 26,613.4 | 1.42x |
| Ed25519 2-sig V1 | 210.4% | No | 1.1077 | 35,103.1 | 1.42x |
| ML-DSA-44 1-sig | 9.6% | Yes | 0.0409 | 1,296.1 | 2.02x |
| ML-DSA-44 2-sig | 7.9% | Yes | 0.0414 | 1,311.5 | 2.02x |
| ML-DSA-44 3-sig | 7.3% | Yes | 0.0416 | 1,316.7 | 2.02x |

### Independent Ledger-Growth Estimates

Mikhaiel and Ghadafi ([arXiv:2611.34229][p1], Nov 25, 2026, Tables 6, 9, and
13) model Solana's volume (283.89M daily transactions, ~400 TB baseline
ledger) with signatures retained unpruned in ledger history:

| Scheme | Sig Storage | Ledger Growth | Sig Payload / Slot | Median Verify |
| --- | ---: | ---: | ---: | ---: |
| ECDSA | 7.31 TB/yr | +0.87% | 0.095 MB | 32.77 us |
| Falcon-512 | 67.88 TB/yr | +79.37% | 0.880 MB | 30.06 us |
| ML-DSA-44 | 250.76 TB/yr | +316.36% | 3.252 MB | 46.18 us |

Verification cost stays close to the classical baseline, while bytes grow by
up to 34x. The PQ cost is dominated by wire, storage, and archival bytes, not
compute, which is what witness separation and byte-weighted fees target.
Migration urgency compounds this: Khattar et al. ([arXiv:2612.13694][p2], Dec
8, 2026) extend a reusable ~21 s primed attack to Ed25519, so an n=37
classically networked fleet could harvest ~4,114 at-rest keys/day.

[p1]: https://arxiv.org/abs/2611.34229
[p2]: https://arxiv.org/abs/2612.13694

### Three Concrete Failure Modes Before Mainnet Activation

1. **Shred-Cap Block Starvation for 0.0414 SOL/slot (12.42 SOL/min):** Only
   **4,138 to 4,140** minimal 2-signer ML-DSA-44 transactions fill all 32,768
   data shreds (31.56 MB) while consuming **7.86M CUs (13.10% of a 60M CU
   block, 7.86% of a 100M CU block)**. `CostTracker::try_add` accepts every
   transaction, starving **86.9% of block compute capacity** before priority
   fees react to CU congestion.
2. **58.34x Blockstore Flood Subsidy:** Flooding 1 TB of raw validator
   blockstore costs **1,296 to 1,317 SOL/TB** with ML-DSA-44 versus **26,613
   to 35,103 SOL/TB** with Ed25519 (20.3x to 26.8x cheaper per total wire
   byte, 58.34x cheaper per witness byte).
3. **2.02x RPC JSON Egress Amplification and Incomplete PoH Commitment:**
   `UiSignature::MlDsa44` hex-encodes `signature` and `public_key`, so 1 TB
   of ML-DSA-44 blockstore produces **1.95 to 1.98 TB** of JSON egress per
   RPC subscriber. Simultaneously, `Entry::hash_transactions` commits only to
   `signature.signature()`, leaving `scheme`, `bump`, and `public_key`
   uncommitted by the PoH entry hash.

## Alternatives Considered

1. **Raising `DEFAULT_MAX_DATA_SHREDS_PER_SLOT`:** Increasing the shred
   ceiling does not fix the CU-to-byte mismatch and worsens Turbine fanout,
   Reed-Solomon FEC overhead, and validator disk growth (>13.63 TB/day).
2. **Hardcoding a Fixed CU Penalty per ML-DSA-44 Signature:** Per-scheme
   constants require a new consensus change for every future PQ scheme (e.g.,
   FN-DSA-512 / Falcon-512 at 1,565 B typed wire, SLH-DSA-128s at 7,856 B).
   Pricing excess witness bytes is scheme-agnostic and scales automatically
   with wire footprint.
3. **Static Parity vs. Congestion-Aware Convex Witness Pricing:** Static
   1.0x Ed25519 parity (78.125 lamports/B, or 295,000 lamports per ML-DSA-44
   sig in 64 B discrete units) eliminates the storage subsidy but overcharges
   honest DeFi wallets during normal load while still capping sustained flood
   cost at 43,466 to 43,594 SOL/hr. A congestion-aware convex curve (50
   lamports/B base, `U_target = 50%`, `k = 20`, 21x cap) cuts normal-load
   honest fees by 35.4% and raises sustained attack cost 13.2x above static
   parity (574,889 SOL/hr).
4. **Keeping Witnesses Permanently Inline in Primary Blockstore:** Retaining
   full PQ witnesses forces every archival validator and RPC node to store
   and serve multiple TB/day of expired post-finality signatures. Separating
   witnesses behind `witness_root` enables safe post-finality pruning.

## New Terminology

- **Excess Signature Witness Bytes (`excess_signature_witness_bytes`):** For
  each typed signature in a transaction, wire length
  `1 + usize::from(!public_key.is_empty()) + public_key.len() +
  signature.len()` minus `SIGNATURE_WITNESS_BASELINE_BYTES = 65`, saturated at
  zero and summed across all signatures in the transaction.
- **Pruned Entry (`PrunedEntry`):** A compact ledger entry containing
  `num_hashes`, `hash`, `witness_root`, and `base_messages` with typed
  signature witnesses detached.
- **Entry Witness Bundle (`EntryWitnessBundle`):** Detached list of
  `DetachedTransactionWitness` records corresponding to a `PrunedEntry`,
  committed by `witness_root` and stored in a prunable `pq_witness` column
  family.

## Detailed Design

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in RFC 2119 and RFC 8174.

### 1. Feature Gate

Introduce a new runtime feature gate in `agave-feature-set`:

- Identifier: `enable_pq_witness_byte_pricing`
- Snapshot field: `FeatureSnapshot::enable_pq_witness_byte_pricing: bool`
- When inactive, all signature costs and base signature fees MUST remain
  bit-for-bit identical to pre-activation behavior.

### 2. Static Metadata Extraction (`solana-runtime-transaction`)

During static transaction sanitization in both
`RuntimeTransaction<SanitizedVersionedTransaction>` and
`RuntimeTransaction<SanitizedTransactionView<D>>`, compute and cache
`excess_signature_witness_bytes: u64` inside `CachedTransactionMeta`:

```rust
pub const SIGNATURE_WITNESS_BASELINE_BYTES: u64 = 65;

pub fn compute_excess_signature_witness_bytes<'a>(
    signatures: impl Iterator<Item = TypedSignature<'a>>,
) -> u64 {
    signatures
        .map(|sig| {
            let has_pk = usize::from(!sig.public_key().is_empty());
            let wire_len = 1usize
                .saturating_add(has_pk)
                .saturating_add(sig.public_key().len())
                .saturating_add(sig.signature().len()) as u64;
            wire_len.saturating_sub(SIGNATURE_WITNESS_BASELINE_BYTES)
        })
        .fold(0u64, u64::saturating_add)
}
```

Expose `fn excess_signature_witness_bytes(&self) -> u64` on
`TransactionMeta`. For Ed25519 (64 B legacy/V0/V1 or 65 B V2), this returns
`0`. For ML-DSA-44 (3,734 B), this returns `3,669` per signature. For
FN-DSA-512 (1,565 B), this returns `1,500` per signature.

### 3. Cost Model Witness-Byte Accounting (`solana-cost-model`)

Define in `cost-model/src/block_cost_limits.rs`:

```rust
pub const SIGNATURE_WITNESS_BYTE_COST: u64 = 4;
```

In `CostModel::get_signature_cost(transaction, feature_set)`, when
`enable_pq_witness_byte_pricing` is active:

```rust
base_cost.saturating_add(
    transaction
        .excess_signature_witness_bytes()
        .saturating_mul(SIGNATURE_WITNESS_BYTE_COST),
)
```

**Calibration Proof:** At 32,768 data shreds x 963 B = 31,555,584 B/slot, a
60M CU block allocates 1.901 CUs/byte and a 100M CU block allocates 3.169
CUs/byte. Charging **4 CUs per excess witness byte** raises a 2-signer
ML-DSA-44 spam transaction to 31,251 CU and guarantees saturating 32,768 data
shreds requires **215.4% to 216.1%** of a 60M CU block and **129.2% to
129.7%** of a 100M CU block across 1-, 2-, and 3-signer ML-DSA-44
transactions. `CostTracker` physically caps 2-signer ML-DSA-44 spam in a
60M CU block at **1,919 transactions (15,187 data shreds = 46.35% of
32,768)**, blocking shred starvation outright even if an attacker burns SOL,
while adding only 14,676 CUs per ML-DSA-44 signer.

### 4. Byte-Weighted Signature Witness Fee (`solana-fee`)

Extend `FeeFeatures` with `pub enable_pq_witness_byte_pricing: bool` (wired
from `Bank::fee_features`).

#### 4.1 Static Parity Baseline

The reference implementation defines a stateless discrete parity baseline:

```rust
pub const WITNESS_FEE_UNIT_BYTES: u64 = 64;

pub fn calculate_witness_fee(
    excess_witness_bytes: u64,
    lamports_per_signature: u64,
) -> u64 {
    excess_witness_bytes
        .div_ceil(WITNESS_FEE_UNIT_BYTES)
        .saturating_mul(lamports_per_signature)
}
```

Under this baseline, Ed25519 pays 5,000 lam/sig (0 excess B), 1-sig ML-DSA-44
pays 295,000 lamports (58 units), 2-sig pays 585,000 lamports, and 3-sig pays
875,000 lamports, raising raw flood cost from 1,296 to 1,317 SOL/TB up to
76,467 to 76,809 SOL/TB (58.3x to 59.0x).

#### 4.2 Recommended Congestion-Aware Convex Witness Fee Curve

To avoid overcharging honest DeFi users during normal load while making
sustained shred-starvation floods economically prohibitive, this SIMD
RECOMMENDS a congestion-aware convex witness fee market parameterized as:

```rust
pub const SIGNATURE_WITNESS_BASELINE_BYTES: u64 = 65;
pub const SIGNATURE_WITNESS_BYTE_COST_CU: u64 = 4;
pub const BASE_WITNESS_FEE_LAMPORTS_PER_BYTE: u64 = 50;
pub const SLOT_WITNESS_TARGET_RATIO_BPS: u64 = 5_000;
pub const CONGESTION_CURVE_K: u64 = 20;
```

Let `U` be slot witness shred utilization (`0.0 <= U <= 1.0`) against the
slot witness budget, with target ratio `U_target = 0.50` (5,000 bps). The
convex multiplier `M(U)` and per-transaction signature fee are:

```text
M(U) = 1.0                                      if U <= 0.50
M(U) = 1.0 + 20.0 * ((U - 0.50) / 0.50)^2       if U > 0.50   (cap: 21.0x)
fee  = num_sigs * 5_000 + round(excess_witness_bytes * 50 * M(U))
```

**Verified Economic Stress-Test Comparison** (2-signer ML-DSA-44 spam,
7,620 B/tx, 7,338 excess witness B, 4,140 txs/slot to saturate 32,768 data
shreds at 200ms slots; honest fees evaluated at normal load `U <= 50%`):

| Fee Model | Slot SOL | Min SOL | Hr SOL | vs Flat |
|---|---:|---:|---:|---:|
| Flat 5,000 lam/sig | 0.0414 | 12.42 | 745.2 | 1.0x |
| Linear parity (78.125 lam/B) | 2.4148 | 724.44 | 43,466.1 | 58.3x |
| Discrete parity (ceil(W/64)*5k) | 2.4219 | 726.57 | 43,594.2 | 58.5x |
| Piece-wise (78/117/195 lam/B) | 4.3120 | 1,293.61 | 77,616.3 | 104.2x |
| Convex (50 lam/B, k=20, 21x) | 31.9397 | 9,556.59 | 574,889.0 | 771.5x |

*Note: Convex `Min SOL` (9,556.59) and `Hr SOL` (574,889.0) include the slot-0
utilization ramp from `U = 0` to `U = 1` (~6.63 SOL in slot 0, then 31.9397
SOL/slot).*

| Fee Model | 1-sig ML-DSA | 2-sig ML-DSA | 1-sig FN-DSA |
|---|---:|---:|---:|
| Flat 5,000 lam/sig | 5,000 lam | 10,000 lam | 5,000 lam |
| Linear parity (78.125 lam/B) | 291,641 lam | 583,281 lam | 122,188 lam |
| Discrete parity (ceil(W/64)*5k) | 295,000 lam | 585,000 lam | 125,000 lam |
| Piece-wise (78/117/195 lam/B) | 354,401 lam | 1,041,550 lam | 122,000 lam |
| Convex (50 lam/B, k=20, 21x) | 188,450 lam | 376,900 lam | 80,000 lam |

Under the recommended convex curve at normal DeFi load (`U <= 50%`):

- **Zero Ed25519 Regression:** 1-signer Ed25519 remains `5,000 lamports`
  (`0.000005 SOL`).
- **35.4% Lower Honest PQ Fees vs. Static Parity:** 1-sig ML-DSA-44 costs
  `0.000188 SOL` (2-sig `0.000377 SOL`) and 1-sig FN-DSA-512 costs
  `0.000080 SOL` (2-sig `0.000160 SOL`, an automatic **57.5% discount**
  rewarding compact PQ schemes without scheme-specific hardcoding).
- **771x Stronger Sustained DoS Defense:** Saturating 32,768 data shreds
  triggers the quadratic surge up to 21x, costing **31.94 SOL/slot**
  (**9,556.6 SOL/min**, **574,889 SOL/hr**, 13.2x above static parity).
- **Defense in Depth:** Combined with `SIGNATURE_WITNESS_BYTE_COST = 4 CU/B`,
  `CostTracker` blocks shred starvation at 46.35% shred utilization on 60M CU
  blocks regardless of attacker budget.

### 5. Merkle-Committed Prunable PQ Witness Plane (`solana-entry`)

Add `solana_entry::witness` defining:

- **Domain-Separated Witness Leaf Hash:**

```text
leaf_hash(tx_index, sig) = SHA256(
    "solana-pq-witness-leaf-v1"
    || le_u32(tx_index)
    || u8(scheme)
    || u8(bump)
    || le_u32(public_key.len())
    || public_key
    || le_u32(signature.len())
    || signature
)
```

- **`witness_root`:** SHA-256 Merkle tree root (`solana_merkle_tree`) over
  all `leaf_hash` values in an `Entry` in transaction and signature order
  (`Hash::default()` for tick entries with zero transactions).
- **Split and Reconstruction:**
  - `split_entry_witnesses(&Entry) -> (PrunedEntry, EntryWitnessBundle)`
    detaches typed signatures while storing `witness_root` and
    `base_messages`.
  - `verify_witness_bundle(&PrunedEntry, &EntryWitnessBundle) -> bool`
    recomputes `witness_root` and verifies count and ordering.
  - `reconstruct_entry(&prev_hash, &PrunedEntry, &EntryWitnessBundle)`
    reconstructs the exact `Entry` and verifies both `witness_root` and PoH
    `next_hash(prev_hash, num_hashes, &transactions) == pruned.hash`.
- **Blockstore Column Family and Pruning:** Validators persist `PrunedEntry`
  in the primary ledger store and `EntryWitnessBundle` in a dedicated
  `pq_witness` RocksDB column family keyed by `(slot, entry_index)`. After a
  slot is rooted, finalized, and past the node's retention window (e.g., 1
  epoch), the node MAY drop `pq_witness` entries via `delete_range_cf`.
- **RPC and Geyser Integration:** Composes with `omitSignatures` on
  `getBlock` / `getTransaction`, allowing RPC nodes to serve pruned blocks
  with `witnessRoot` + `base_messages` at **75.6% lower blockstore** on
  5,000 TPS DeFi blocks (**96.8% to 98.3%** on pure PQ spam entries) and
  **82.4% lower JSON-hex RPC egress**.

#### 5.1 Slot-Scoped PQ Pubkey Deduplication (Optional Wire Optimization)

Within a single 200ms slot, real Solana mainnet traffic exhibits 48.83% mean
signer repetition (51.08% median, 56.97% p90, 60.57% max across 28 contiguous
finalized slots `483,852,704..=483,852,731`, 8,596 non-vote transactions, 0
vote transactions). To reduce live Turbine bandwidth without adding cross-slot
state, the `EntryWitnessBundle` MAY carry an append-only per-scheme
`PqPubkeyTableDelta` and replace repeated inline PQ public keys with 2-byte
`u16` little-endian indices (`IndexedPqWitness`):

- **Table delta:**
  `[scheme: u8][base_index: u16 LE][delta_count: u16 LE][pk_0..]`, strictly
  unique, bounded at `MAX_PUBKEY_TABLE_ENTRIES = 4,096` per scheme per slot,
  and reset at every 200ms slot boundary.
- **Indexed witness:** `[scheme: u8][bump: u8][table_index: u16 LE][sig]`
  (saves 1,310 B per repeated ML-DSA-44 signer and 895 B per repeated
  FN-DSA-512 signer).
- **Commitment:** `witness_root` binds `SHA256(DOMAIN_PUBKEY_TABLE || delta)`
  alongside `indexed_witnesses`. Duplicate keys, out-of-range indices, and
  unreferenced keys MUST fail block validation.
- **Fee invariance:** Byte-weighted witness fees and
  `SIGNATURE_WITNESS_BYTE_COST` MUST continue pricing each transaction's
  uncompressed inline witness size so fees remain independent of intra-slot
  transaction ordering.
- **Validator cross-entry dependency (Turbine delivery):** Append-only
  `PqPubkeyTableDelta` adds zero buffering delay on the leader, but under
  out-of-order Turbine shred delivery a validator MUST decode prior deltas
  `0..k-1` before expanding or sigverifying Entry `k`. By contrast, per-entry
  dedup has zero cross-entry dependency at lower witness savings (15.64%
  FN-DSA-512 and 9.61% ML-DSA-44 vs. 28.97% and 17.78% slot-scoped).
- **Single-threaded index assignment:** Because banking threads pack entries in
  parallel, `base_index` and `u16` index assignment MUST run single-threaded at
  the PoH-commit / shredder boundary to guarantee deterministic table indices.
- **Wire boundary (`transactionId` invariance):** `IndexedPqWitness` is
  strictly a block/witness-plane transport encoding and MUST NOT appear in TPU
  QUIC wire transactions, signed messages, or `transactionId` hashes.
- **Verified mainnet impact (200ms slots, 5,000 TPS):**
  - **FN-DSA-512 (`0x02`):** -28.97% witness bytes, -17.98% total slot wire
    bytes, 32:32 Turbine drops from 270.65 to 222.02 Mbps (166.52 Mbps at
    32:16 FEC), 32,768-shred ceiling rises +21.92% (59,485 to 72,525 TPS),
    778.99 us/slot Rust `--release` codec overhead (0.39% of a 200ms slot).
  - **ML-DSA-44 (`0x01`):** -17.78% witness bytes, -14.15% total slot wire
    bytes, 32:32 Turbine drops from 503.28 to 432.06 Mbps (324.04 Mbps at
    32:16 FEC), 32,768-shred ceiling rises +16.49% (31,980 to 37,255 TPS),
    2,101.79 us/slot Rust `--release` codec overhead (1.05% of a 200ms slot).

The reference Rust codec, verifier, unit tests, and 28-slot mainnet benchmark
corpus are reproducible in
[0xNyk/solana-pq-pubkey-dedup](https://github.com/0xNyk/solana-pq-pubkey-dedup).

### Measured Results (Before vs. After Fix)

| Profile | CU/Tx (Before->After) | Fee (Before->After) | 60M CU% (After) |
|---|---:|---:|---:|
| Ed25519 1-sig | 1,179 -> 1,179 | 5,000 -> 5,000 | 330.0% |
| Ed25519 2-sig | 1,899 -> 1,899 | 10,000 -> 10,000 | 350.6% |
| ML-DSA-44 1-sig | 1,179 -> 15,855 | 5,000 -> 295,000 | 216.1% |
| ML-DSA-44 2-sig | 1,899 -> 31,251 | 10,000 -> 585,000 | 215.5% |
| ML-DSA-44 3-sig | 2,619 -> 46,647 | 15,000 -> 875,000 | 215.4% |

| Profile | Starvation Blocked? | SOL/TB (After) | Pruned Entry Drop |
|---|---|---:|---:|
| Ed25519 1-sig | Yes -> Yes | 26,613.4 | 33.8% |
| Ed25519 2-sig | Yes -> Yes | 35,103.1 | 44.8% |
| ML-DSA-44 1-sig | No -> Yes | 76,467.0 (59.0x) | 96.8% |
| ML-DSA-44 2-sig | No -> Yes | 76,722.6 (58.5x) | 97.9% |
| ML-DSA-44 3-sig | No -> Yes | 76,809.1 (58.3x) | 98.3% |

### Block-Level Shredder, FEC, and RPC Stress-Test Results

To validate block-level packing and pruning beyond minimal spam transactions,
200 seeded Monte Carlo slots were simulated per configuration on 1,000 real
mainnet DeFi transactions (Jupiter v6, Kamino, Drift, Raydium, Squads; mean
1.138 signers, 1,370.1 B base body, 111,533 CU) at **200ms slots**, **963 B**
data shreds, and **32:32** Merkle FEC coding sets at **5,000 TPS**:

| Scheme / PQ Mix | Mono Total | Sep 32:32 | Sep 32:16 Wit | Turbine 1x |
|---|---:|---:|---:|---:|
| ML-DSA-44 10% | 3,879.5 | 3,896.8 | 3,636.0 (-6.7%) | 190.6 Mbps |
| ML-DSA-44 50% | 7,350.0 | 7,367.2 | 6,237.0 (-15.3%) | 361.0 Mbps |
| ML-DSA-44 100% | 11,684.0 | 11,701.5 | 9,489.5 (-18.9%) | 573.9 Mbps |
| FN-DSA-512 10% | 3,378.2 | 3,394.4 | 3,258.6 (-4.0%) | 165.9 Mbps |
| FN-DSA-512 50% | 4,786.7 | 4,803.7 | 4,314.9 (-10.2%) | 235.1 Mbps |
| FN-DSA-512 100% | 6,557.9 | 6,576.5 | 5,643.7 (-14.2%) | 322.1 Mbps |

Key verified findings from the 200-slot Monte Carlo stress test:

- **Negligible Dual-Stream FEC Overhead:** Splitting Body and Witness into
  separate 32-shred FEC streams adds only **+0.15% to +0.65%** (~16 to 20
  shreds/slot) of live wire overhead from dual tail-set rounding plus 32 B
  `witness_root` per 64-tx entry.
- **Optional 32:16 Witness FEC:** Lowering witness-plane FEC to `32:16` cuts
  live 5,000 TPS / 100% ML-DSA-44 shreds by **18.9%** (11,701.5 to 9,489.5
  shreds/slot, saving 108.7 Mbps on the 1x Turbine stream).
- **Blockstore Pruning Savings:** At 5,000 TPS and 100% ML-DSA-44, witness
  pruning cuts validator blockstore growth by **75.6%** (**2.427 to 0.593
  TB/day**, 72.8 to 17.8 TB/month).
- **RPC `getBlock` Egress Savings:** At 5,000 TPS and 100% ML-DSA-44, pruned
  RPC responses cut egress by **75.6%** for Base64 (299.6 to 73.2
  Mbps/reader) and **82.4%** for JSON-hex PQ encoding (**416.2 to 73.2
  Mbps/reader**; **449.5 to 79.1 TB/day** across 100 JSON-hex readers).
- **Hard 100% PQ Shred Ceilings:** At 32,768 data shreds/slot, 100% PQ DeFi
  traffic hits a hard wire ceiling of **28,070 TPS** for ML-DSA-44 versus
  **50,055 TPS** for FN-DSA-512.

All simulation scripts, compiled Rust SigVerify benchmarks, raw JSON/CSV
telemetry, and charts are reproducible in
[0xNyk/solana-pq-benchmarks](https://github.com/0xNyk/solana-pq-benchmarks).

## Impact

- **Validators:** Prevents 0.0414 SOL/slot shred starvation attacks (physically
  capped at 46.35% of data shreds on 60M CU blocks and raised to 31.94
  SOL/slot under the convex fee curve) and cuts 5,000 TPS / 100% ML-DSA-44
  archival blockstore growth by 75.6% (2.427 to 0.593 TB/day; 96.8% to 98.3%
  on pure PQ spam entries).
- **RPC Providers:** Eliminates the 2.02x JSON egress amplification bomb for
  historical queries when combined with `omitSignatures`, cutting 100%
  ML-DSA-44 JSON-hex egress by 82.4% (416.2 to 73.2 Mbps/reader) while
  charging attackers up to 771x more under the convex fee curve.
- **Geyser / Yellowstone gRPC Subscribers:** Eliminates unpriced 13.63 TB/day
  PQ spam floods and enables witness-free streaming modes for indexers that do
  not re-verify finalized signatures.

## Security Considerations

- **Full Witness Commitment:** `witness_root` binds `scheme`, `bump`,
  `public_key`, `signature`, and `tx_index` via domain-separated SHA-256,
  closing the gap where `Entry::hash_transactions` commits only to raw
  signature bytes.
- **Compute-Unit and Fee DoS Mitigation:** Pricing excess witness bytes in
  both `CostModel` (`4 CU/B`) and `solana-fee` (convex witness fee curve)
  prevents low-CU, high-byte transactions from starving block compute capacity
  via the 32,768 data-shred ceiling or flooding validator disks at a 58.34x
  discount.
- **No Replay or Malleability Regression:** `reconstruct_entry` enforces
  strict scheme length checks (Ed25519: 0 B pk + 64 B sig; ML-DSA-44: 1,312 B
  pk + 2,420 B sig) and verifies both `witness_root` and PoH `next_hash`
  before returning an `Entry`.

## Backwards Compatibility

- When `enable_pq_witness_byte_pricing` is inactive,
  `CostModel::calculate_cost` and `solana_fee::calculate_fee_details_for_tx`
  return identical outputs to upstream `apfitzge/agave`.
- When active, Legacy, V0, V1, and V2 Ed25519 transactions experience **zero**
  CU change and **zero** fee change.
- Witness pruning is strictly local to post-finality storage and optional RPC
  responses (`omitSignatures`); live gossip, Turbine shred propagation, and
  sigverify remain unchanged.

## Conformance

Reference implementation and unit tests (485/485 passing across
`agave-feature-set`, `solana-runtime-transaction`, `solana-entry`,
`solana-cost-model`, `solana-transaction-status-client-types`, and
`solana-fee`) verify feature-gate parity, shred-cap saturation blocking,
byte-weighted fee calculations, and full `PrunedEntry` + `EntryWitnessBundle`
Merkle and PoH round-trip reconstruction.
