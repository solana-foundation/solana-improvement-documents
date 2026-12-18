---
simd: '0558'
title: Leader Info Syscall
authors:
  - cavey
  - frank
category: Standard
type: Core
status: Draft
created: 2026-08-28
feature:
development:
---

## Summary

Create a new syscall that returns the leaders for the current slot.

`fn sol_get_leaders(result: *mut u8, max_len: u64) -> u64`

The syscall writes an array of `LeaderInfo` entries and returns the length of
that array. The array currently always holds exactly one entry, the leader for
the current slot.

## Motivation

Currently it is not possible to identify the leader for a given slot fully
onchain. This information is needed for market makers to update quotes based on
swaps coming in on specific leaders (e.g. a leader is malicious, very remote,
or has historically unreliable scheduling characteristics).

## New Terminology

No new terminology is introduced by this proposal.

## Detailed Design

`result` is a virtual address and `max_len` is the number of `LeaderInfo`
entries the caller has room for at `result`.

Let `leader_count` be the number of leaders for the current slot. It is
currently always 1. Let `write_count = min(max_len, leader_count)`.

On success the syscall writes `write_count` entries of `LeaderInfo`, which is
`64 * write_count` bytes, to `[result, result + 64 * write_count)` and returns
`leader_count`.

Compute units are consumed first. If that exceeds the budget, the virtual
machine aborts and no bytes are written.

Otherwise the syscall aborts the virtual machine, without returning to the
caller and without writing any `LeaderInfo`, when any of the following are
true. The checks run in this order:

1. The program was loaded by a loader that does not enforce aligned accesses.
   The error is `SyscallError::UnalignedPointer`. This is the same guard the
   sysvar getter syscalls use. `LeaderInfo` is a `#[repr(C)]` struct of two
   pubkeys, so its alignment is 1. When the loader does enforce alignment, the
   address is not rejected for being unaligned.

2. `result >= 0x4_0000_0000` (`MM_INPUT_START`, the input region). The error
   is `SyscallError::InvalidPointer`. This syscall rejects an input-region
   destination directly, the same way a sysvar getter does. The check does
   not depend on SIMD-0459 being active. It applies even when `write_count`
   is 0.

3. Any byte in `[result, result + 64 * write_count)` is not writable. That
   includes an unmapped address, a read-only region, and a range that crosses
   a region boundary. If any byte in the range is not writable, the
   syscall fails with `EbpfError::AccessViolation`. When `write_count`
   is 0 the range is empty, no memory is accessed, and this check
   passes for any `result`. There is no separate null check; address
   0 fails here unless `write_count` is 0.

If every check passes, the syscall writes the entries and returns
`leader_count`.

### Returned Result

```rust
#[repr(C)]
pub struct LeaderInfo {
    pub identity: Pubkey,
    pub vote: Pubkey
}
```

The syscall writes an array of `LeaderInfo` to the `result` formal. Entry `i`
occupies `[result + 64 * i, result + 64 * (i + 1))`.

The array holds the leaders for the current slot. It currently holds exactly
one entry. The `identity` and `vote` fields of that entry must be the block
producer's identity pubkey and vote account pubkey for the current slot.

If `max_len` is less than `leader_count`, only the first `max_len` entries are
written. Bytes at and beyond `result + 64 * write_count` are not modified.

### Returned Value

The syscall returns `leader_count` on success, regardless of `max_len`. This
is currently always `1`. A program can compare the returned value against
`max_len` to detect that the array was truncated, and can pass a `max_len` of
0 to query the length without writing anything.

If any validation condition fails, the syscall aborts VM execution without
returning to the calling program.

### Program Access

Programs may access the `LeaderInfo` information via the `sol_get_leaders`
syscall.

No sysvar is introduced.

### CU Cost

The `sol_get_leaders` syscall CU cost is defined as:

$$
  \mathtt{sysvar\\_base\\_cost} +
  \max \left(
    \mathtt{mem\\_op\\_base\\_cost},
    \left\lfloor
      \frac{\mathit{sizeof}(\mathtt{LeaderInfo)} \cdot \mathtt{write\\_count}}
      {\mathtt{cpi\\_bytes\\_per\\_unit}}
    \right\rfloor
  \right)
$$

As of mainnet epoch 1036, with one leader, this is 110 CU, which matches
`sol_get_sysvar`:

$$
  100 +
  \max \left(
    \left\lfloor \frac{64 \cdot 1}{250} \right\rfloor,
    10
  \right)
= 110
$$

### Leader & Vote Pubkeys

For the duration of an epoch, the `identity` and `vote` fields must correspond
to the canonical leader schedule generated for that epoch. This is to address
mid-epoch `UpdateValidatorIdentity` changes and the fact that multiple vote
accounts may correspond to the same identity.

### Array Length

`leader_count` is fixed at 1 by this proposal. Returning a length and taking
`max_len` lets a future proposal return more than one leader for a slot
without introducing another syscall. Any change to `leader_count` or to the
order of the entries requires its own proposal and feature gate. Programs
should not assume the returned value is 1.

## Alternatives Considered

- Add fields to the current `Clock`. This was rejected as many programs assert
  invariants like `clock.data().len() == 40`, so adding fields would break these
  programs.
- Return a fixed-size struct with the current and the next slot's leader. An
  earlier revision of this proposal did this. It was replaced by a
  variable-length array of the current slot's leaders, because a fixed layout
  cannot describe a slot that has more than one leader and would need a new
  syscall if that ever changes. A program that needs the upcoming leader
  cannot get it from this syscall.
- A full `LeaderSchedule` sysvar containing the entire schedule for the current
  epoch. This was rejected to avoid variable-length sysvars and because the
  account would be well over 200,000 bytes. Additionally, getting the current
  slot from `Clock` and indexing by window offset makes the current-leader
  lookup cost `O(500)` CU instead of `O(110)` CU here.

## Impact

Programs such as market makers may now use this syscall to better update quotes
based on specific and undesirable leader characteristics. This will further
improve the robustness of Solana's market-making environment.

Programs will need to be recompiled and redeployed to adopt this feature.

Similar to the `Clock`, programs relying on this syscall may exhibit different
behavior if simulated and executed at different slots.

## Security Considerations

None

## Backwards Compatibility

Programs accessing this syscall could not be used on Solana versions which do
not implement it. Existing programs that do not use this syscall are not
impacted. Therefore, a feature gate should be used to enable this feature when
the majority of the cluster is using the required version.
