---
simd: 'XXXX'
title: Native Signer Policy
authors:
  - gouhldev
category: Standard
type: Core
status: Idea
created: 2026-12-29
feature: (fill in with feature key and github tracking issues once accepted)
extends: SIMD-0759
---

## Summary

Allow an existing on-curve Ed25519 address (the **subject**) to permanently
replace its signing key with a rotatable **authority**, without changing the
address, its history, or any program-held copy of that address. A native
Signer Policy program stores one unclosable policy account per enrolled
subject. The authority signs v2 transactions through typed signature scheme
`0x02`. The runtime checks that descriptor against the policy account when
the transaction is loaded, **before fees are charged**, on both ingest
sigverify (stateless cryptographic check) and replay (stateful policy check).
Legacy signatures by the original key are rejected for enrolled subjects.

This is a **one-way seller-bricked** design: after enrollment, the subject's
raw Ed25519 key MUST NOT be able to authorize transactions. There is **no**
admin or operator bypass, **no** hidden fee path, **no** close/reassign of
the policy account, and **no** instruction that restores a prior generation.
The seller cannot reclaim or reverse signing rights after a completed
enrollment or rotation. Once this feature has activated, enrollment is
**irreversible for enrolled subjects**: a later Feature-program
deactivation MUST NOT restore legacy signatures. Deactivation MAY only
halt **new** Enroll instructions. See
[Feature-gate activation semantics](#feature-gate-activation-semantics).

## Motivation

Today an Ed25519 address **is** its public key. There is no protocol mechanism
to change who can sign for it. Key rotation, recovery after a suspected leak,
and transfer of a wallet to a new owner all require moving every asset to a
new address. Moving assets is incomplete in practice:

- Many programs store an address as an authority. There is no registry of
  every place an address is referenced.
- Some positions and authorities cannot be transferred at all.
- The old key keeps working forever for anything that later arrives at the
  old address (airdrops, residual SOL, later-created ATAs).
- Address-derived state (associated token accounts) and the address's
  on-chain history are lost if the identity moves.

The concrete use case this proposal is written for is **wallet / key
transfer**:

1. The **buyer MUST keep the same address**, the same ATAs, the same program
   authorities, the same contents, and the same history.
2. The **seller MUST be permanently unable to sign** for that address on-chain
   after enrollment (or after a subsequent rotation away from any key the
   seller still holds). Deletion of the seller's seed is unprovable; the
   protocol MUST reject the seller's raw key even if the seed is retained.
3. The seller typically **retains the raw key** after a sale. That is the
   threat, not an edge case.

A protocol-level policy fixes this for every program at once. Programs keep
seeing the same address with `is_signer = true`. The expected outcome is
opt-in key rotation for existing on-curve addresses with no migration of
assets.

This is **not** SIMD-0759. SIMD-0759 introduces v2 typed signatures so that
**new** addresses can be authorized by schemes other than Ed25519 (ML-DSA-44
first). It explicitly does **not** migrate existing Ed25519 accounts: users
opt in by moving funds to typed-signer addresses. Native Signer Policy
extends the v2 `TypedSignatures` array with scheme `0x02` so an **existing
on-curve address** can stay put while its signing key rotates.

## Dependencies

This proposal depends on the following proposals:

- **[SIMD-0759]: Typed Transaction Signers**

    Provides the v2 transaction format (`VersionByte` 130 / `0x82`) and the
    `TypedSignatures` array. This proposal adds scheme `0x02` to that array
    and a runtime state check that SIMD-0759 does not have. As of 2026-12-29,
    SIMD-0759 is merged into the SIMD repository with status Idea and no
    feature key. This proposal MUST NOT activate before SIMD-0759.

- **[SIMD-0385]: Transaction V1 Format**

    The v1 message layout that v2 reuses. The v2 message is
    `0x82 || v1_message_body`.

[SIMD-0759]: https://github.com/solana-foundation/solana-improvement-documents/pull/759
[SIMD-0385]: https://github.com/solana-foundation/solana-improvement-documents/pull/385

## New Terminology

- **Subject**: An on-curve Ed25519 address that has enrolled in a signer
  policy. `Addresses[i]` for a policy signature is the subject itself (not a
  derived address).
- **Policy account**: The program-derived account that records a subject's
  current authority and generation. Unclosable for the life of the cluster.
- **Authority**: The on-curve Ed25519 public key currently allowed to produce
  policy signatures for a subject. The authority key does not appear in the
  transaction's account keys unless it is also a required signer in its own
  right.
- **Generation**: A monotonically increasing `u64` stored in the policy
  account and bound into every policy signature. Starts at `1` on Enroll.
  Rotate always increments; rotating back to a previous authority MUST NOT
  revive an old generation.
- **Policy signature**: A v2 typed signature of scheme `0x02`.
- **Legacy signature**: An Ed25519 signature by the address's own key, in a
  legacy, v0, v1, or v2 (`0x00`) transaction.
- **Seller-bricked**: After enrollment, the subject's raw key MUST be
  rejected as a transaction signer, with no fee charged, no nonce advanced,
  and no remaining instruction that restores that key's privilege except a
  later Rotate authorized by the **current** authority (which still bumps
  generation, so previously captured signatures stay dead).

## Detailed Design

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in [RFC
2119](https://www.ietf.org/rfc/rfc2119.txt) and [RFC
8174](https://www.ietf.org/rfc/rfc8174.txt).

### One-way seller-bricked invariant (normative)

The following MUST hold for the life of an enrolled policy account:

1. There is **no** instruction that closes, resizes below `POLICY_LEN`,
   reassigns ownership of, or debits lamports from a policy account.
2. There is **no** admin, operator, escrow, validator, or feature-team
   key that can sign for a subject, rotate a policy, or reverse enrollment
   except the current authority recorded in that policy account (via Rotate).
   Cluster Feature-program deactivation is **not** an un-brick: it MUST NOT
   restore the subject's raw key. See
   [Feature-gate activation semantics](#feature-gate-activation-semantics).
3. There is **no** hidden fee, kickback, or protocol cut on Enroll, Rotate,
   or policy-signed transactions. Policy signatures cost **one** signature
   for the existing per-signature fee and cost model, the same as scheme
   `0x00`. Enroll charges only ordinary rent for the policy account, paid by
   the declared `payer`.
4. After Enroll, a legacy signature for the subject MUST fail the runtime
   policy check. After Rotate, every policy signature whose `generation` is
   not the stored generation MUST fail, including signatures produced by the
   same authority key under an earlier generation.
5. If a valid policy account is present for a subject, that subject MUST
   be able to authorize transactions **only** via scheme `0x02` matching
   the stored generation and authority, **including after** a later
   deactivation of the `native_signer_policy` Feature account. Presence of
   the policy account, not the live feature flag, is what bricks the
   seller.

### Signer Policy program

A native program, the Signer Policy program, is added at feature activation
with a fixed program id to be assigned at acceptance.

No program id is allocated by this proposal.

The program owns every policy account. It has exactly two instructions:
Enroll (`0x00`) and Rotate (`0x01`).

### Policy account: PDA derivation and layout

The policy account for a subject is the **canonical** PDA of seeds
`["signer-policy", subject]` under the Signer Policy program:

```text
POLICY_SEED = "signer-policy"          # 13 ASCII bytes
(policy_address, bump) = find_program_address([POLICY_SEED, subject], SIGNER_POLICY_PROGRAM_ID)
```

Implementations MUST use the canonical bump returned by
`find_program_address`. Enroll MUST reject a non-canonical PDA.

Account data is exactly **83 bytes** (`POLICY_LEN = 83`):

| Offset | Size | Type | Field |
| ---: | ---: | --- | --- |
| 0 | 8 | `[u8; 8]` | Magic `SIGPOL01` (`53 49 47 50 4f 4c 30 31`) |
| 8 | 1 | `u8` | Version, MUST be `1` |
| 9 | 1 | `u8` | Canonical bump |
| 10 | 1 | `u8` | `legacy_revoked`, MUST be `1` (tombstone; no encoding of `0` is valid) |
| 11 | 8 | `u64` LE | `generation` |
| 19 | 32 | `Pubkey` | `subject` |
| 51 | 32 | `Pubkey` | `authority` |

Decode MUST fail unless `len == 83`, magic matches, version is `1`, and
`legacy_revoked == 1`. A policy account owned by the program that fails
decode MUST cause every transaction that uses that subject as a required
signer to be rejected with `SignerPolicyViolation`.

A policy account MUST be rent-exempt when created. Once created it exists
for the life of the cluster.

### Instructions: Enroll and Rotate

Both instructions' **data is exactly one tag byte**. Any other length or tag
MUST fail (`InvalidInstructionData`).

Both instructions MUST be **top-level** instructions. Invocation through CPI
MUST fail. Conformance: the program MUST abort unless the invoke-context
**stack height is exactly 1**. This check is **normative** on every native
and syscall CPI path (Agave `InvokeContext` / Firedancer equivalent). The
error MAY be `InvalidInstructionData` or a dedicated variant; omitting the
`stack_height` check is non-conformant.

#### Enroll (tag `0x00`)

Instruction data:

```text
data = 0x00
```

Accounts, in order:

| Index | Account | Signer | Writable |
| ---: | --- | --- | --- |
| 0 | `subject` | yes | no |
| 1 | policy PDA | no | yes |
| 2 | `authority` (new) | yes | no |
| 3 | `payer` | yes | yes |
| 4 | System Program | no | no |

The program MUST:

1. Verify account 1 is the canonical PDA for `subject`.
2. Verify account 1 is **not** already owned by the Signer Policy program
   (re-enrollment MUST fail, `AccountAlreadyInitialized`).
3. Verify `subject` is on the Ed25519 curve.
4. Verify `authority` is on the curve and `authority != subject`.
5. Create the account via the System Program (`create_account` if
   `lamports == 0`; otherwise top up rent from `payer` if needed, then
   `allocate` + `assign`), signed with seeds
   `[POLICY_SEED, subject, bump]`. A prefunded System-owned account at the
   PDA MUST NOT count as an existing policy.
6. Write the 83-byte layout with `generation = 1`, `legacy_revoked = 1`,
   `subject`, `authority`, and the canonical bump.

Both `subject` and `authority` MUST sign, so neither party can enroll the
other unilaterally. After a successful Enroll the subject's raw key is
bricked for transaction signing; that is the sale/handover.

#### Rotate (tag `0x01`)

Instruction data:

```text
data = 0x01
```

Accounts, in order:

| Index | Account | Signer | Writable |
| ---: | --- | --- | --- |
| 0 | `subject` | yes | no |
| 1 | policy PDA | no | yes |
| 2 | `new_authority` | yes | no |

`subject`'s signer privilege MUST come from an accepted **policy
signature** by the current authority (scheme `0x02` matching stored
`generation` and `authority`). The program MUST:

1. Verify account 1 is the canonical PDA and is owned by the program, and
   that decoded `subject` matches account 0.
2. Validate `new_authority` as in Enroll (`on-curve`, `!= subject`).
   `new_authority` MAY equal the current authority; that still increments
   generation and invalidates every outstanding signature of the old
   generation.
3. Set `authority = new_authority`.
4. Set `generation = generation + 1`, failing on overflow
   (`ArithmeticOverflow`) rather than wrapping.

**Rotate-back MUST NOT revive an old generation.** If generation 1 used
authority `A`, generation 2 used `B`, and generation 3 rotates back to `A`,
a scheme `0x02` signature carrying `generation = 1` MUST still fail. Only
`generation = 3` with authority `A` is valid.

There is no "un-enroll", "restore legacy", or "admin rotate" instruction.

### v2 transaction layout (byte-level)

A v2 transaction is identical to SIMD-0759 except for the additional scheme
and the placement of typed signatures **after** the message (as in
SIMD-0385 / SIMD-0759: the signed message is the portion prior to
`TypedSignatures`).

```text
message         = 0x82 || v1_message_body
transaction     = message || typed_signature[num_required_signatures]
```

`0x82` is decimal 130 (`MESSAGE_VERSION_PREFIX | 2`). `v1_message_body` is
the SIMD-0385 v1 message **without** its version byte.

There is one typed signature per required signer, in `Addresses` order.

#### Scheme `0x00` — Ed25519 (65 bytes)

```text
typed_signature = 0x00 || signature[64]
```

The signature is an ordinary Ed25519 signature of `message` (including the
`0x82` version byte) verified with `Addresses[i]` as the public key, as in
SIMD-0759.

#### Scheme `0x02` — Ed25519 policy (105 bytes)

```text
typed_signature = 0x02 || generation[8 LE] || authority[32] || signature[64]
```

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 1 | Scheme `0x02` |
| 1 | 8 | `generation`, little-endian `u64` |
| 9 | 32 | `authority` public key |
| 41 | 64 | Ed25519 `signature` |

Scheme `0x02` does **not** derive an address. `Addresses[i]` **is** the
subject. This replaces SIMD-0759's `bump || public_key` for this scheme
only. A policy signature is 40 bytes larger than a scheme `0x00` signature
(105 vs 65).

#### Policy signing preimage (domain-separated)

The authority signs, and sigverify verifies, this exact concatenation
(byte strings, no length prefixes, no separators beyond those in the
domain string):

```text
preimage = "solana-signer-policy-v1"   # 23 ASCII bytes
        || subject                     # 32 bytes, Addresses[i]
        || generation                  # 8 bytes, little-endian u64
        || authority                   # 32 bytes
        || message                     # 0x82 || v1_message_body
signature = Ed25519.Sign(authority_sk, preimage)
valid     = Ed25519.Verify(authority, preimage, signature)
```

Binding subject, generation, and authority makes a policy signature useless
for any other address, generation, or authority. The domain prefix
separates it from a legacy Ed25519 signature over the same `message`.

#### Limits, unknown schemes, canonical encoding

- The whole transaction MUST be at most **4096 bytes**. The v1 limits on
  signatures, accounts, and instructions apply.
- A transaction MUST contain exactly `num_required_signatures` typed
  signatures. Truncated input MUST be rejected. Packet parsing MUST reject
  **trailing bytes** after the last typed signature.
- Unknown or inactive scheme bytes MUST be rejected (sanitization /
  `UnsupportedVersion` or equivalent before activation; after activation,
  unknown schemes fail sanitization). Scheme `0x01` (ML-DSA-44) is defined
  by SIMD-0759, **not** by this proposal. This proposal does not implement
  `0x01`.
- Serialization MUST be canonical: decoding and re-encoding an accepted
  transaction yields the same bytes.

### Wire encoding across message versions

| Format | Carries a policy signature | Policy check applies |
| --- | --- | --- |
| Legacy | No | Yes; every signer is treated as legacy |
| v0 | No | Yes; every signer is treated as legacy |
| v1 (SIMD-0385) | No | Yes; every signer is treated as legacy |
| v2 (SIMD-0759 + this) | Yes, scheme `0x02` | Yes |
| Later versions | MUST define an equivalent descriptor | Yes |

Legacy, v0, and v1 store each signature as exactly 64 bytes, so there is no
room for a descriptor. Those layouts stay unchanged and are always treated
as legacy signatures. An enrolled subject can sign **only** v2 or later
transactions that carry an accepted policy signature.

Entry hashing uses only the 64-byte `signature` field of each typed
signature, as SIMD-0759 does. Generation and authority are committed
indirectly because they are part of the signed preimage.

Future transaction versions MUST either keep a descriptor with the same
meaning or reject enrolled subjects as signers.

### Signature verification (sigverify) — ingest and replay

Sigverify is **stateless**. For each typed signature it MUST:

- Scheme `0x00`: verify Ed25519 of `message` with `Addresses[i]`.
- Scheme `0x02`: verify Ed25519 of `preimage` (above) with inline
  `authority` as the public key. It MUST NOT read account state.
- Any other scheme: fail (unless another SIMD has activated that scheme).

A policy signature that passes sigverify proves only that the holder of
`authority` signed this message for this subject and generation. It does
**not** prove that this is the current on-chain policy.

This check MUST run on **packet ingest** (leader sigverify) and again on
**replay** / entry verification when validating blocks, using the same
preimage. Fork-dependent policy matching is **not** done here.

**All sigverify entrypoints MUST honor the same enablement.** That includes
serial and **parallel** workers (`ed25519_verify`, `ed25519_verify_serial`,
GPU/CPU batch verify, Firedancer verify tile). When scheme `0x02` is a
valid scheme on the working bank (see
[Feature-gate activation semantics](#feature-gate-activation-semantics)),
every path MUST parse it and verify the policy preimage. A path that
hard-codes `enable_tx_v2 = false` (or equivalent) while another path
accepts v2 is **non-conformant** and MAY discard or accept packets
divergently — a consensus and liveness bug.

### Runtime policy check (bank and SVM) — before fee collection

The runtime MUST apply the following check to every transaction **before**
validating the fee payer or charging any fee, and **before** advancing a
durable nonce, whenever a required signer's policy account is present
**or** the `native_signer_policy` feature is currently active (so that
unenrolled addresses presenting scheme `0x02` are still rejected, and so
that Enroll can be refused when the live flag is off). Placement in Agave:
`TransactionBatchProcessor::validate_transaction_nonce_and_fee_payer`,
ahead of `validate_transaction_fee_payer`. Errors raised later, during
account loading, produce fees-only transactions, which this proposal
forbids.

**Sticky enrollment:** if the policy PDA for `Addresses[i]` exists and is
owned by the Signer Policy program, the check in step 3 below MUST run
**even if** the Feature account is later inactive. A client that skips
the check because `native_signer_policy` is false is non-conformant and
would un-brick sellers — forbidden.

For each required signer `Addresses[i]` where
`i < num_required_signatures`:

1. Load the policy account for `Addresses[i]` from the same account view
   used to load the transaction's accounts (current fork, current position
   in the block).
2. If no account exists there, or the account is not owned by the Signer
   Policy program, the address is **not enrolled**. A legacy signature is
   accepted. A policy signature is rejected (`SignerPolicyViolation`).
3. If the account is owned by the Signer Policy program, it MUST decode as
   a valid policy whose `subject` equals `Addresses[i]`. A **legacy**
   signature is rejected. A **policy** signature is accepted only if its
   `generation` and `authority` equal the stored values.

If any signer fails, the transaction is rejected with
`TransactionError::SignerPolicyViolation` (new variant; see below) and is
**not** executed, **MUST NOT** pay fees, and **MUST NOT** advance a durable
nonce.

An accepted policy signature confers the ordinary signer privilege on
`Addresses[i]`. The SVM passes `is_signer = true` for the **subject** into
every instruction that references it. The authority's key does not appear
in the message and is not an account of the transaction unless listed
separately.

### New `TransactionError` variant

This proposal adds:

```text
TransactionError::SignerPolicyViolation
```

All policy-check failures (unenrolled address presenting scheme `0x02`,
enrolled address presenting legacy / scheme `0x00`, mismatched generation
or authority, undecodable policy account for a required signer) MUST use
this variant, **not** `SignatureFailure`.

`SignatureFailure` remains the error for cryptographic Ed25519 verify
failures in sigverify. Reusing it for policy mismatches makes RPC, dashboards,
and client retry logic unable to tell a bad signature from a bricked seller
key.

Malformed descriptors (duplicate signer index, index out of range) remain
`SanitizeFailure`.

### CPI rule

An enrolled subject MUST NOT have `is_signer = true` in any cross-program
invocation unless that transaction carries an **accepted top-level policy
signature** for it. When a CPI is prepared, if any account marked as a
signer is an enrolled subject without such a top-level policy signature,
the CPI MUST fail with `PrivilegeEscalation`.

The set of restricted subjects is computed once, at transaction load, from
every **on-curve** account key of the transaction, including keys loaded
through address lookup tables. An enrolled subject that is not a required
signer is therefore restricted. Because enrollment can only be done by a
required signer of the same transaction, a subject cannot become enrolled
partway through a transaction that did not already authorize it at the top
level.

Enroll and Rotate MUST refuse CPI via the **stack height == 1** rule
above. The CPI signer restriction (`PrivilegeEscalation`) and the
stack-height rule are **normative**, not optional hardening. Both MUST
exist in every client; a test suite that only runs LiteSVM (which lacks
both) MUST NOT be treated as coverage of this section.

This is defense in depth: an on-curve address normally cannot gain a signer
privilege through CPI that it did not have at the top level. The check makes
that guarantee explicit for enrolled subjects on both the syscall and native
CPI paths.

### Fees and pre-fee rejection

A transaction that fails the policy check MUST NOT pay fees and MUST NOT
advance a durable nonce.

- For a recent-blockhash transaction, the failure is handled as a no-op in
  the manner of SIMD-0290 when that no-op handling is active: the
  transaction MAY remain in the block without effect and without fees. This
  keeps a block valid when a policy changes earlier in the same block.
- For a durable nonce transaction, the failure makes the transaction
  unprocessable, as for other nonce failures.

Accepted policy signatures cost **one** signature each for fees and the
cost model, regardless of the extra 40 bytes of descriptor.

There is **no** additional protocol fee, marketplace fee, or program
withdraw on policy accounts.

### Scheduler: implicit policy PDA locks

The policy account is **not** declared in the transaction. The scheduler
MUST still lock it. These locks are **normative and consensus-critical**,
not an optimization:

- **Read-lock** `policy_address(key)` for **every account key** of the
  transaction — required signers and non-signers alike, including keys
  loaded through address lookup tables. This is a deliberate superset of
  the on-curve keys whose policy accounts the CPI restriction actually
  reads: locking only required signers is **non-conformant**, because a
  transaction that merely *references* an enrolled subject (without
  signing for it) still reads that subject's policy for the CPI check.
  If such a transaction executed in a parallel batch against pre-Rotate
  policy while replay observed post-Rotate policy, leader and replay
  could disagree on validity. Broader locks only reduce parallelism;
  they never change validity.
- **Write-lock** (upgrade the read lock) the subject's policy PDA on a
  top-level Enroll or Rotate of that subject. If a policy PDA is already
  declared in the transaction's account keys, the declared lock orders
  it and no implicit lock is added; Enroll/Rotate MUST declare the PDA
  writable. Duplicates keep the strongest (write) lock.

A transaction that writes a policy account MUST be ordered against every
other transaction that references that subject as any account key, so
that each later transaction observes the new policy. Replay MUST derive
the identical lock set. A client that schedules a leftover seller spend
— or any non-signer reference to the subject — concurrent with Enroll
or Rotate of the same subject, without this lock set, is
non-conformant: same-slot ordering would be unspecified and MAY fork.

The policy is evaluated once, at transaction load. A transaction that
enrolls or rotates a subject is authorized under the policy in effect at
its **start**, and the subject remains a signer for the rest of that
transaction. This lets enrollment and a payment (for example an escrow
release) settle atomically. A seller transaction **earlier** in the same
block than Enroll is still a valid legacy spend (not yet enrolled); a
seller transaction **later** in the block MUST observe the new policy and
fail. Without the lock, that order is not guaranteed.


### RPC / JSON

RPC MUST report v2 transactions as version **2**, not as v1.

JSON encoding of a v2 transaction MUST expose typed signatures, for example:

```text
{
  "version": 2,
  "message": { /* v1 message body fields */ },
  "signatures": [ /* base58 of the 64-byte signature field only, for compatibility */ ],
  "typedSignatures": [
    { "scheme": 0, "signature": "<base58>" },
    {
      "scheme": 2,
      "generation": "<u64 as string>",
      "authority": "<base58 pubkey>",
      "signature": "<base58>"
    }
  ]
}
```

Exact field names MAY be adjusted during implementation review, but:

- Clients MUST be able to round-trip scheme, generation, authority, and
  signature.
- `getTransaction` / `getBlock` MUST NOT drop typed-signature metadata.
- A method `getSignerPolicy(address, minContextSlot?)` SHOULD return the
  decoded policy (or null if unenrolled) pinned to a slot so historical
  verification is possible.

`simulateTransaction` MUST apply the same pre-fee policy check as
execution, or wallets will show seller transactions as succeeding.

### Ledger / archival

Ledger, `storage-proto`, BigTable, and any archival path MUST preserve the
**full v2 wire bytes**, including scheme bytes, generation, and authority.
Decoding a stored v2 transaction MUST restore `v2_signers` / typed
signatures. Dropping that metadata and re-encoding as v1 is a consensus and
explorer bug: historical blocks could not be re-verified.

### Compute cost model

Policy lookup adds work per required signer; the CPI restriction and
the implicit policy-PDA locks add work per account key (every key,
including lookup-table-loaded keys): one PDA derivation per key, plus
account loads for the keys actually checked. Whether implicit locks
count against the transaction account-lock limit, and how derivations
are charged, is TBD with the measurements below — the every-key scope
increases derivation count and MUST be included.

**Numbers: TBD (measurement pending).** Nothing in this filing is a
validator-measured cost. How it MUST be measured before activation:

1. Criterion (or Firedancer equivalent) benches in both clients on pinned
   hardware, gate-off vs gate-on:
   - PDA derive (`find_program_address` / equivalent) per signer, cached
     bump vs uncached.
   - AccountsDB load of a missing policy PDA (negative lookup) and of a
     present policy PDA, cache hit vs miss.
   - Full pre-fee policy check at 1 / 4 / 16 required signers.
   - Replay path (every replayed transaction pays the check again).
2. Report as microseconds (or CU if charged as compute) **and** as percent
   overhead vs the same transaction with the gate off. Publish hardware,
   commit, and command.
3. Decide, from those numbers, the CU / loaded-bytes charge for the
   implicit policy account so the lookup is not a free-read DoS.

Off-client proxy measurements MUST NOT be cited as Agave or Firedancer
costs.

An in-memory index of enrolled subjects is an allowed optimization and MUST
NOT change results (see [Performance of the policy lookup](#performance-of-the-policy-lookup)).

### Performance of the policy lookup

A naive implementation derives one PDA and performs one account lookup for
every required signer of every transaction. Most of those lookups find
nothing, because most addresses will not be enrolled.

Policy accounts are never deleted, so the set of enrolled subjects only
grows. Validators SHOULD keep an in-memory index of enrolled subjects and
consult it before touching accounts:

1. Look up the signer in the index. If it is absent and the signature is
   legacy, skip the rest of the check for that signer.
2. Otherwise load the policy account and apply the full check.

The index MUST include every subject enrolled on the current fork,
including enrollments earlier in the same block and the same batch. It MAY
include subjects enrolled only on other forks (extra entries only cause an
unnecessary lookup). It MUST be rebuilt from the accounts snapshot on
startup, or persisted alongside it.

### Feature-gate activation semantics

One feature gate, `native_signer_policy`, on **first activation** enables
**together**:

- the Signer Policy program account (executable from the activation bank
  onward, and it MUST remain loaded thereafter so Rotate and policy
  lookups keep working);
- sanitization and sigverify of scheme `0x02` on **every** sigverify
  entrypoint (serial and parallel);
- the runtime policy check;
- the CPI signer restriction (including stack height);
- scheduler locks on policy PDAs;
- Enroll.

It MUST NOT activate before the SIMD-0759 feature. Before **first**
activation:

- scheme `0x02` is unknown and fails sanitization / `UnsupportedVersion`;
- the Signer Policy program account MUST NOT exist (Enroll MUST fail as
  invalid program);
- no policy state created "early" becomes active later.

V2 (`0x82` and scheme `0x00` / `0x01`) is SIMD-0759's gate; this
proposal's gate only adds scheme `0x02` and the policy program/check. No
feature key is allocated by this proposal.

Activation on a cluster is performed by the existing Feature program after
both Agave and Firedancer releases contain the code and cluster operators
have upgraded. **Activation is decided by core developers and validators,
not by the authors of this SIMD.**

#### Irreversibility for enrolled subjects (normative)

**Rationale.** The product requirement is that a seller who retained the
raw key has **permanently zero** on-chain signing access after Enroll.
Solana Feature accounts can be deactivated. If deactivation skipped the
policy check, every enrolled seller would be un-bricked at once — a
cluster-wide admin bypass of seller-bricking, which this SIMD forbids.

**Rule.** After this feature has activated on a fork:

1. **Policy-account presence is sufficient.** If a valid policy account
   owned by the Signer Policy program exists for a subject, that subject
   MUST be authorized **only** by scheme `0x02` matching stored
   `generation` and `authority`. Legacy / `0x00` / v0 / v1 signatures MUST
   fail the pre-fee check. This MUST hold whether or not the Feature
   account is still marked active.
2. **Deactivation MAY only halt new Enrollments.** If the Feature account
   is later inactive, Enroll MUST fail. Scheme `0x02` parsing, sigverify
   (all entrypoints), the runtime check for existing policy accounts,
   CPI restriction, scheduler locks, and **Rotate** MUST continue. Rotate
   remains so a buyer is not frozen to a lost-but-current authority
   generation solely because Enroll was halted; it still cannot revive an
   old generation or the seller's raw key.
3. **The program MUST stay loaded** after first activation even if the
   Feature account is deactivated, so policy accounts remain owned and
   decodeable and Rotate remains reachable at stack height 1.
4. **No per-account un-brick.** There is still no instruction that deletes
   a policy or restores legacy signing for one subject.

**Consensus and upgrade implications.**

- A validator that treats Feature deactivation as "skip all signer-policy
  code" **forks** from one that follows this SIMD: the first accepts
  seller legacy transactions (and charges fees); the second rejects them
  pre-fee. Agave, Firedancer, and downstream forks (Jito, etc.) MUST
  implement sticky enforcement identically.
- After first activation, shipping a client **without** the sticky check
  (a binary rollback to pre-feature code) is a consensus-breaking un-brick
  if any policy account exists. That upgrade is **forbidden** by this
  SIMD. Incident response is a forward patch, not a software rollback.
- Rollback of the *cluster process* means: deactivate the Feature account
  to **stop new Enrolls**, keep enforcement for existing PDAs. It never
  means re-enabling old keys.


### Edge Cases

- A prefunded policy PDA that is still System-owned does not count as a
  policy.
- Off-curve addresses, including PDAs and SIMD-0759 derived typed-signer
  addresses, cannot enroll. The runtime MAY skip the lookup for them.
- If a policy account owned by the program cannot be decoded, every
  transaction signed by its subject MUST be rejected.
- `generation` overflow fails Rotate rather than wrapping.
- The same authority key MAY control several subjects. Each signature is
  bound to one subject.
- An authority that is itself an enrolled subject is used only as a raw
  Ed25519 key. Its own policy is not consulted. Wallets SHOULD use a
  dedicated authority key that is never enrolled.
- Vote transactions are subject to the same check. Validator identities
  SHOULD NOT enroll until vote clients support policy signing.
- `generation = 0` never appears in a valid policy account (Enroll writes
  `1`). A scheme `0x02` signature with `generation = 0` cannot match stored
  state.

### Validator Components Affected

| Validator Component             | Impact |
|---------------------------------|--------|
| Transaction Execution (Runtime) | Policy lookup per required signer before fees; new native program; new `TransactionError` |
| Virtual Machine                 | CPI rejects an enrolled subject as signer without a top-level policy signature; Enroll/Rotate refuse CPI |
| Block Packing                   | Implicit read lock on the policy PDA of every account key; write lock on Enroll/Rotate; drop known-invalid legacy signatures |
| Consensus                       | None beyond requiring identical accept/reject/fee outcomes in every client |
| Gossip                          | None |
| Turbine                         | None |
| Snapshots                       | Policy accounts are ordinary accounts; enrollment index MUST rebuild from snapshot |
| On-Chain Core BPF Programs      | None required; programs that verify raw Ed25519 in instruction data are not covered |
| Other (please describe)         | sigverify parses and verifies scheme `0x02` on ingest and replay; RPC, archival, wallets, and explorers must encode v2 |

## Alternatives Considered

### Squads / smart-account wrappers

Squads v4 and similar smart accounts already rotate members on a **PDA**
vault. That works for wallets **born** as smart accounts. It cannot take
over an existing on-curve Ed25519 address: the address is the key. Key
Scrub's true-bricking study ranks this as the best **available-today**
route for new wallets, and a dead end for raw-key inventory. Native Signer
Policy is the protocol change that covers existing addresses.

### Account abstraction / program-owned wallets

A program-owned account with a custom auth instruction can rotate keys, but
programs see a different address (the PDA), ATAs change, and every dapp
must integrate the wrapper. The point of this proposal is that **existing**
`is_signer` checks keep working on the original address.

### Stateful signer accounts (rejected by SIMD-0759)

SIMD-0759 considered storing scheme and public key in an immutable account
and carrying only scheme + signature in the transaction. That makes
signature verification **state-dependent**: metadata could differ between
forks, block producers could only safely resolve against a finalized bank,
and stateless relayers plus historical verification would break.

This proposal **does not** put the signing key in an account that sigverify
must read. The authority and generation travel **inline** in scheme `0x02`.
Sigverify stays stateless (same as SIMD-0759). The policy account is
consulted only in the runtime, after the signature is cryptographically
valid, to decide whether that descriptor is the **current** policy. That is
the difference: SIMD-0759 rejected state for **verification**; this proposal
adds state for **authorization after verification**, which is the same
pattern as durable nonces and fee-payer balance checks.

### FROST / threshold wallets

FROST (RFC 9591) can reshare an Ed25519 key so that old shares cannot sign,
**if** the address was born as a threshold key and every earlier share set
is destroyed. It does not revoke a raw key the seller already copied. It is
complementary for born wallets; it is not a substitute for this SIMD on
existing keypairs. The Zcash Foundation reference FROST crates are also no
longer supported — an implementation-risk, not a protocol argument.

### Store the policy in the subject's own account

Would change the subject's owner or data and break the System Program and
every program that expects a plain system account.

### Precompiles

A precompile verifies a signature inside the message but cannot grant
top-level signer privileges or authorize fee payment (SIMD-0759, same
objection).

### Charging fees on rejection

A revoked seller key could then drain the subject's balance through fees.
Rejected as incompatible with seller-bricking.

### A v3 descriptor section

A separate v3 section could save the 32-byte subject by using a signer
index. This SIMD uses SIMD-0759 scheme `0x02` at
**105 bytes** (`0x02 || generation || authority || signature`), with the
subject taken from `Addresses[i]`. A v3 format is unnecessary if v2 scheme
allocation is granted.

## Impact

- **Programs / dapps:** no change required for `is_signer` authorization.
  Token, stake, vote, nonce, ALT, and upgrade authorities that check
  `is_signer` on the original address keep working. Programs that verify a
  raw Ed25519 signature in instruction data against the address (Ed25519
  precompile, some oracles) MUST consult the policy account; they are
  **not** covered by the runtime check.
- **Wallets / SDKs:** MUST read policy accounts, refuse to sign legacy
  transactions for enrolled subjects, and produce scheme `0x02` signatures
  with the current generation. Enrollment is a two-party ceremony (subject
  key + new authority).
- **Validators:** MUST implement parsing, sigverify, pre-fee check,
  scheduler locks, the native program, CPI restriction, and archival of v2
  bytes. Agave and Firedancer MUST match bit-for-bit on
  accept / no-op / unprocessable / fee.
- **RPC / explorers / indexers:** MUST report version 2 and typed signature
  fields, and SHOULD display the current policy authority of enrolled
  addresses. They MUST NOT assume the first signature is a 64-byte Ed25519
  signature by the fee payer's own key.
- **Users transferring a wallet:** buyer keeps address and history; seller
  is bricked on-chain for transaction signing. Off-chain Sign In With
  Solana remains the verifier's problem until those verifiers read the
  policy (see Security Considerations).

## Security Considerations

**Seller key compromise / retained seed.** This is the intended threat
model. After Enroll, the retained seed MUST NOT produce a fee-paying or
state-changing transaction. There is no "grace period" and no seller
override.

**Feature deactivation is not an un-brick.** A live Feature flag that
skipped the policy check would give every retained seller key access
again. After first activation, enforcement is sticky on policy-account
presence. See [Irreversibility for enrolled subjects](#irreversibility-for-enrolled-subjects-normative).

**Replay across generations.** Each policy signature commits to subject,
generation, and authority. After Rotate, earlier generations fail even if
the same authority key is later rotated back in. Ordinary blockhash expiry
still applies within a generation.

**CPI escalation.** Enrolled subjects without a top-level policy signature
cannot be marked `is_signer` in CPI (`PrivilegeEscalation`). Enroll/Rotate
refuse CPI, so a program cannot silently rotate a user's key. PDAs cannot
enroll (off-curve).

**Durable nonces.** A pre-signed **legacy** nonce transaction for a subject
fails after enrollment. A pre-signed **policy** nonce transaction fails
after rotation (stale generation). A nonce account whose **authority** is
the subject remains usable by whoever currently holds policy signing
rights. Nonce must not advance on policy-check failure.

**Token-2022 permanent delegate / mint / freeze / close authorities /
ImmutableOwner.** Enrollment does **not** rewrite token accounts. If the
subject is mint authority, freeze authority, close authority, a Token-2022
permanent delegate, or the owner of a Token-2022 ATA (including
`ImmutableOwner`, which cannot be reassigned by a Shell Trap), the
**buyer** (current policy authority) exercises those rights as the original
address via `is_signer`. The seller's raw key MUST fail the pre-fee check,
so ImmutableOwner does **not** leave seller spend **once enrolled**.
Without this SIMD, a Token-2022 `ImmutableOwner` ATA at the shell remains
spendable by the retained seed — that is a today-path (Shell Trap) limit,
not a hole in this protocol. Permanent delegate **held by a third party**
is unchanged; asset cleanup before a sale remains an application concern.

**Stake and vote authorities.** Same as tokens: `Authorized.staker` /
`withdrawer` and vote-account authorities that are the subject stay in
place; only who can present `is_signer` for that pubkey changes. Validator
identities SHOULD NOT enroll until vote clients sign scheme `0x02`.

**Address lookup tables.** Required signers are always static keys; an ALT
cannot introduce a signer. The policy check still applies to v0
transactions (legacy treatment). An enrolled subject that appears only as a
non-signer, including through a lookup table, is not a required signer but
**is** CPI-restricted if on-curve.

**Fee payer behavior.** An enrolled subject MAY be the fee payer if the
transaction carries an accepted policy signature; fees are then paid from
the subject's lamports as today. A seller-signed fee payer after enrollment
fails **before** fees. There is no second fee path.

**DoS cost.** Anyone can produce a **statelessly** valid policy signature
with an arbitrary authority for any address. Such transactions fail at the
runtime check without paying fees. Block producers SHOULD filter them
against the working bank. No-op handling MUST still charge block capacity
so a flood of invalid policy descriptors cannot be free on packing. CU /
loaded-bytes charges for the implicit PDA load are TBD pending measurement
(see cost model). Enrollment spam is limited by rent on 83-byte rent-exempt
accounts paid by `payer`.

**Firedancer parity risk.** A divergence in whether a transaction is
accepted, rejected without fees, or charged fees **splits consensus**.
Firedancer must implement the same parse, verify-tile preimage, pack-tile
locks (normative), pre-fee check, native program, CPI restriction
(`PrivilegeEscalation` plus stack height 1), sticky enforcement after
Feature deactivation, and first-activation slot.
Differential fuzzing of the policy check and program is REQUIRED before
activation.

**Off-chain messages / SIWS.** This proposal only governs transactions. The
original key can still produce valid Ed25519 signatures over arbitrary
messages. Off-chain verifiers MUST read the policy account. A standard
off-chain message format for policy signatures is left to a separate
proposal.

**Loss of the authority key.** There is no recovery path. Losing the
authority key loses the subject permanently. That is inherent to
seller-bricking without an admin backdoor.

**Spoofing the policy account.** The runtime derives the policy address
itself and trusts only an account owned by the Signer Policy program. A
look-alike account elsewhere, or a System-owned account at the PDA, is
ignored.

**Close and assign of the subject.** The subject account itself MAY be
emptied or assigned to another program; that does not remove the policy,
which lives at a separate address and governs signing regardless of the
subject's owner.

## Drawbacks

- Every transaction pays for a policy check per required signer and an
  implicit policy-PDA lock derivation per account key, including
  transactions from unenrolled users (cost TBD; see measurement plan).
- Policy accounts are permanent state.
- The assumption that an address equals its signing key no longer holds for
  enrolled addresses; the ecosystem must update.
- The proposal depends on SIMD-0759, which is still an Idea and not
  implemented in Agave/Firedancer.
- No recovery if the authority seed is lost (intentional; no backdoor).
- After first activation, clients cannot roll back to pre-feature binaries
  if any policy account exists (consensus / sticky enforcement). Feature
  deactivation only stops new Enrolls; it is not an un-brick.

## Backwards Compatibility

Unenrolled addresses behave exactly as before. Enrolled addresses can no
longer sign legacy, v0, or v1 transactions. Software that assumes an
address's own key authorizes it must be updated. Older clients that do not
know scheme `0x02` cannot parse transactions that use it.

Legacy, v0, and v1 encodings are unchanged. Account addresses, program ABI,
and CPI `is_signer` semantics for unenrolled keys are unchanged.

## Conformance

Implementations will be checked with:

- Test vectors for the policy account layout, PDA derivation, and the
  policy signing preimage (domain || subject || generation LE || authority
  || message).
- SVM-level fixtures covering enrollment, rotation, rejection of legacy and
  stale-generation signatures (including rotate-back), durable nonces, and
  v0 transactions with lookup tables, with expected **zero fee** on reject.
- Wire encoding vectors for v2 transactions: round trips, the 4096-byte
  limit, unknown schemes, truncation, and trailing bytes, checked against
  both the decoder and the zero-copy parser.
- CPI tests showing that an enrolled subject cannot sign through CPI
  without an accepted top-level policy signature, and that Enroll/Rotate
  fail when `stack_height != 1` on every CPI path.
- Scheduler tests that a Rotate/Enroll write-locks the policy PDA against
  concurrent spends by the same subject (same-slot leftover seller tx
  ordered after Enroll MUST fail) **and** against concurrent
  transactions that merely reference the subject as a non-signer account
  key, including via an address lookup table (leader/replay must observe
  the same policy).
- Sticky-enforcement tests: after simulated Feature deactivation, an
  enrolled subject's legacy signature still fails pre-fee, scheme `0x02`
  still works, Enroll fails, Rotate still works.
- Sigverify tests that **parallel and serial** workers both accept/verify
  scheme `0x02` when it is a valid scheme.
- RPC/archival tests that version is 2 and typed signatures survive
  storage round-trip.
- A localnet ledger showing behaviour prior to activation, the feature
  activation, and the change in functionality after activation.
- Differential fuzzing between Agave and Firedancer on the policy check and
  the Signer Policy program.
