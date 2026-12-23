---
simd: '0791'
title: Increase TxV1 and TxV2 Size Limit to 12 KiB
authors:
  - Andrew Fitzgerald (Anza)
category: Standard
type: Core
status: Draft
created: 2026-12-23
feature: (fill in with feature key and github tracking issues once accepted)
extends: SIMD-0742, SIMD-0759
---

## Summary

Increase the maximum serialized size of v1 and v2 transactions from 8192 to
12288 bytes (12 KiB) behind a single new feature gate.

## Motivation

A 12 KiB limit leaves roughly 8 KiB for the message in a v2 transaction
with a single ML-DSA-44 typed signature. The signature takes 3734 bytes,
leaving 8554 bytes for the message, up from 4458 bytes under the 8 KiB
limit proposed by [SIMD-0742](0742-increase-txv1-size-limit.md).

Validator clients are expected to support a 12 KiB limit sooner than
larger limits.

Raising the limit for both formats preserves the shared size limit defined
by [SIMD-0759](0759-typed-transaction-signers.md#transaction-size).

## New Terminology

None.

## Detailed Design

The limit applies to the complete serialized transaction after decoding any
transport or RPC encoding. Count every byte from the version byte through
the end of the `Signatures` field in
[v1](0385-transaction-v1.md#transaction-v1-specification) or the
`TypedSignatures` field in
[v2](0759-typed-transaction-signers.md#transaction-format).

The table assumes SIMD-0742 is active. This feature does not enable any
transaction format. If v2 is enabled later, it inherits the active v1 limit.

| Transaction format | Feature inactive | Feature active |
| --- | ---: | ---: |
| Legacy and v0 | 1232 bytes | 1232 bytes |
| v1 and v2 | 8192 bytes | 12288 bytes |

Validators MUST apply the limit for the transaction format and the feature
state of the bank producing or replaying the block. Exceeding the applicable
limit is a sanitization failure. A leader MUST exclude oversized transactions
from its block. A validator MUST reject a block containing an oversized
transaction during replay.

Validators MUST continue to enforce the existing account-lock, signature
count, and instruction count limits independently of transaction size.

The same size limit applies to transaction submission, simulation, block
production, and replay. Existing block limits remain unchanged.

## Alternatives Considered

None.

## Impact

Wallets, SDKs, and transaction relays can support larger v1 and v2
transactions by updating their size checks and buffers. Applications can
send transactions above 8192 bytes once the feature and the transaction
format are active on the target cluster.

RPC providers must accept larger transactions in `sendTransaction` and
`simulateTransaction` requests and serve them in read responses such as
`getTransaction` and `getBlock`.

## Security Considerations

The maximum serialized size of a v1 or v2 transaction increases by 50%.
Larger transactions can consume more block space and require more bandwidth
to propagate.

## Conformance

Use otherwise valid signed transactions of each enabled format at the exact
serialized sizes below. Verify the expected result through submission, block
production, and replay. For rejected cases, include a block containing the
oversized transaction to verify that replay rejects the block.

| Format | Bytes | Feature inactive | Feature active |
| --- | ---: | --- | --- |
| v1 and v2, each | 8192 | Accept | Accept |
| v1 and v2, each | 8193 | Reject | Accept |
| v1 and v2, each | 12288 | Reject | Accept |
| v1 and v2, each | 12289 | Reject | Reject |
| Legacy and v0, each | 1232 | Accept | Accept |
| Legacy and v0, each | 1233 | Reject | Reject |

For v2, test a single ML-DSA-44 signer with messages of 8554 and 8555 bytes
to verify that the entire typed signature counts toward the 12288-byte limit.
