---
simd: '0772'
title: Post-Quantum Consensus Safety
authors:
  - Charlie Li
  - Ashwin Sekar
category: Standard
type: Core
status: Draft
created: 2026-10-16
feature:
  - Enable ML-DSA-44 key registration and unregistration
    <feature-key>
  - Require a unique ML-DSA-44 public key for VAT eligibility
    <feature-key>
  - Enable post-quantum finalization votes
    <feature-key>
---

## Summary

This proposal adds an opt-in post-quantum finality signal to Alpenglow.
Validators register ML-DSA-44 public keys and broadcast signed finalization
votes after replaying blocks that Alpenglow has directly finalized. The same
signers must represent at least 60% of all admitted stake in both the block's
epoch and the next epoch. If an epoch lacks a direct post-quantum proof,
verifiers stop reporting post-quantum finality for subsequent epochs.

## Dependencies

- **[SIMD-0326] Alpenglow** defines direct finalization and the block ancestry
  used by the additional voting rule.
- **[SIMD-0357] Alpenglow Validator Admission Ticket** defines how the
  participating validator set is selected for each epoch.
- **[SIMD-0759] Typed Transaction Signers** lets the authorized withdrawer
  register or replace the ML-DSA-44 public key using a v2 transaction.
- **[FIPS 204] Module-Lattice-Based Digital Signature Standard** defines
  ML-DSA-44 key generation, signing, and verification.

[SIMD-0326]: ./0326-alpenglow.md
[SIMD-0357]: ./0357-alpenglow_validator_admission_ticket.md
[SIMD-0759]: https://github.com/solana-foundation/solana-improvement-documents/pull/759
[FIPS 204]: https://csrc.nist.gov/pubs/fips/204/final

## Motivation

If an attacker forges an Alpenglow BLS certificate, RPC nodes may report a
block as finalized before validators detect the conflict and halt. To avoid
acting on a forged certificate, exchanges and off-ramps can wait for
post-quantum finality before crediting deposits or releasing funds.

This proposal targets two scenarios in which epoch stake and key records
remain trustworthy despite a break in BLS.

- BLS breaks before Ed25519.
- Stake and vote account authorities have migrated from Ed25519 to a
  stronger signature scheme, but consensus still uses BLS when it breaks.

If Ed25519 breaks while it still authorizes stake changes, verifiers can
no longer rely on the stake weights used to verify a post-quantum proof.

The goal is for at most one block per slot to be post-quantum finalized and
for all post-quantum finalized blocks to lie on one chain. This requires a
bound on Byzantine stake and a safe transition between epoch stake sets.

This proposal addresses finality safety only.
Notably it does not guarantee liveness or that the scheduled leader produced
the block that was post-quantum finalized in each slot.

These properties are left for a future proposal.

## New Terminology

- **Post-quantum finalization vote.** An ML-DSA-44 signature by a validator
  over a commitment to a specific slot and block ID.
- **Direct post-quantum proof.** A set of valid post-quantum finalization votes
  for one slot and block ID that meets both epoch stake thresholds.
- **Directly post-quantum finalized block.** A block with a direct
  post-quantum proof and at least one verified direct post-quantum proof in
  every preceding epoch since voting activation.
- **Post-quantum finalized block.** A directly post-quantum finalized block
  or an ancestor of one.

## Detailed Design

### Registering an ML-DSA-44 public key

The new `VoteInstruction::RegisterMlDsa44Pubkey` instruction lets the
authorized withdrawer register or replace the vote account's ML-DSA-44
public key. The Vote Program verifies a proof of possession of the new
signing key before storing the public key at a program-derived address (PDA).

#### Instruction data

The proposed discriminant is `21u32`, following `UpdateLocation` at index
`20` in [SIMD-0674]. The public key and proof are fixed-size byte arrays
with no length prefixes or padding.

| Offset | Bytes | Field | Encoding |
|---|---|---|---|
| 0 | 4 | `discriminant` | Little-endian `u32`, hex `15 00 00 00` |
| 4 | 1,312 | `public_key` | `[u8; 1312]` as encoded by [FIPS 204] |
| 1,316 | 2,420 | `proof_of_possession` | `[u8; 2420]` ML-DSA-44 signature |

The encoded instruction is 3,736 bytes.
When the registration feature is active, the Vote Program must allow
decoding 3,736 bytes for this variant, exceeding the 1,232-byte limit
described in [SIMD-0648]. Short input or an inactive feature returns
`InvalidInstructionData`. As with other vote instructions, the decoder
ignores trailing bytes.

#### Proof of possession

For both registration and rotation, the holder of the proposed finalization
key signs the following message using pure ML-DSA-44 ([FIPS 204]):

```text
context = "ALPENGLOW_PQ_POP"
message = vote_account_pubkey || ml_dsa_44_pubkey
proof_of_possession = ML-DSA-44.Sign(private_key, message, context)
```

The context is the 16 ASCII bytes shown above. The message is the raw
32-byte address of account 0 followed by the 1,312 bytes of `public_key`
from the instruction, for a total of 1,344 bytes. The proof is required
even when the same ML-DSA-44 key signs the transaction.

#### Instruction accounts

| Index | Access | Account |
|---|---|---|
| 0 | Read-only | Vote account |
| 1 | Writable | ML-DSA-44 registration PDA |
| 2 | Signer | Vote account's authorized withdrawer |
| 3 | Writable, signer | System account funding rent exemption |
| 4 | Read-only | System Program |

The authorized withdrawer may also fund the registration. In that case,
indices 2 and 3 reference the same account.

#### Registration PDA account data

The Vote Program owns the registration PDA. Its data is exactly 1,316 bytes.
The Vote Program does not store the proof in the PDA.
The account discriminant `PQF1` identifies the first post-quantum finalization
key format, which stores an ML-DSA-44 public key.

| Offset | Bytes | Field | Encoding |
|---|---|---|---|
| 0 | 4 | `discriminant` | Little-endian `u32` `0x31465150` (hex `50 51 46 31`) |
| 4 | 1,312 | `public_key` | `[u8; 1312]` as encoded by [FIPS 204] |

The Vote Program supplies the account discriminant when it writes the PDA.
The instruction discriminant `21u32` selects the registration operation.

#### Registration procedure

1. The operator uses client tooling to generate an ML-DSA-44 keypair
   following [FIPS 204] and keeps the signing key on the validator or its
   signer.
2. The client derives the canonical PDA under the Vote Program ID using
   the ordered seeds `[vote_account_address, b"pq_finalization_vote_pubkey"]`.
   The first seed is the vote account's 32-byte address. The second
   identifies the public key used to verify post-quantum finalization votes.
3. The client may use a v1 transaction ([SIMD-0385]), a v2 transaction with
   typed signers ([SIMD-0759]), or any future transaction format that can
   carry the full registration instruction and preserve the required account
   privileges. The client includes the finalization public key and its
   proof of possession in the instruction data. The authorized withdrawer
   and any separate funding account sign the transaction, and the client
   submits it.
4. The Vote Program checks that it owns account 0, decodes the instruction,
   and verifies that the vote account is initialized with `VoteStateV4`
   ([SIMD-0185]) or a compatible later version. It checks that account 2
   matches the stored `authorized_withdrawer` and that indices 2 and 3 have
   signer privileges. Registration leaves the vote account unchanged.
5. The Vote Program reconstructs the proof message from account 0 and
   `public_key`. It must verify `proof_of_possession` under `public_key`
   with the context `ALPENGLOW_PQ_POP`. If verification fails, it returns
   `InvalidArgument` before funding, creating, or modifying the PDA.
6. The Vote Program derives the PDA from account 0 and rejects a mismatch
   at index 1. For a new registration, it accepts an empty, System-owned
   account, including a prefunded PDA. It invokes the System Program to
   transfer any rent shortfall from account 3, allocate 1,316 bytes, and
   assign the PDA to the Vote Program, signing for the PDA with the
   canonical bump. For an existing registration, it checks Vote Program
   ownership, the exact 1,316-byte length, and the `PQF1` discriminant.
   A failed check aborts the update with the existing data intact.
7. The Vote Program writes `PQF1` at offset 0 and the public key at offset 4.
   Repeating the instruction with the same key is idempotent.
8. The value takes effect at the same cadence as existing leader schedule or
   vote account fields. A value set during epoch E is read at the start of epoch
   E + 1 for use in epoch E + 2.

#### Compute units

Following [SIMD-0387], the Vote Program charges 2,100 CU on entry and
charges for proof verification immediately before attempting it, even if
the proof is invalid. For ML-DSA-44, the verification charge is 2,500 CU.
Registration and rotation therefore cost 4,600 CU plus the usual charges
for any System Program invocations.

#### Registration transaction sizes

These estimates assume one registration instruction and include limits
for compute units and loaded account data. The authorized withdrawer or
a separate Ed25519 signer pays both fees and rent. All sizes are in bytes.

| Format | Withdrawer | Signature bytes | Withdrawer pays | Separate payer |
|---|---|---:|---:|---:|
| v1 | Ed25519 | 64 | 4,019 | 4,115 |
| v2 | Ed25519 | 65 | 4,020 | 4,117 |
| v2 | ML-DSA-44 | 3,734 | 7,689 | 7,786 |

Only the single-signer Ed25519 transactions fit within 4,096 bytes. All
six cases fit within the 8,192-byte limit proposed in [SIMD-0742], which
[SIMD-0759] also applies to v2.

When the withdrawer pays, the message occupies 3,955 bytes in both formats.
A separate payer adds a 32-byte address and a 64-byte v1 or 65-byte v2
signature. An optional priority fee adds 8 bytes to any of these totals.

[SIMD-0185]: ./0185-vote-account-v4.md
[SIMD-0385]: ./0385-transaction-v1.md
[SIMD-0387]: ./0387-bls-pubkey-management-in-vote-account.md
[SIMD-0648]: ./0648-loaderv3-unbounded-instruction-data.md
[SIMD-0674]: https://github.com/solana-foundation/solana-improvement-documents/pull/674
[SIMD-0742]: ./0742-increase-txv1-size-limit.md

### Unregistering an ML-DSA-44 public key

The same feature gate enables `VoteInstruction::UnregisterMlDsa44Pubkey`.
The instruction data consists of the proposed discriminant `22u32`
(little-endian, hex `16 00 00 00`).

| Index | Access | Account |
|---|---|---|
| 0 | Read-only | Vote account |
| 1 | Writable | ML-DSA-44 registration PDA |
| 2 | Signer | Vote account's authorized withdrawer |
| 3 | Writable | Recipient of the PDA balance |

The Vote Program checks the initialized vote account and the current
authorized withdrawer's signature as for registration. It validates the
canonical PDA address, owner, length, and `PQF1` discriminant as for rotation.
The recipient may be the withdrawer but must differ from the PDA.

The Vote Program transfers all PDA lamports to the recipient, truncates
the PDA data to zero bytes, and assigns it to the System Program. Removal
takes effect at the next VAT selection. Previously selected epoch keys
and stake weights remain unchanged.

Unregistration costs the Vote Program's base charge of 2,100 CU. The
Vote Program closes the PDA directly, without verifying a proof of
possession or invoking the System Program.

`Withdraw` leaves the PDA untouched. To close both accounts atomically,
clients should place `UnregisterMlDsa44Pubkey` immediately before a full
`Withdraw` in the same transaction.

### Requiring a unique key for VAT eligibility

Once the admission feature flag is active, VAT selection requires a valid
registration with a unique ML-DSA-44 public key.

At the boundary into epoch `E`, when constructing the admitted set for epoch
`E + 1`:

- Validators must exclude a vote account unless its canonical registration
  PDA is owned by the Vote Program, has exactly 1,316 bytes of data, and
  starts with `PQF1`. They read the ML-DSA-44 key at offset 4.
- Validators must apply all existing eligibility filters.
- Before ranking by stake, validators must count how many remaining vote
  accounts register each distinct 1,312-byte ML-DSA-44 public key. If two
  or more accounts share a key, validators must exclude **all** of those
  accounts, regardless of stake.
- Validators then rank the remaining accounts by stake and follow the VAT
  procedure outlined in [SIMD-0357].

### Activation order

Key registration must activate before the ML-DSA-44 requirement for VAT
eligibility. The post-quantum finalization vote feature must activate at
least two epochs after the VAT requirement activates.

If the VAT requirement activates at the start of epoch `E`, voting may
begin no earlier than the start of epoch `E + 2`. This delay ensures that
VAT selection has applied the key requirement to both admitted sets used
to verify a proof in `E + 2`: the set for `E + 2` and the set for `E + 3`.

### Casting a post-quantum finalization vote

Once the vote feature flag is active, an admitted validator must broadcast a
post-quantum finalization vote for a block after all of the following hold.

1. The validator has observed direct Alpenglow finalization for that block.
   This requires a fast-finalization certificate or the combination of
   certificates required for slow finalization under [SIMD-0326].
2. The validator has successfully replayed the block identified by the
   finalized slot and block ID.
3. If the validator has previously cast a post-quantum finalization vote,
   the block is the same as or a descendant of its last such block. The
   validator verifies the parent links by block ID in the parent block marker.

#### Post-quantum finalization vote layout

Post-quantum finalization votes are sent over the existing Alpenglow socket
via QUIC datagrams, in version 2 of the consensus message envelope. Each
vote's 2,420-byte ML-DSA-44 signature is split across three chunks.

Fields are packed with no padding.

| Offset | Size | Field | Type | Description |
|---|---|---|---|---|
| 0 | 1 | `version` | `u8` | MUST equal `2` |
| 1 | 1 | `chunk_index` | `u8` | MUST equal `0`, `1`, or `2` |
| 2 | 2 | `shred_version` | `u16` (le) | Voter's shred version |
| 4 | 8 | `slot` | `u64` (le) | Slot of the block being finalized |
| 12 | 32 | `block_id` | `[u8; 32]` | Double Merkle root of the block |
| 44 | | `signature_chunk` | `[u8]` | Signature bytes for `chunk_index` |

Each `signature_chunk` MUST contain the following byte range of the signature
for its `chunk_index`:

| `chunk_index` | `signature_chunk` |
|---|---|
| 0 | `[0, 1080)` |
| 1 | `[1080, 2160)` |
| 2 | `[2160, 2420)` |

Receivers MUST drop a chunk whose length differs from the 44-byte header
plus the specified signature bytes, or whose `shred_version` differs from
their own.

For each chunk, receivers MUST resolve the QUIC peer's validator identity
to a vote account using the Alpenglow rank map for the epoch of `slot`.
Receivers MUST drop the chunk if the identity is absent from the map.
They reassemble chunks by `slot`, `block_id`, and the
resolved vote account, then verify the signature against that account's
ML-DSA-44 public key for the same epoch.

#### Signature

The signature is pure ML-DSA-44 ([FIPS 204]) with context string
`ALPENGLOW_PQF` (13 ASCII bytes) over the following message `M`:

| Offset | Size | Field | Type |
|---|---|---|---|
| 0 | 8 | `slot` | `u64` (le) |
| 8 | 32 | `block_id` | `[u8; 32]` |

The signature is then chunked into the `signature_chunk` of votes as
detailed above.

Note: normal Alpenglow votes also include the `shred_version` as part of the
signature. Post-quantum finalization votes do not need this - the requirement
was to differentiate in case of a hard fork cluster restart, however we would
never perform a cluster restart that rolls back a post-quantum finalized block.

### Verifying a direct post-quantum proof

Clients can opt in to collecting and verifying votes. For a block in epoch
`E`, verify each signature using the vote account's ML-DSA-44 key for `E`.

Let `S` be the set of distinct vote account addresses admitted in both
`E` and `E + 1` with a valid vote for that slot and block ID.

Let `stake(E, S)` be the sum of the weights of accounts in `S` in epoch `E`.
Let `total(E)` be **all** admitted stake in `E`, including accounts outside
the intersection and accounts that did not vote.

```text
5 * stake(E, S) >= 3 * total(E)
5 * stake(E + 1, S) >= 3 * total(E + 1)
```

Each account contributes once to each tally, using the weight from the
corresponding record. For example, if each epoch has 100 units of stake and
91 units carry over, the signers must still represent at least 60 units in
each epoch. A proof with 60 units in `E` and 59 in `E + 1` fails.

### Reporting finality across epochs

Verification starts at the activation of post-quantum voting feature flag.
Verifiers assume the current vote account set and keys as trusted.

If the verifier lacks a direct post-quantum proof for any epoch, it must
withhold post-quantum finality for **all subsequent epochs**. It retains the
last verified result. Only a direct post-quantum proof for a slot in the
missing epoch can fill the gap. If that proof arrives late, the verifier
can process pending epochs in order. If the epoch never produces a direct
post-quantum proof, reporting stops indefinitely.

The intention is that any epoch without a direct post-quantum proof could
have been compromised. Thus the stake information and ML-DSA-44 public keys
it generates for the next epoch cannot be trusted.

The verifier can also report ancestors of a directly post-quantum finalized
block after checking their parent links. Possible interfaces include a
Geyser notification and a dedicated RPC commitment level.

### Safety proof

**Claim.** Any two blocks that honest verifiers accept as post-quantum
finalized lie on one chain. If they occupy the same slot, they are identical.
This is the safety property of [Alpenglow v1.1, §2.9, Theorem 1] applied
to post-quantum finality.

Assume a common trusted starting state, deterministic replay, unforgeable
ML-DSA-44 signatures, and block IDs that commit to a unique parent chain.
For each record, count the stake of all validators that could violate the
ancestry rule in either of the two epochs that use it, including those with
compromised ML-DSA-44 keys. Their combined weight must be strictly less than
20% of that record's admitted stake. The adversary may forge BLS signatures.
The proof also tolerates Ed25519 forgery if stake changes and key rotations
are already secured by a scheme the adversary cannot forge.

**Proof.** Start with the common record for the activation epoch. Given a
common record for `E`, two direct post-quantum proofs in `E` each cover at
least 60% of its stake. Their signers overlap by at least
`60% + 60% - 100% = 20%`, so an honest validator signed both. Its ancestry
check places both blocks on one chain. Replaying either history gives the
same selection at the start of `E`, establishing a common record for
`E + 1` by induction.

For proofs in adjacent epochs, the second tally of the earlier proof and
the first tally of the later proof use that same record.

| Proof for a block in | Stake in E | Stake in E + 1 | Stake in E + 2 |
|---|---|---|---|
| E | ≥ 60% | ≥ 60% | |
| E + 1 | | ≥ 60% | ≥ 60% |

The two proofs share at least 20% of the stake in `E + 1` by vote account
address. At least one honest account therefore voted for both blocks.
Even if different keys signed those votes, the account's signing history
binds both signers to the same chain. Since slots increase from parent to
child, the later block descends from the earlier one. This also holds for
proofs received late.

For blocks farther apart, the reporting rule supplies a direct post-quantum
proof in every intervening epoch. Applying the adjacent argument successively
puts both blocks and all their ancestors on one chain. Strictly increasing
slots give at most one block per slot.

[Alpenglow v1.1, §2.9, Theorem 1]: https://github.com/rogerANZA/Alpenglow-White-Paper/blob/main/Alpenglow-v1.1.pdf

### Edge Cases

- If either record is unavailable, the verifier must wait. If the accounts
  eligible in both epochs represent less than 60% in either, a direct
  post-quantum proof is impossible even with unanimous participation.
- In order to satisfy rule 3 of post-quantum finalization voting, validators
  must keep track of their latest vote durably across restarts. If lost a
  validator must not cast a post quantum finalization vote until it sees a
  directly post-quantum finalized block.

### Validator Components Affected

| Component | Impact |
|---|---|
| Vote Program | Verifies proofs and manages registration PDAs. |
| VAT selection | Checks key uniqueness and records keys and stake weights. |
| Consensus and networking | Signs, broadcasts, and verifies votes. |
| Restart handling | Restores signing history and verified epoch progress. |
| RPC and Geyser | May expose the last verified result. |

## Alternatives Considered

- **Put the ML-DSA-44 Pubkey in the Vote Account** As this is a rather large
  pubkey, this could create performance concerns during bank hash calculations.
  Furthermore, this enshrines ML-DSA-44, while the PDA approach offers flexibility
  should a different scheme be desirable in the future.
- **Count only the block epoch's stake.** With 100 units of admitted stake
  in each epoch, replacing 9 units lets two conflicting quorums share only
  11 units. Each could include those 11 Byzantine units, 40 distinct honest
  units, and 9 units leaving or joining the set. Requiring 60% in both
  epochs rules out this case.
- **Sign every Alpenglow vote with ML-DSA-44.** This would cover earlier
  voting stages but adds larger signatures and overhead to each of those
  messages. Additionally a future proposal for Quantumglow will use hash based
  signatures to avoid the overhead while retaining post-quantum security and
  liveness.
- **Put post-quantum votes on chain.** This would give verifiers a durable
  source for votes but add transaction bandwidth, execution, and
  ledger storage costs.
- **Use another post-quantum signature scheme.** Other schemes offer
  different key sizes, signature sizes, and verification costs. However
  ML-DSA-44 is standardized in FIPS 204.

## Impact

Validator operators generate and register a key before admission enforcement
and configure their validator to use it when voting begins. Operators must
complete registration before the VAT feature gate activates.

Applications that depend on the new signal opt in through a client
that verifies and tracks it.

Each post-quantum finalization vote adds an additional bandwidth overhead per
slot - roughly 2,420-byte ML-DSA-44 signature plus message metadata and
transport overhead.

## Security Considerations

Binding the proof of possession to the vote account address prevents a
second account from copying a public key and its proof to disqualify the
original account from VAT admission. A key holder can still produce valid
proofs for multiple accounts. The VAT uniqueness check prevents a single
finalization signature from counting for multiple accounts in an epoch.

The signer must use secure key generation and storage and a reviewed
implementation of FIPS 204. Signing instances for the same validator,
including failover instances, must share or recover the same durable
signing record. Verifiers should bound the resources spent on malformed or
duplicate messages.

The authorized withdrawer controls registration, rotation, and removal.
If it uses Ed25519, it must register the initial trusted key before Ed25519
becomes forgeable. Registering a finalization key does not change the withdrawer.
Unauthorized key replacements count toward the Byzantine stake bound.
Verifiers rely on honest signers to preserve voting history across
rotations. Migrating existing vote and stake accounts to post-quantum
authorities is outside the scope of this proposal.

The PDA and proof of possession bind the key to a vote account address.
If that address is reused, the new authorized withdrawer can reclaim any
remaining PDA balance or replace the key for future epochs. A stale
registration can also satisfy the VAT key check without the new operator
holding the signing key. Even after removal, an old proof remains valid
for the same address. Reusing that key on a different vote account risks
exclusion of both accounts under the VAT uniqueness rule.

If an attacker recreates a closed vote account, any stake still delegated
to that address and subsequently admitted under the attacker's control
counts toward the Byzantine stake bound, even if the old PDA was closed.

Post-quantum finality only attests to agreement on a chain.
Applications still depend on the signature schemes used to authorize
transactions and other state changes on that chain.

## Drawbacks

Stake movement or insufficient funds for VAT can prevent an entire epoch
from reaching both thresholds. A permanent gap halts the post-quantum
signal even if every validator votes in subsequent epochs. Ordinary
Alpenglow finalization can continue.

This adds a second signing and verification path, epoch key records, and
operator key management. A full post-quantum Alpenglow upgrade may replace
this path and require another migration.

## Backwards Compatibility

Registration and unregistration add new instructions. Existing `Withdraw`
calls remain valid. Enforcing the VAT admission rule breaks backwards
compatibility.

Activating post-quantum voting is backwards compatible. The separate voting
feature gate allows the [two-epoch delay](#activation-order) after VAT
enforcement begins.

## Conformance

Run a community cluster through all three feature activations. Activate the
VAT key requirement in epoch `E` and voting in `E + 2`. Verify that validators
cast no post-quantum votes and clients report no post-quantum finality in
`E` or `E + 1`. Check that the admitted sets for `E + 2` and `E + 3` both
exclude unregistered vote accounts.

Give two otherwise eligible vote accounts distinct validator identities
and BLS keys but the same ML-DSA-44 public key. Generate a separate valid
proof for each vote account. Before VAT enforcement, verify that one ranks
above the stake cutoff and the other below it. After activation, verify
that VAT excludes both accounts before ranking and that the next eligible
account fills the open slot.
After one account rotates to a unique key, verify that both return to
normal stake ranking when the new key takes effect.

Check that clients agree on registration authorization, VAT eligibility,
the epoch in which a key takes effect, and the stake weight and public key
used for each vote. Exercise both paths to direct Alpenglow finalization
and verify that votes are only cast after replay.

Verify that receivers use the vote's epoch to resolve the QUIC peer identity,
even when chunks arrive in the next epoch. Check that receivers drop chunks
from identities absent from that epoch's rank map and never combine chunks
from different vote accounts for the same slot and block ID.

Verify that registration and rotation succeed on an initialized
`VoteStateV4` account and each supported later version without modifying
the vote account. Reject uninitialized accounts and versions before v4.

Check the exact PDA bytes after registration and key rotation with each
supported transaction format. For v2, use an ML-DSA-44 signer whose key
differs from the finalization key and verify that the PDA stores the key
from the instruction data.

Test registration and rotation with a missing or truncated proof, a
corrupted signature, and proofs for a different vote account, public key,
or signing context. Verify that each attempt fails without creating or
changing the PDA. A valid transaction signature alone must never suffice.

Verify that an unknown discriminant or an incorrect data length causes both
the update and the VAT eligibility check to fail.

Check that valid and invalid proof attempts incur the same verification
charge. With insufficient CU for verification, the PDA must remain unchanged.

Verify that unregistration consumes 2,100 CU, closes the PDA, refunds its
entire balance, and leaves previously selected epoch records intact.
Reject a missing or incorrect withdrawer signature, a noncanonical PDA,
or a refund to the PDA itself. Verify that a full `Withdraw` alone leaves
the PDA intact and that a failed `Withdraw` rolls back unregistration in
the same transaction.
