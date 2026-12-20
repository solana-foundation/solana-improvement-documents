---
simd: '0784'
title: Increase TxV1/TxV2 Size Limit to 12288 Bytes
authors:
  - nyk (@0xNyk)
category: Standard
type: Core
status: Idea
created: 2026-12-20
feature: TBD
extends: SIMD-0742
---

## Summary

Increase the maximum serialized size of v1 and v2 transactions from 8,192
bytes (SIMD-0742) to 12,288 bytes (12 KiB) behind a new feature gate. Legacy
and v0 transactions remain capped at 1,232 bytes.

## Motivation

On December 17, 2026, Solana's mainnet post-quantum roadmap was accelerated
to ship 8 KiB transactions in January 2027 (SIMD-0742), followed in February
2027 by 12 KiB transactions, native post-quantum transaction signatures
starting with ML-DSA-44 (SIMD-0759), and post-quantum consensus safety
(SIMD-0772).

Under SIMD-0759, v2 transactions share the same maximum serialized size as v1
transactions and carry each non-Ed25519 signer's scheme identifier, bump,
public key, and signature inline so verification remains stateless. An
ML-DSA-44 typed signature (scheme `0x01`) consumes exactly 3,734 bytes:

```text
typed_signature = scheme (1 B)
               || bump (1 B)
               || public_key (1,312 B)
               || signature (2,420 B)
                = 3,734 bytes
```

Each signer also requires a 32-byte address in the inline `Addresses` array
(3,766 bytes total per ML-DSA-44 signer), and every v1/v2 transaction has a
42-byte fixed header (`VersionByte` 1 B + `LegacyHeader` 3 B +
`TransactionConfigMask` 4 B + `LifetimeSpecifier` 32 B + `NumInstructions`
1 B + `NumAddresses` 1 B). Because v1 and v2 transactions inline all account
addresses without Address Lookup Tables (ALTs), the 8,192-byte limit from
SIMD-0742 breaks common multi-signer and high-account post-quantum workflows:

- **Two ML-DSA-44 signers** (gasless/sponsored fee payer + user, new account
  or mint creation, 2-of-N multisig / Squads vault execution, or DeFi CPI):
  `TypedSignatures` alone takes 7,468 bytes, leaving only 724 bytes for the
  entire message (618 bytes after the 42-byte fixed header and two 32-byte
  signer addresses). At 32 bytes per inline address, that fits at most ~15-17
  additional accounts with minimal instruction data. A realistic 32-address
  DeFi CPI or Squads vault execution (8,754 bytes) fails under 8,192 bytes.
- **Three ML-DSA-44 signers** (3-of-N multisig, or sponsored fee payer, user,
  and a newly created keypair): `TypedSignatures` alone takes 11,202 bytes,
  which exceeds 8,192 bytes by 3,010 bytes before the message is even counted.
- **One ML-DSA-44 signer with 128 accounts** (SIMD-0743 account-lock limit):
  128 inline addresses (4,096 bytes) + 3,734-byte signature + 42-byte header +
  config/instruction overhead (~8,280 bytes) fails under 8,192 bytes.

### Verified Byte Budget Across Transaction Limits

Remaining bytes for the serialized message (everything prior to
`TypedSignatures`) by ML-DSA-44 signer count:

| Signers | Sig Bytes | Left (1,232 B) | Left (8,192 B) | Left (12,288 B) |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 3,734 B | -2,502 B | 4,458 B | 8,554 B |
| 2 | 7,468 B | -6,236 B | 724 B | 4,820 B |
| 3 | 11,202 B | -9,970 B | -3,010 B | 1,086 B |
| 4 | 14,936 B | -13,704 B | -6,744 B | -2,648 B |

Representative v2 transaction sizes (42 B fixed header + 32 B/addr + 4 B per
config value + 4 B/ix header + ix account indexes + ix data + typed sigs):

| Workload (TxV2) | Size | 8,192 B | 12,288 B |
| --- | ---: | --- | --- |
| 1 ML-DSA-44, minimal transfer (3 addrs, 1 ix) | 3,890 B | Fit | Fit |
| 1 ML-DSA-44, DeFi swap (32 addrs, 3 ix, 160 B) | 5,020 B | Fit | Fit |
| 1 ML-DSA-44, max 128 addrs (4 ix, 256 B) | 8,280 B | Fail | Fit |
| 2 ML-DSA-44, sponsored transfer (4 addrs, 1 ix) | 7,656 B | Fit | Fit |
| 2 ML-DSA-44, token + ATA + fee (10 addrs, 2 ix) | 7,922 B | Fit | Fit |
| 2 ML-DSA-44, DeFi CPI / Squads (32 addrs, 3 ix) | 8,754 B | Fail | Fit |
| 2 ML-DSA-44, heavy CPI (64 addrs, 4 ix, 256 B) | 9,918 B | Fail | Fit |
| 2 ML-DSA-44 + 1 Ed25519 hybrid (32 addrs, 3 ix) | 8,819 B | Fail | Fit |
| 3 ML-DSA-44, 3-of-N multisig (8 addrs, 1 ix) | 11,584 B | Fail | Fit |
| 3 ML-DSA-44, vault exec (20 addrs, 2 ix, 128 B) | 12,052 B | Fail | Fit |

Raising the shared v1/v2 ceiling from 8,192 to 12,288 bytes unblocks 1-signer
128-account transactions, full 2-signer DeFi/multisig CPIs, hybrid
2-ML-DSA-44 + Ed25519 transitions, and 3-signer ML-DSA-44 multisigs for the
February 2027 mainnet rollout.

Independent academic benchmarks reach the same boundary. Mikhaiel and Ghadafi
([arXiv:2611.34229][p1], Nov 25, 2026, Section 5) find that the 1,232 B
legacy/v0 limit cannot hold Falcon-512 (1,552 B pk+sig) or ML-DSA-44 (3,732 B
pk+sig), and that the 4,096 B v1 limit leaves only 364 B after a single
ML-DSA-44 signer.

[p1]: https://arxiv.org/abs/2611.34229

### Live Edgenet Empirical Proof (Prepared-Key PQ Multisigs)

Even when programs avoid native 3,734-byte inline public keys by caching
20,544-byte prepared ML-DSA-44 key accounts on-chain and verifying signatures
inside SBPF v3, the 8,192-byte TxV2 wire limit still hits before Solana's
1,400,000 CU transaction cap.

Live benchmarks on Solana Edgenet (`solana-core 5.0.0-alpha.2`, 200 ms slots,
`platform-tools v1.59`) using `blueshift-gg/solana-ml-dsa` v0.2.0
([program][e0]) measure this boundary directly in a single TxV2 transaction:

| Multisig (1 TxV2) | Compute | Wire | 8 KiB | 12 KiB | Proof |
| --- | ---: | ---: | --- | --- | --- |
| 2-of-3 prepared | 534,333 CU | 5,202 B | Pass | Pass | [Slot 1393817][e2] |
| 3-of-5 prepared | 801,340 CU | 7,687 B | Pass | Pass | [Slot 1393825][e3] |
| 4-of-5 prepared | ~1.07M CU | ~10.2 KB | Fail | Pass | Wire-capped |

[e0]: https://explorer.solana.com/address/8mCqLSwvvwAhbe3rYFkU92EjS192jdbnnKw5nku6Biya?cluster=custom&customUrl=https%3A%2F%2Fedgenet.solana.com
[e2]: https://explorer.solana.com/tx/839643e0a24cb47c03c649cba86b3cecc6c0b454ce539b3195302a20a196c820?cluster=custom&customUrl=https%3A%2F%2Fedgenet.solana.com
[e3]: https://explorer.solana.com/tx/d10af23da5a4980ae815c321aaa3dd1d5f822ff39262d18cd9c4507632ad11f7?cluster=custom&customUrl=https%3A%2F%2Fedgenet.solana.com

At 3-of-5, one TxV2 transaction consumes 801,340 CU (57.2% of the 1.4M CU
cap) and 7,687 B on the wire, leaving only 505 B under the 8,192 B cap. At
4-of-5, four 2,420-byte ML-DSA-44 signatures require 9,680 B alone (~10,172 B
total wire with contexts and header), exceeding the 8,192 B TxV2 cap even
though ~1.07M CU (4 x ~267k CU) fits comfortably under 1.4M CU. Raising the
v1/v2 ceiling to 12,288 B unblocks single-transaction 4-of-5 prepared-key PQ
multisigs.

## Dependencies

This proposal extends and builds on the following proposals:

- **SIMD-0385: Transaction V1** - Defines the v1 wire format and baseline
  4,096-byte serialized size limit.
- **SIMD-0742: Increase TxV1 Size Limit to 8192 Bytes** - Introduces the
  8,192-byte feature-gated v1 limit and per-version bank size enforcement.
- **SIMD-0759: Typed Transaction Signers** - Introduces v2 transactions
  (`VersionByte = 130`) with ML-DSA-44 typed signatures sharing the v1 size
  limit.

## New Terminology

None.

## Detailed Design

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in [RFC
2119](https://www.ietf.org/rfc/rfc2119.txt) and [RFC
8174](https://www.ietf.org/rfc/rfc8174.txt).

### Serialized Transaction Size Limit

The size check applies to the complete serialized transaction, from the
version byte through the final byte of `Signatures` (v1) or
`TypedSignatures` (v2), measured in raw bytes after decoding any transport or
RPC encoding.

| Transaction Format | Pre-0742 | SIMD-0742 Active | This Feature Active |
| --- | ---: | ---: | ---: |
| Legacy and v0 | 1,232 B | 1,232 B | 1,232 B |
| v1 | 4,096 B | 8,192 B | 12,288 B |
| v2 (when SIMD-0759 active) | 4,096 B | 8,192 B | 12,288 B |

Note that legacy and v0 transactions remain bounded by `PACKET_DATA_SIZE`
(1,232 bytes). In Agave (`runtime-transaction/src/transaction_limits.rs`),
`MAX_LEGACY_AND_V0_TRANSACTION_SIZE` remains `1232`, `MAX_V1_TRANSACTION_SIZE`
remains `4096`, and `MAX_V1_TRANSACTION_SIZE_SIMD_0742` remains `8192`. This
proposal introduces a new constant (e.g.
`MAX_V1_TRANSACTION_SIZE_SIMD_0784 = 12288`, or an equivalent shared v1/v2
constant) selected by `Bank::max_transaction_size(version)` when the new
feature gate is active.

### Feature-Gate Activation Sequence

Validators MUST enforce the limit corresponding to the transaction version
and the feature state of the bank producing or replaying the block:

1. If this proposal's feature gate is active AND SIMD-0742's feature gate
   (`tx_v1_8k_size_limit_enabled`) is active, the maximum serialized size for
   v1 and v2 transactions MUST be 12,288 bytes.
2. If only SIMD-0742 is active, the maximum serialized size for v1 and v2
   transactions MUST be 8,192 bytes.
3. If neither feature gate is active, the maximum serialized size for v1 and
   v2 transactions MUST be 4,096 bytes.
4. For v2 transactions, SIMD-0759 (`enable_tx_v2`) MUST also be active for
   v2 transactions to be accepted at all.

This feature gate SHOULD be activated only after SIMD-0742 is active on the
target cluster, aligned with the February 2027 SIMD-0759 activation window.
If this feature gate is activated on a test cluster without SIMD-0742, client
implementations MUST agree on precedence; requiring both gates (monotonic
ladder: 4,096 -> 8,192 -> 12,288) avoids ambiguous state combinations, matching
Agave's `TransactionAccountLockLimits` pattern (64 -> 96 -> 128).

Exceeding the applicable limit is a sanitization failure. A leader MUST
exclude oversized transactions from its block. A validator MUST reject a
block containing an oversized transaction during replay.

The v1/v2 wire format requires no structural change: `u16` instruction data
lengths already support up to 65,535 bytes, and account-lock limits
(`MAX_V1_ACCOUNTS = 128`) and signature count limits (`MAX_V1_SIGNATURES =
12`) remain enforced independently.

### QUIC Ingestion and Pre-Sigverify Oversized Discard

Following the SIMD-0742 implementation pattern in Agave
(`anza-xyz/agave-block-production` PRs `#105` and `#106`):

- **TPU and TPU-forward QUIC servers** (`streamer/src/nonblocking/quic.rs`,
  `validator/src/commands/run/args/tpu_config.rs`, `core/src/validator.rs`):
  Raise `stream_receive_window_size` and `max_stream_data_bytes` from 8,192
  to 12,288 bytes so valid 12 KiB transactions are not truncated or reset at
  the transport layer. Streams exceeding 12,288 bytes MUST be rejected
  immediately without further buffering.
- **Pre-sigverify size check** (`perf/src/sigverify.rs`,
  `core/src/sigverify.rs`, `core/src/sigverify_stage.rs`): `verify_packet`
  MUST inspect the transaction version and compare the raw packet length
  against the working bank's `max_transaction_size(version)` BEFORE running
  Ed25519 or ML-DSA-44 signature verification. Oversized packets MUST be
  discarded prior to cryptographic verification.

### Shredding, Turbine FEC, and 200ms Slot Interaction

Post-`reduce_slot_time_to_200ms` activation, Solana operates on 200ms slots
(5 slots/second) with `MAX_DATA_SHREDS_PER_SLOT = 32,768` and
`DATA_SHREDS_PER_FEC_BLOCK = 32`. Agave's default unresigned chained Merkle
data shreds (`ShredData::SIZE_OF_PAYLOAD = 1,203` bytes;
`ShredData::capacity(6, false) = 963` bytes of usable entry payload) yield
~31.56 MB of raw data capacity per slot. If retransmitter resigning is enabled
(`resigned = true`, -64 B), usable payload is 899 bytes per shred.

- A maximum-size 12,288-byte transaction spans `ceil(12,288 / 963) = 13`
  unresigned data shreds (or `ceil(12,288 / 899) = 14` resigned shreds),
  compared to 9 data shreds at 8,192 bytes and 2 data shreds at 1,232 bytes.
- Because 13 (or 14) data shreds remain well below
  `DATA_SHREDS_PER_FEC_BLOCK = 32`, a single 12 KiB transaction does not force
  multi-FEC-batch fragmentation on its own and requires no changes to Turbine
  FEC batch sizing, shred payload constants, or entry Merkle hashing.
- Entry serialization and blockstore replay
  (`ledger/src/blockstore_processor.rs`, `entry/src/entry.rs`) already
  support arbitrary-size serialized entries bounded by slot shred limits, so
  no shred wire-format change is required.
- At 32,768 data shreds per slot, the raw payload ceiling (excluding `Entry`
  headers and bincode framing) is 2,568 max-size 12 KiB transactions per slot
  unresigned (2,397 with `resigned = true`), or ~12,840 TPS at 5 slots/sec
  post-`reduce_slot_time_to_200ms`, highlighting why complementary
  byte-weighted fee/cost pricing (such as SIMD-0781) remains important.

### Banking Stage, Cost Model, RPC, and TxV2 Compatibility

- **Banking stage and replay** (`runtime/src/bank.rs`,
  `runtime/src/bank/check_transactions.rs`,
  `core/src/banking_stage/consumer.rs`,
  `core/src/banking_stage/transaction_scheduler/receive_and_buffer.rs`,
  `ledger/src/blockstore_processor.rs`,
  `block-verification-stage/tests/scheduler.rs`): All ingress prechecks,
  block packing, block verification, and replay paths consult
  `Bank::max_transaction_size(version)` for both v1 and v2. Runtime
  transaction constructors that have no bank handle MUST allow up to 12,288
  bytes so bank-level checks remain the single source of truth.
- **Cost model** (`cost-model/src/cost_model.rs`, `conformance/src/cost.rs`):
  This proposal does not modify compute unit (CU) costs or fee schedules;
  byte-weighted witness pricing is intentionally decoupled into a separate
  proposal (SIMD-0781) so the February 2027 limit bump stays minimal and
  orthogonal.
- **RPC** (`rpc/src/rpc.rs`): `decode_wire` MUST raise its decoded size
  ceiling to 12,288 bytes and its Base64 encoded size ceiling to 16,384 bytes
  (`12,288 / 3 * 4 = 16,384` bytes exact, with zero Base64 padding).
  `resolve_transaction_view` MUST validate the decoded size against the
  selected bank's `max_transaction_size(version)`. Read endpoints
  (`getTransaction`, `getBlock`) and Geyser/Bigtable storage encoders MUST
  accommodate 12,288-byte serialized transactions without truncation.

### Edge Cases

- **Epoch boundary activation:** A transaction between 8,193 and 12,288 bytes
  admitted by an active bank MUST be accepted during execution and replay on
  active banks and MUST be rejected if replayed against an inactive bank.
- **Malformed version byte or truncated `TypedSignatures`:** Packets larger
  than 12,288 bytes are dropped at QUIC ingress; packets between 1,233 and
  12,288 bytes with legacy/v0 version bytes are rejected before sigverify.
- **Non-canonical feature state:** If this feature gate is enabled while
  SIMD-0742 is inactive, the monotonic check requires both gates active to
  unlock 12,288 bytes, preventing accidental jumps over SIMD-0742.

### Validator Components Affected

| Validator Component | Impact |
| --- | --- |
| Transaction Execution (Runtime) | Raise v1/v2 bank size cap to 12,288 B |
| Virtual Machine | None (program ABI unchanged) |
| Block Packing | Enforce 12,288 B limit in scheduler/banking |
| Consensus | Replay rejects blocks with tx > 12,288 B |
| Gossip | None |
| Turbine | 12 KiB tx spans up to 13 data shreds |
| Snapshots | None |
| On-Chain Core BPF Programs | None |
| TPU QUIC / Sigverify / RPC | Raise QUIC window, pre-sigverify, RPC caps |

## Alternatives Considered

### Stay at 8,192 Bytes (SIMD-0742 Only)

Keeping the ceiling at 8,192 bytes leaves only 724 bytes of message space
for 2 ML-DSA-44 signers and makes 3 ML-DSA-44 signers impossible. Sponsored
fee payers, multi-party DeFi instructions, and post-quantum multisigs would
be forced into cumbersome multi-transaction staging buffers or Ed25519
fallback fee payers, defeating SIMD-0759's liveness goal.

### Jump Directly to 16 KiB or 64 KiB

A 16 KiB (16,384 B) limit would allow 4 ML-DSA-44 signers (14,936 B of
signatures, 1,448 B message), and 64 KiB would support extreme payloads, but
both multiply per-stream QUIC ingress memory (2x to 8x over 8 KiB) and
worsen unpriced shred-bandwidth exhaustion before byte-weighted fee pricing
(SIMD-0781) is active. A 16 KiB transaction spans 18 data shreds (>50% of a
32-shred FEC batch), and 64 KiB spans 67 shreds (over 2 full FEC batches).
12 KiB is the smallest increment that unlocks 1-signer 128-account, 2-signer
DeFi/Squads, and 3-signer ML-DSA-44 transactions while limiting ingress RAM
growth to 1.5x over SIMD-0742.

### Rely Solely on Witness Separation (SIMD-0781)

Witness separation and pubkey deduplication solve long-term bandwidth,
storage, and per-byte fee economics, but require deeper ledger, entry, and
cost-model changes than a single constant bump. Raising the base v1/v2 limit
to 12 KiB is the clean, minimal near-term bridge for February 2027, while
witness separation and byte-weighted fees address long-term slot bandwidth
and DoS economics orthogonally.

## Impact

- **Users and dApps:** Unlocks 2-signer post-quantum DeFi/CPI and sponsored
  fee-payer flows, 3-signer ML-DSA-44 multisigs, and 1-signer 128-account v2
  transactions without Ed25519 fee payers.
- **Wallets, SDKs, and Relayers:** Must update client-side v1/v2 size checks
  and serialization buffers from 8,192 to 12,288 bytes.
- **RPC Providers and Indexers:** Must accept up to 12,288 raw bytes (16,384
  Base64 bytes) in `sendTransaction` and `simulateTransaction`, and serve
  12 KiB transactions in `getTransaction`, `getBlock`, and Geyser streams.
- **Validator Clients (Agave and Firedancer):** Both clients must ship the
  feature gate, QUIC stream limit bump, pre-sigverify size check, and bank
  enforcement in parity prior to mainnet activation. In Firedancer
  (`src/ballet/txn/fd_txn.h`), `FD_TXN_MTU` is currently `4096UL` and all
  `fd_txn_t` offsets are `ushort` (up to 65,535), so raising `FD_TXN_MTU` to
  `12288UL` requires only buffer/MTU bumps with zero `fd_txn_t` struct layout
  changes.

## Security Considerations

- **QUIC Ingress Memory Amplification:** Raising per-stream receive buffers
  from 8,192 to 12,288 bytes increases worst-case buffered bytes per
  in-flight stream by 50% (1.5x). Validators SHOULD bound total buffered
  bytes across concurrent QUIC connections, enforce stake-weighted QoS
  (SWQoS) connection limits, and immediately reset streams exceeding 12,288
  bytes.
- **Pre-Sigverify CPU DoS:** Validators MUST enforce the version-specific
  size check (`Bank::max_transaction_size`) before running Ed25519 or
  ML-DSA-44 verification so attackers cannot burn sigverify CPU on oversized
  payloads.
- **Unpriced Slot Bandwidth (Post-200ms Slot Activation):** Because ML-DSA-44
  signatures currently pay the same per-signature fee as 64-byte Ed25519
  signatures, larger 12 KiB transactions can fill the 32,768 data-shred slot
  ceiling faster (~2,568 raw max-size txs/slot unresigned; 2,397 resigned) at
  low fee cost once `reduce_slot_time_to_200ms` is active. Activating
  byte-weighted pricing (e.g. SIMD-0781) is RECOMMENDED as a follow-up.
- **Client Parity (Agave and Firedancer):** Any mismatch in the feature-gate
  precedence (SIMD-0742 + this feature) or off-by-one boundary checks at
  12,288 vs 12,289 bytes would cause a consensus fork during block replay.
  Both clients MUST pass the conformance matrix below before activation.

## Drawbacks

- Increases worst-case per-stream QUIC buffer footprint by 1.5x over
  SIMD-0742 (and 3x over pre-SIMD-0742 v1).
- Increases worst-case transaction storage footprint in blockstore, Bigtable,
  and RPC caches by 1.5x over SIMD-0742.
- 12,288 bytes is not a power of two (unlike 4,096 and 8,192), though it is
  an exact multiple of 4,096 bytes (3 x 4 KiB) and 3 bytes (yielding an exact
  16,384-byte Base64 ceiling).

## Backwards Compatibility

Fully backwards compatible. Legacy and v0 transactions remain capped at
1,232 bytes. Existing v1 and v2 transactions up to 8,192 bytes remain valid
before and after activation. No wire format, account layout, or program ABI
changes are introduced.

## Conformance

Use otherwise valid signed transactions with the exact serialized sizes
below. Verify expected behavior through TPU QUIC submission, RPC
`sendTransaction`/`simulateTransaction`, block production, and block replay.
For rejected cases, include a block containing the oversized transaction to
verify that replay rejects the block.

| Format | Bytes | Pre-0742 | 0742 Only | 0742 + This SIMD |
| --- | ---: | --- | --- | --- |
| v1 | 8,192 | Reject | Accept | Accept |
| v1 | 8,193 | Reject | Reject | Accept |
| v1 | 12,288 | Reject | Reject | Accept |
| v1 | 12,289 | Reject | Reject | Reject |
| v2 (0759 active) | 8,192 | Reject | Accept | Accept |
| v2 (0759 active) | 8,193 | Reject | Reject | Accept |
| v2 (0759 active) | 12,288 | Reject | Reject | Accept |
| v2 (0759 active) | 12,289 | Reject | Reject | Reject |
| Legacy and v0, each | 1,232 | Accept | Accept | Accept |
| Legacy and v0, each | 1,233 | Reject | Reject | Reject |
