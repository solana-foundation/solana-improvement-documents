---
simd: '0701'
title: Vote Account v5
authors:
  - Tom Pointon (Firedancer)
  - Umar Bhatty
category: Standard
type: Core
status: Idea
created: 2026-10-20
feature: (does not have its own feature gate)
supersedes: SIMD-0677
extends: SIMD-0185
---

## Summary

Introduces Vote Account v5, the successor to Vote Account v4. This is a new
vote account layout designed to facilitate zero-copy access and support
the geo-aware leader schedule. We take the opportunity to clean up some
tech debt from Vote Account v4.

Differences from Vote Account v4:

1. New `location` field described in more detail in [SIMD-0674].
2. `bls_pubkey_compressed` is now mandatory.
3. Replaces the `votes` array with a single optional `latest_vote`.
4. Replaces `authorized_voters` with a single `authorized_voter`.
5. Renames `epoch_credits` to `accumulated_lamports` and keeps only the
   last 5 entries.
6. Dynamically-sized fields are now statically-sized for zero-copy access
7. Reduces the account size from 3762 bytes to 951 bytes.

## Motivation

There are several reasons to make these changes.

- [SIMD-0674] needs a place to store each validator's location on-chain.
- Validators already save the state of each vote account at every epoch
  boundary, and [SIMD-0676] puts this on-chain. So the vote account only
  needs to hold its current values.
- Under Alpenglow, historical `votes` are not used, `epoch_credits`
  have a different meaning and a `bls_pubkey_compressed` is needed for
  all vote accounts. The authorized voter no longer signs votes, so
  it is not needed as a signer.

## Dependencies

- [SIMD-0185] Vote Account v4 is the starting point for Vote Account v5.
- [SIMD-0249] Delay Commission Updates and [SIMD-0123] Block Revenue
  Distribution define when a commission change takes effect.
- [SIMD-0232] Custom Commission Collector defines the vote account
  state that the inflation rewards are calculated from.
- [SIMD-0384] Alpenglow changes the meaning of `votes` and
  `epoch_credits` and requires `bls_pubkey_compressed` to be set.
- [SIMD-0676] On-Chain Epoch Stakes stores the per-epoch vote account
  state that is not stored in Vote Account v5.

[SIMD-0123]: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0123-block-revenue-distribution.md
[SIMD-0185]: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0185-vote-account-v4.md
[SIMD-0232]: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0232-custom-commission-collector.md
[SIMD-0249]: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0249-delay-commission-updates.md
[SIMD-0384]: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0384-alpenglow-migration.md
[SIMD-0674]: https://github.com/solana-foundation/solana-improvement-documents/pull/674
[SIMD-0676]: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0676-on-chain-epoch-stakes.md

## New Terminology

None.

## Detailed Design

### Layout

The new Vote Account v5 state layout:

| Offset | Size | Field | Type |
|-------:|-----:|-------|------|
| 0 | 4 | discriminant | `u32` = `4` |
| 4 | 32 | node_pubkey | `Pubkey` |
| 36 | 32 | authorized_withdrawer | `Pubkey` |
| 68 | 32 | inflation_rewards_collector | `Pubkey` |
| 100 | 32 | block_revenue_collector | `Pubkey` |
| 132 | 12 | location | `[u8; 12]`, all zero |
| 144 | 8 | pending_delegator_rewards | `u64` |
| 152 | 2 | inflation_rewards_commission_bps | `u16` |
| 154 | 2 | block_revenue_commission_bps | `u16` |
| 156 | 4 | accumulated_lamports_len | `u32`, at most 5 |
| 160 | 48 | bls_pubkey_compressed | `[u8; 48]` |
| 208 | 8 | latest_vote | `u64`, `u64::MAX` = none |
| 216 | 8 | root_slot | `u64`, `u64::MAX` = none |
| 224 | 32 | authorized_voter | `Pubkey` |
| 256 | 120 | accumulated_lamports | `[(epoch, lamports, prev_lamports); 5]` |
| 376 | 16 | last_timestamp | `(slot: u64, timestamp: i64)` |
| 392 | 559 | zeroed | `[u8; 559]`, all zero |

All integers are little-endian. Note that the account size is 951
bytes, which is smaller than the 3762 bytes of Vote Account v4. There
is no padding. Each field starts at a multiple of its own size:
all `u64` and `i64`'s at a multiple of 8 bytes, all `u32`'s at a
multiple of 4 bytes and all `u16`'s at a multiple of 2 bytes.

### New Fields

- `location` - the validator's location. This field is not set in this SIMD,
   but will be updated in [SIMD-0674].
- `latest_vote` replaces `votes`. It contains the slot number of the
  vote account's latest vote, or `u64::MAX` if the vote account hasn't
  voted.
- `authorized_voter` replaces `authorized_voters`. It contains the
  vote account's current authorized voter. It is no longer a signer for
  any Vote program instruction, and will be removed in a future version.
- `zeroed` isn't technically a field, but zeroed padding at the end of
  the vote state.

### Changed Fields

The other fields have the same semantics and meaning as in Vote Account
v4. There are some encoding changes to support zero-copy access:

- `bls_pubkey_compressed` is now mandatory.
- `root_slot` is now `u64::MAX` when there is no root, instead of
  being serialized as a bincode `Option`.
- `epoch_credits` is renamed to `accumulated_lamports` to reflect the
  changed semantics post-Alpenglow: this array now holds lamports
  instead of credits. It is now a fixed-size array of up to 5 entries,
  oldest first. `accumulated_lamports_len` holds the number of these
  entries. Under Alpenglow every delegation is paid its rewards every
  epoch, so rewards only need the last 2 entries. However, the Stake
  program's DeactivateDelinquent instruction uses 5 entries to determine
  if the vote account has voted recently. We will reduce the length of
  this field to 2 in a future SIMD.

All other fields are unchanged.

### Validation

A Vote Account v5 MUST fail to deserialize unless all of following are
true:

- The account data length is exactly 951 bytes.
- The dicriminant is 4.

Further, for a state to be valid, the following MUST hold true:

- `location` is all zero.  Note that this will be relaxed in [SIMD-0674].
- `accumulated_lamports` has at most 5 entries.
- Each `accumulated_lamports` entry at or after its length is zero.
- `zeroed` is all zero.

### Conversion from Vote Account v4

Vote Account v4 state can be converted to the new Vote Account v5 state using
the conversion function below for each field:

| Field | Value |
|-------|-------|
| node_pubkey … block_revenue_collector | copied |
| pending_delegator_rewards | copied |
| location | all zero |
| inflation_rewards_commission_bps | copied |
| block_revenue_commission_bps | copied |
| bls_pubkey_compressed | copied |
| latest_vote | slot of the last `votes` entry, or `u64::MAX` if none |
| root_slot | copied, or `u64::MAX` if `None` |
| authorized_voter | pubkey of the last `authorized_voters` entry |
| accumulated_lamports | the last 5 `epoch_credits` entries, in order |
| last_timestamp | copied |
| zeroed | all zero |

The last `authorized_voters` entry is the one with the highest epoch.

Conversion MUST only convert a 3762-byte Vote Account v4, and MUST then
shrink it to 951 bytes. The account keeps its lamports.

Conversion MUST fail with `InvalidAccountData` if the Vote Account v4 has
no BLS key. Note that this means that conversion from vote account versions
older than v4 will fail, because they do not have a BLS key set. So older
vote accounts must first be converted to Vote Account v4, and set a valid
BLS key, before they can be converted to Vote Account v5.

Conversion MUST also fail with `InvalidAccountData` if the Vote Account
v4 has no `authorized_voters` entries.

An account can be converted before it has voted in Alpenglow. Its
`latest_vote`, `root_slot` and `last_timestamp` then still hold its old
Tower values, which are replaced once it starts voting in Alpenglow. New
lamports are added on top of its last Tower entry in
`accumulated_lamports`. See [Runtime Changes](#runtime-changes) and
[Accumulated Lamports](#accumulated-lamports) for details.

### Vote Program Changes

All Vote program instructions MUST support Vote Account v5. For a Vote
Account v5, the authorized voter is no longer accepted as a signer. The
following instructions change:

- `Authorize`, `AuthorizeChecked`, `AuthorizeWithSeed` and
  `AuthorizeCheckedWithSeed`, when authorizing a new voter, MUST be
  signed by the authorized withdrawer. They MUST replace
  `authorized_voter`. The change takes effect immediately, and these
  instructions no longer fail with `TooSoonToReauthorize`.
- `UpdateLocation` from [SIMD-0674] MUST be signed by the authorized
  withdrawer.

All other instructions are unchanged. The behaviour for a Vote Account
v4 is unchanged.

### Runtime Changes

  Whenever the runtime updates a vote account's state, it MUST keep the
  account a Vote Account v5 and update its fields. This happens in the
  following places:

  - Vote Rewards: when processing an Alpenglow reward certificate, for
    each validator in the certificate the runtime updates `latest_vote`
    and `last_timestamp` for the reward slot. For a Vote Account v4,
    this replaces the `votes` field with a single vote for the reward
    slot. A Vote Account v5 has no `votes` field, so the runtime sets
    `latest_vote` instead, to the highest of its current value, the
    reward slot and `root_slot`. `last_timestamp` is only changed if the
    reward slot's timestamp is later than the one stored, and its slot
    and timestamp are changed together. The runtime also adds the
    validator's share of the reward to `accumulated_lamports` as
    described in [Accumulated Lamports](#accumulated-lamports). The
    leader's share is added to the leader's `accumulated_lamports`.
  - Finalization: when processing an Alpenglow finalization certificate,
    for each validator in the certificate the runtime first sets
    `root_slot` to the highest of its current value and the finalized
    slot. It then updates `latest_vote` and `last_timestamp` for the
    finalized slot, in the same way as for Vote Rewards.
  - Block Revenue and Delegator Rewards: at the end of each block, the
    delegators' share of the fees is added to the leader's
    `pending_delegator_rewards`. At the start of each epoch,
    `pending_delegator_rewards` is paid out to stake accounts and reset
    to 0.

  In these updates, a `latest_vote` or `root_slot` of `u64::MAX` (none)
  counts as 0. Therefore, `latest_vote`, `root_slot` and `last_timestamp`
  monotonically increase.

  If a validator is in both the reward certificate and the finalization
  certificate of a block, the reward certificate is processed first.

  Commission rate selection is unchanged: the rate is still read from the
  vote account state in the validators internal cache, as in [SIMD-0249] and [SIMD-0123].
  For a Vote Account v5, the rate is `inflation_rewards_commission_bps`
  or `block_revenue_commission_bps` of the cached vote account, as for a
  Vote Account v4.

### Accumulated Lamports

`accumulated_lamports` is updated the same way as `epoch_credits` in
Vote Account v4. Each entry is `(epoch, lamports, prev_lamports)`, where
`lamports` is a running total and `prev_lamports` is the total before
this entry.

To add `n` lamports in epoch `E`, where `total` is the total of the
last entry (0 if there are none), the runtime:

- adds `n` to the last entry, if it is for epoch `E`.
- otherwise, if the last entry earned nothing, changes its epoch to `E`
  and adds `n` to it.
- otherwise, adds a new entry `(E, total + n, total)`, dropping the
  oldest entry if there are already 5.

In the Alpenglow migration epoch, the first time lamports are added, a
marker entry `(u64::MAX, u64::MAX, u64::MAX)` is added first, unless
there is one already. It counts towards the 5 entries. Entries before
the marker are Tower credits and entries after it are Alpenglow
lamports. When the last entry is the marker, a new entry is always
added, and `total` is the total of the entry before the marker.

The conversion copies the last 5 `epoch_credits` entries as they are,
including the marker if there is one. If the account has not earned any
Alpenglow lamports yet, it has no marker, and the rules above simply
carry on from its last Tower entry.

### Stake Program Changes

The on-chain core BPF stake program needs to be updated to read
Vote Account v5 accounts. Specifically:

- `DelegateStake` reads the credits of the latest `epoch_credits` entry
  to set the stake's `credits_observed`.
- `DeactivateDelinquent` reads the recent `epoch_credits` entries of the
  delinquent and reference vote accounts.

Both instructions MUST accept a Vote Account v5 and read
`accumulated_lamports` instead of `epoch_credits`.

When [SIMD-0674] is activated, the runtime MUST upgrade the Stake
program to a version that does this.

### Vote Account Size Checks

Several places in the runtime check for a 3762 byte account size to
determine if an account is a valid Vote Account v4. These call sites
MUST be updated to also support Vote Account v5's new smaller size.
In particular:

- Validators keep a list of vote accounts, used for epoch stakes, the
  leader schedule, the VAT and rewards. An account only goes on this list
  if its size and discriminant match a known vote account version.
- Crediting and paying out `pending_delegator_rewards` MUST accept a
  951-byte Vote Account v5.
- The VAT minimum balance MUST be the rent-exempt minimum for the vote
  account's actual size, plus one epoch of VAT burn. For a Vote Account
  v4 this is the same as today.

### Validator Components Affected

Every component that reads or writes vote accounts MUST support Vote
Account v5:

| Validator Component             | Impact                                  |
|---------------------------------|-----------------------------------------|
| Transaction Execution (Runtime) | Vote program; vote account reads/writes |
| Virtual Machine                 | None                                    |
| Block Packing                   | None                                    |
| Consensus                       | Alpenglow vote account updates          |
| Gossip                          | None                                    |
| Turbine                         | None                                    |
| Snapshots                       | Manifest stakes and epoch stakes        |
| On-Chain Core BPF Programs      | Stake program reads                     |
| Other (RPC)                     | `getVoteAccounts`, parsed vote accounts |

## Alternatives Considered

- Keep the 3762-byte size of Vote Account v4. However, this is
  unnecessary and there are performance benefits to hashing smaller
  accounts. 951 bytes leaves room for extra fields in the future
  without having to worry about changing the rent-exempt value for vote
  accounts.
- Store per-epoch state in the vote account, so that validators don't
  need to save it at each epoch boundary. This would mean that vote
  accounts could no longer be closed, because a validator joining the
  network needs the state of every vote account for the current epoch.
  [SIMD-0676] solves this without disabling closure.
- Store the commission rate changes and the epoch in which each takes
  effect. [SIMD-0676] already has the commission rates for each epoch.
- Add a `rank` field for the validator's Alpenglow rank. [SIMD-0676]
  already has this as `bls_signer_index`.
- Remove the `authorized_voter` field in this SIMD. It is only removed
  as a signer here, and the field will be removed in a future version.

## Impact

- All third-party programs and tools that parse vote accounts MUST
  support Vote Account v5.
- Validators can keep their authorized voter keypair, as it maps 1:1
  to their BLS key. It can no longer sign Vote program instructions.

## Security Considerations

- Commission rate selection is unchanged, so this SIMD does not change
  the commission any validator is paid.
- Every Vote Account v5 field is checked on deserialization, so a
  malformed account cannot be read in place by mistake.

## Backwards Compatibility

- Vote Account v4 accounts remain valid, this SIMD does not force
  anyone to upgrade. Upgrading is optional until [SIMD-0674]'s
  `enforce_validator_location_registration` feature gate is activated,
  which excludes vote accounts without a location set - and therefore
  have a vote account version older than v5 - from the VAT.

## Conformance

A series of test fixtures MUST be provided, using the
[conformance tooling](https://github.com/anza-xyz/agave/wiki/Conformance-Tools).
These MUST include the following scenarios at a minimum: conversion from
Vote Account v4 (including no BLS key and the resize to 951 bytes),
authorizing a new voter, commission updates and all Vote Account v5
states that fail validation.
