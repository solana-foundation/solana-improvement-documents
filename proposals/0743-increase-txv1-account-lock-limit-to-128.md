---
simd: '0743'
title: Increase TxV1 Account Lock Limit to 128
authors:
  - Andrew Fitzgerald (Anza)
category: Standard
type: Core
status: Draft
created: 2026-11-30
feature: (fill in with feature key and github tracking issues once accepted)
extends: SIMD-0596
---

## Summary

Increase the maximum number of account addresses in a v1 transaction from 96
to 128 after [SIMD-0596] activates. The limit includes signers, program IDs,
and both writable and read-only accounts.

## Motivation

Transactions that compose several programs can exhaust the 96-account limit.
For example, an onchain swap router needs accounts for each liquidity pool
and the programs it invokes. Raising the limit lets a single atomic
transaction access more pools, giving the router more routes to consider.

V1 encodes its account addresses inline. A compact transaction with 100
accounts can fit under the current size limit. Using all 128 accounts
requires a larger size limit to fit the addresses alongside the rest of
the transaction. A separate SIMD proposes raising the transaction size limit.

## New Terminology

None.

## Detailed Design

This proposal's feature gate MUST activate after the feature gate for
[SIMD-0596]. Once this proposal's gate is active for a bank, the maximum
number of account addresses in a v1 transaction is 128. A v1 transaction with
more than 128 accounts MUST fail sanitization. During block production, the
leader MUST discard such a transaction. During replay, a validator MUST
reject a block that contains such a transaction. After SIMD-0596 activates
and before this proposal's gate activates, the maximum is 96.

Legacy and v0 transactions MUST remain limited to 64 account locks.
This proposal can activate before or after an increase to the serialized
size limit. Validators MUST enforce the serialized size limit applicable
to the bank independently of the account-lock limit.

## Alternatives Considered

Keeping the 96-account limit would continue to exclude routes that need
more than 96 accounts even when the transaction has room for their addresses.

## Impact

Applications can compose transactions that access up to 128 accounts,
subject to the applicable serialized size limit. SDKs and transaction
builders that enforce the 96-account limit locally can update their v1
validation for the new limit.

## Security Considerations

The maximum number of account locks per v1 transaction increases by one third.
Transactions that use the extra accounts can increase scheduling contention
and account-loading work. Existing compute, loaded account data, and block
resource limits continue to apply.

## Backwards Compatibility

The feature gate applies the higher limit to v1 transactions in banks where
the feature is active. Earlier blocks are replayed using the account-lock
limit in effect at the time.

## Conformance

Run these cases with [SIMD-0596] active. The last two columns show the expected
result before and after this proposal's feature gate activates. Use otherwise
valid transactions.

| Format | Accounts | Fits size limit | Before activation | After activation |
| --- | ---: | --- | --- | --- |
| v1 | 96 | Yes | Accept | Accept |
| v1 | 97 | Yes | Reject (account locks) | Accept |
| v1 | 100 | Yes | Reject (account locks) | Accept |
| v1 | 128 | Yes | Reject (account locks) | Accept |
| v1 | 129 | Yes | Reject (account locks) | Reject (account locks) |
| v1 | 128 | No | Reject | Reject (size) |
| Legacy and v0 | 65 | Either | Reject | Reject |

Verify that validators reject any block containing a transaction that exceeds
either applicable limit during replay.

[SIMD-0596]: 0596-increase-txv1-account-lock-limit-to-96.md
