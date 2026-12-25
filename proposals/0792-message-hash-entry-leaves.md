---
simd: '0792'
title: Message Hash Entry Leaves
authors:
  - Dean Little (Blueshift)
  - Andrew Fitzgerald (Anza)
category: Standard
type: Core
status: Idea
created: 2026-12-24
feature: (fill in with feature key and github tracking issues once accepted)
---

## Summary

Entries commit to their transactions with one Merkle leaf per transaction,
derived from its existing message hash, instead of one leaf per signature.

## Motivation

Today each entry hashes every signature of every transaction into its Merkle
tree. Because blockhashes and bank hashes depend on entry hashes, archives
must keep every signature to recompute them or to prove a transaction's
inclusion, even though signature integrity is already covered by Alpenglow's
block ID.

Under [SIMD-0759][SIMD-0759], this becomes the dominant cost of archiving the
chain. At today's ~2,200 non-vote TPS (~74.7B signatures per year), with
2,420-byte ML-DSA-44 signatures:

| Data | Size per year |
|---|---|
| Compressed transaction messages | ~6.45 TiB |
| ML-DSA-44 signature leaves (incompressible) | ~164 TiB |

That is roughly 25 times the replay payload, and more than the entire
compressed Solana archive from genesis to today, every year, before any growth
in throughput.

Validators already compute a 32-byte message hash for every transaction, for
deduplication. Committing to it instead gives every transaction one
fixed-size leaf, whatever its signers. Archives can then prune signatures from
finalized blocks, SegWit-style, and still recompute blockhashes, bank hashes
and inclusion proofs from messages alone. It also makes supporting future
signature schemes a no-op for entry hashing, since no scheme ever needs its
own leaf encoding.

## Dependencies

This proposal has no dependencies. It can activate before or after SIMD-0759,
but ideally activates first, so that typed signatures never become entry
leaves.

[SIMD-0759]: https://github.com/solana-foundation/solana-improvement-documents/pull/759

## New Terminology

- **Message hash**: `blake3("solana-tx-message-v1" || message)`, where
  `message` is the serialized message the transaction's signers sign. This is
  the hash validators already use to deduplicate transactions.

## Detailed Design

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in [RFC
2119](https://www.ietf.org/rfc/rfc2119.txt) and [RFC
8174](https://www.ietf.org/rfc/rfc8174.txt).

After the feature activates, the Merkle tree of an entry's transactions MUST
have exactly one leaf per transaction, in entry order. Each leaf is
`sha256(0x00 || message_hash)`, in place of `sha256(0x00 || signature)` for
each signature today.

Everything else is unchanged: the Merkle tree construction, inner nodes
`sha256(0x01 || left || right)`, and how the root is mixed into the entry
hash. Entries without transactions are unaffected.

Once the feature is active, validators MUST build entries with the new leaves
when producing blocks, and MUST verify entries with them during replay.

### Validator Components Affected

| Validator Component | Impact |
|---|---|
| Block Packing | Entries are built with message hash leaves |
| Consensus | Replay verifies entries with message hash leaves |

## Alternatives Considered

- **Keep signature leaves.** Each SIMD-0759 scheme would contribute its
  variable-length signature as a leaf. Clients must change entry hashing for
  this anyway, and it keeps the costs above.
- **A new hash, such as `sha256(message)`.** Discussed in
  [#763](https://github.com/solana-foundation/solana-improvement-documents/discussions/763),
  and rejected: the existing message hash is already computed and implemented
  by every client, and changing it would also change deduplication and
  snapshots.

## Impact

Validators hash one 32-byte value per transaction instead of every signature.
Dapp developers are unaffected.

## Security Considerations

Signatures no longer contribute to entry hashes. They don't affect execution,
replay already rejects a block containing an invalid signature, and the
block's shreds still commit to every byte of every transaction. The message
hash commits to everything a transaction executes.

## Backwards Compatibility

This changes entry hashes, so it requires a feature gate. Entries before
activation are verified with signature leaves.
