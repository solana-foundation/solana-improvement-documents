---
simd: '0741'
title: Remove Transaction V0
authors:
  - Hanako Mumei (Anza)
category: Standard
type: Core
status: Review
created: 2026-11-29
feature: (fill in with feature key and github tracking issues once accepted)
---

## Summary

This proposal removes Transaction V0, introduced to provide Address Lookup
Tables (ALTs).

## Motivation

Solana transactions were historically limited to 1232 bytes, to fit within a
single UDP datagram with a 1280-byte MTU. This meant a transaction could
reference and use at most 34 account addresses, and in practice fewer when
accounting for nontrivial instruction data.

Transaction V0 was introduced to work around this. A V0 transaction may use up
to 64 accounts by including one or more ALT accounts and referencing the
addresses its onchain account holds by `u8` index.

This indirection makes ALTs troublesome. V0 transactions must load the ALT
accounts from on-disk storage simply to sanitize incoming transactions, before
it can be determined whether the transaction is valid and fee-paying.

ALTs have historically had, and continue to have, undesired interactions with
nonce validity as well as write-lock demotion which further makes it impractical
to defer ALT resolution to later in the transaction processing pipeline.

This deferment however is a hard requirement to implement Bankless Leaders,
because whether an ALT-bearing V0 transaction is valid or invalid in block N
depends on the final result of block N-1.

Moreover, ALTs and thus Transaction V0 itself are no longer necessary. The
introduction of
[Transaction V1](https://github.com/solana-foundation/solana-improvement-documents/pull/385)
increases the size of a transaction to 4096 bytes, allowing up to 96 accounts to
be included. The upcoming
[account lock limit relaxation](https://github.com/solana-foundation/solana-improvement-documents/pull/596)
will enable this space to be utilized, and discussions are underway with regards
to an even larger Transaction V1 and a 128 account limit.

Given that...

* Transaction V0's ALT resolution causes architectural problems that are
difficult to work around.
* ALT resolution presently blocks Bankless Leaders and thus Constellation.
* Transaction V1 offers a superior solution for dApps requiring highly
accountful transactions.
* Uptake of Transaction V1 has been rapid and healthy even prior to the 96 lock
limit relaxation.

...we propose the removal of Transaction V0.

## New Terminology

None, but for clarity:

Serialized Legacy and V0 Transactions are defined as having:

* A `u8` signature count.
* A series of `[u8; 64]` signatures corresponding to the declared count.
* A `u8` constituting the first byte of the message.

For Legacy Transactions, the first message byte is `num_required_signatures`,
and the top bit is always 0 because no more than 12 signature-address pairs can
fit in a 1232-byte transaction.

For V0 Transactions, the first message byte is `0x80`.

For V1 Transactions, the first byte of the serialized transaction is `0x81`.

Therefore a V0 Transaction may be identified by observing the first bit is 0,
interpreting the first byte as a signature count, and finding that the next byte
after all declared signatures is `0x80`.

## Detailed Design

Once the feature is active for the block being produced/replayed, any V0
Transaction as defined above MUST be rejected. Leaders MUST NOT commit such a
transaction to chain. Replayers MUST reject any block that contains such a
transaction. Leaders SHOULD filter such transactions out immediately at ingress
to avoid any unnecessary work. RPC nodes SHOULD reject V0 transactions for calls
such as `getFeeForMessage`.

The simplest implementation is to invert the Transaction V1 activation: filter
out V0 transactions on ingress before SigVerify, and return an error for V0
transactions before the consensus-relevant runtime transaction checks. Except we
do this when the gate is on, whereas V1 did it when its gate was off.

After activation, code for handling V0 transactions in block production and
replay for live validators becomes dead and can be removed without impact on
consensus.

### Edge Cases

Implementation is trivial, though care must be taken in the post-activation
cleanup as 99% of the churn will be there.

We should retain the V0 Transaction types in the SDK for consumers of historical
block data.

In a separate proposal we could disable most instructions in the Core BPF
Address Lookup Table Program. We do have to retain the program to allow people
to close ALTs and recover lamports. In any event, modifying the program is out
of scope.

### Validator Components Affected

Which validator components are affected by this change?

| Validator Component             | Impact                              |
|---------------------------------|-------------------------------------|
| Transaction Execution (Runtime) | Blocks with V0 transactions are rejected |
| Virtual Machine                 | None                                |
| Block Packing                   | Leader should reject V0 transactions |
| Consensus                       | None                                |
| Gossip                          | None                                |
| Turbine                         | None                                |
| Snapshots                       | None                                |
| On-Chain Core BPF Programs      | None                                |
| Other (please describe)         | RPC should reject V0 transactions |

## Alternatives Considered

As always, we could do nothing. This is undesirable because ALT resolution is
the last major obstacle after
[fee-payer](https://github.com/solana-foundation/solana-improvement-documents/pull/290)
[relaxation](https://github.com/solana-foundation/solana-improvement-documents/pull/574)
and
[durable nonce removal](https://github.com/solana-foundation/solana-improvement-documents/pull/723)
to allowing a leader to safely make blocks without simultaneously executing all
transactions they include.

We could move forward with a new version of
[address lookup table relaxation](https://github.com/solana-foundation/solana-improvement-documents/pull/192),
a proposal to move ALT resolution into SVM and charge transactions with invalid
ALTs as fee-only. Work on this has been ongoing, but the presumption that we
have a resolved and sanitized transaction from ingest through the entire
pipeline is deeply embedded. As of this writing, we have landed in Agave almost
a dozen PRs that refactor various things to open a path to _start_ an attempt on
the ALT relaxation proposal.

Ultimately the greatest obstacle is that we must have a full list of accounts to
be able to take account locks, so any final "relaxation" would still have to
resolve ALTs until leaders actually _became_ bankless.

In the end, removing V0 is a huge unlock over the arduous work to support a
transaction format the network no longer requires.

## Impact

Any dApp that uses V0 transactions to reference more accounts than a Legacy
transaction must migrate to V1. It is unlikely there are significant non-dApp
users of V0 transactions, since routine operations never required so many
addresses. Our own CLI tools always produced only Legacy transactions until they
started moving to V1.

V0 Transactions using ALTs which migrate to V1 will require more shreds due to
more addresses being present on the transaction. This is an acceptable tradeoff,
and only indirectly a consequence of this proposal: dApps are free to (and
incentivized to, after the lock limit increases) migrate to V1 regardless of V0
removal.

## Security Considerations

None, but as noted above care must be taken with post-activation code removal as
it is quite extensive.

## Backwards Compatibility

V0 transactions will no longer be valid. This includes pre-signed V0 nonce
transactions.

## Conformance

Validator clients should confirm they reject V0 transactions that would have
otherwise been valid prior to this SIMD.
