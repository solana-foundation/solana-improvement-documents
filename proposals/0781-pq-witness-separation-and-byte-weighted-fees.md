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
   65-byte Ed25519 baseline, preventing ML-DSA-44 transactions from exhausting
   `DEFAULT_MAX_DATA_SHREDS_PER_SLOT = 32,768` at 12.1% to 16.1% of a 60M CU
   block.
2. **Feature-Gated Byte-Weighted Signature Witness Fee:** Charges
   `ceil(excess_witness_bytes / 64) * lamports_per_signature` in addition to
   the base signature fee when `enable_pq_witness_byte_pricing` is active,
   eliminating the 58.34x witness byte-per-lamport subsidy (3,734 B ML-DSA-44
   vs. 64 B Ed25519 at a flat 5,000 lamports).
3. **Merkle-Committed Prunable PQ Witness Plane:** Separates typed signature
   witnesses (`scheme || bump || public_key || signature`) from base
   transaction messages into a prunable `EntryWitnessBundle` committed by a
   domain-separated SHA-256 Merkle root (`witness_root`), cutting
   post-finality blockstore and archival RPC egress bytes by 96.8% to 98.3%
   while closing the gap where `Entry::hash_transactions` commits only to raw
   signature bytes.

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

### Three Concrete Failure Modes Before Mainnet Activation

1. **Shred-Cap Block Starvation for 0.0414 SOL/slot (0.207 SOL/sec):** Only
   **4,138** minimal 2-signer ML-DSA-44 transactions fill all 32,768 data
   shreds (31.55 MB) while consuming **7.86M CUs (13.10% of a 60M CU block,
   7.86% of a 100M CU block)**. `CostTracker::try_add` accepts every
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
   Falcon-512 at 666 B, SLH-DSA-128s at 7,856 B). Pricing excess witness bytes
   is scheme-agnostic and scales automatically with wire footprint.
3. **Fractional Byte-Weighted Fee Multipliers (0.25x or 0.5x Parity):**
   Charging 25% of Ed25519 parity (1,250 lamports per 64 excess bytes = 77,500
   lamports per ML-DSA-44 sig) lowers user cost while raising flood cost by
   15.5x (~20,000 SOL/TB). This SIMD specifies **1.0x Ed25519 parity** (5,000
   lamports per 64 excess bytes = 295,000 lamports per ML-DSA-44 sig) as the
   conservative baseline with zero storage subsidy; cluster governance may
   adjust `WITNESS_FEE_UNIT_BYTES` if witness pruning is universally deployed.
4. **Keeping Witnesses Permanently Inline in Primary Blockstore:** Retaining
   96.8% to 98.3% signature overhead forces every archival validator and RPC
   node to store and serve ~13 TB/day of expired post-finality signatures.
   Separating witnesses behind `witness_root` enables safe pruning.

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
`0`. For ML-DSA-44 (3,734 B), this returns `3,669` per signature.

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
CUs/byte. Charging **4 CUs per excess witness byte** guarantees saturating
32,768 data shreds requires **215.4% to 216.1%** of a 60M CU block and
**129.2% to 129.7%** of a 100M CU block across 1-, 2-, and 3-signer ML-DSA-44
transactions. `CostTracker` therefore rejects shred starvation before shred
utilization exceeds 46.4% on 60M CU blocks (77.3% on 100M CU blocks), while
adding only 14,676 CUs per ML-DSA-44 signer.

### 4. Byte-Weighted Signature Witness Fee (`solana-fee`)

Extend `FeeFeatures` with `pub enable_pq_witness_byte_pricing: bool` (wired
from `Bank::fee_features`). Define:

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

When `fee_features.enable_pq_witness_byte_pricing` is true,
`calculate_fee_details_for_tx` MUST add
`calculate_witness_fee(excess_witness_bytes_for_tx(tx),
lamports_per_signature)` to the base signature fee:

- Ed25519 (any version): `0` excess bytes -> `0` witness fee (5,000 lam/sig).
- 1-sig ML-DSA-44: `3,669` excess B -> 58 units -> `295,000` lamports.
- 2-sig ML-DSA-44: `7,338` excess B -> 115 units -> `585,000` lamports.
- 3-sig ML-DSA-44: `11,007` excess B -> 172 units -> `875,000` lamports.

This raises raw blockstore flood cost from **1,296 to 1,317 SOL/TB** up to
**76,467 to 76,809 SOL/TB** (a **58.3x to 59.0x** increase).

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
  with `witnessRoot` + `base_messages` at **96.8% to 98.3% lower storage**
  and **~99% lower JSON egress** for PQ blocks.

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

## Impact

- **Validators:** Prevents 0.041 SOL/slot shred starvation attacks and reduces
  long-term archival blockstore disk footprint for PQ blocks by 96.8% to 98.3%.
- **RPC Providers:** Eliminates the 2.02x JSON egress amplification bomb for
  historical queries when combined with `omitSignatures`, while charging
  attackers 58.5x more per TB of raw blockstore growth.
- **Geyser / Yellowstone gRPC Subscribers:** Eliminates unpriced 13.63 TB/day
  PQ spam floods and enables witness-free streaming modes for indexers that do
  not re-verify finalized signatures.

## Security Considerations

- **Full Witness Commitment:** `witness_root` binds `scheme`, `bump`,
  `public_key`, `signature`, and `tx_index` via domain-separated SHA-256,
  closing the gap where `Entry::hash_transactions` commits only to raw
  signature bytes.
- **Compute-Unit and Fee DoS Mitigation:** Pricing excess witness bytes in
  both `CostModel` and `solana-fee` prevents low-CU, high-byte transactions
  from starving block compute capacity via the 32,768 data-shred ceiling or
  flooding validator disks at a 58.34x discount.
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
