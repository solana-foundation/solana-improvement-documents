---
simd: '0742'
title: Increase TxV1 Size Limit to 8192 Bytes
authors:
  - Andrew Fitzgerald (Anza)
category: Standard
type: Core
status: Draft
created: 2026-11-30
feature: (fill in with feature key and github tracking issues once accepted)
extends: SIMD-0385
---

## Summary

Increase the maximum serialized size of a v1 transaction from 4096 to 8192
bytes behind a new feature gate.

## Motivation

The primary motivation is to make room for up to 128 accounts in a v1
transaction. V1 encodes each account address inline as 32 bytes, so 128
addresses alone consume the entire 4096-byte limit.
The increase to the account-lock limit is proposed in a separate SIMD.

A 6 KiB limit would likely suffice for the 128-account use case. Contributors
agreed on 8192 bytes for the next increase to keep the limit a power of two.

## New Terminology

None.

## Detailed Design

The size check applies to the complete serialized transaction defined by
[SIMD-0385](0385-transaction-v1.md#transaction-v1-specification), from the
version byte through the final signature. The limit is measured in raw bytes
after decoding any transport or RPC encoding.

| Transaction format | Feature inactive | Feature active |
| --- | ---: | ---: |
| Legacy and v0 | 1232 bytes | 1232 bytes |
| v1 | 4096 bytes | 8192 bytes |

Validators MUST apply the limit for the transaction format and the feature
state of the bank producing or replaying the block. Exceeding the applicable
limit is a sanitization failure. A leader MUST exclude oversized transactions
from its block. A validator MUST reject a block containing an oversized
transaction during replay.

The v1 wire format can represent the larger payload with its existing `u16`
instruction data lengths. Validators MUST continue to enforce the account-lock
limit applicable to the bank independently of the serialized size limit.

### Validator Components Affected

TPU QUIC receive buffers and stream limits must accommodate 8192-byte
transactions. RPC submission and simulation must accommodate the corresponding
encoded payloads and check the decoded transaction against the applicable
limit. Block production and replay must carry these transactions through
serialization and deserialization while enforcing the existing block limits.

## Alternatives Considered

Raising the account-lock limit while keeping the 4096-byte size limit would
preserve the current per-transaction byte budget. The inline address list
would still prevent a v1 transaction from using all 128 accounts.

## Impact

Wallets, SDKs, and transaction relays can support larger v1 transactions by
updating their size checks and buffers. Applications can send transactions
above 4096 bytes once the feature is active on the target cluster.

RPC providers must accept larger v1 transactions in `sendTransaction` and
`simulateTransaction` requests and serve them in read responses such as
`getTransaction` and `getBlock`.

## Security Considerations

A fully buffered v1 transaction can consume twice as many payload bytes at
ingress. Validators should bound buffered bytes across in-flight streams,
reject streams that exceed the maximum supported transaction size, and apply
the format-specific size check before signature verification. Larger
transactions can also use more of the available block space and require more
bandwidth to propagate.

## Conformance

Use otherwise valid signed transactions with the exact serialized sizes below.
Verify the expected result through transaction submission, block production,
and replay. For rejected cases, include a block containing the oversized
transaction to verify that replay rejects the block.

| Format | Bytes | Feature inactive | Feature active |
| --- | ---: | --- | --- |
| v1 | 4096 | Accept | Accept |
| v1 | 4097 | Reject | Accept |
| v1 | 8192 | Reject | Accept |
| v1 | 8193 | Reject | Reject |
| Legacy and v0, each | 1232 | Accept | Accept |
| Legacy and v0, each | 1233 | Reject | Reject |
