---
simd: '0759'
title: Typed Transaction Signers
authors:
  - Dean Little (Blueshift)
  - Andrew Fitzgerald (Anza)
category: Standard
type: Core
status: Idea
created: 2026-12-08
feature: (fill in with feature key and github tracking issues once accepted)
extends: SIMD-0385
---

## Summary

Introduce a v2 transaction format with typed signatures, enabling transaction
signing with signature schemes other than Ed25519, with ML-DSA-44 as the first
additional signature scheme. For schemes other than Ed25519, a typed signer's
address is derived from its scheme, public key and bump, which are carried
inline with its signature, so signature verification remains stateless, and
the message format and program ABI are unchanged.

## Motivation

Solana transactions are currently tightly coupled to the security and liveness
of Ed25519. While PDA wallets with alternative signature schemes, including
several post-quantum ones (see
[Vector](https://github.com/blueshift-gg/vector)), are already viable today,
the transactions that access them still fully depend upon an Ed25519 fee payer
for liveness.

### Attacks against Ed25519 fee payers

An attacker able to forge a fee payer's signature has every privilege the
fee payer's owner has, including the ability to:

- **Drain** the fee payer by transferring its lamports to an address of their
  choosing.
- **Brick** the fee payer by using the System Program to assign it to another
  owner or allocate data to it. The account is then no longer a valid fee
  payer and its lamports can no longer be moved by the System Program.
- **Grief** accounts or buffers created or controlled by the fee payer.
  Post-quantum signatures and proofs are frequently staged in buffer accounts
  across multiple transactions. Where a buffer's authority or rent recipient is
  an Ed25519 key, the attacker can overwrite it, close it and claim its rent,
  or front-run its use.

Such attacks cannot steal a post-quantum wallet's assets, but can prevent its
owner from accessing them. The result is a liveness failure: post-quantum PDA
wallets are only as live as the fee payers they depend upon.

### Scope

This proposal decouples transaction signing from Ed25519 by introducing typed
signers: 32-byte addresses that commit to a signature scheme and public key,
are authorized directly by signature verification, and can pay fees. It is not
a goal of this proposal to:

- Support every signature scheme. ML-DSA-44 is proposed as the standardized
  post-quantum scheme most practical within current and projected transaction
  size limits, with others left to future proposals (see
  [Other signature schemes](#other-signature-schemes)).
- Support the composition of signature schemes, such as hybrid or multi-scheme
  signatures. Composability is already available at the program level, either
  within a signed message or through multisig wallets.
- Migrate existing Ed25519 accounts to post-quantum schemes. Users opt in by
  moving funds to typed signer addresses, and the migration of accounts whose
  keys are already compromised is left to future proposals.

## New Terminology

- **Signature scheme**: A signature algorithm with a fixed public key length
  and a fixed signature length, identified by a one-byte scheme identifier.
- **Typed signer**: A signer of a v2 transaction under a given signature
  scheme, whose signing authority is granted by a valid signature under that
  scheme. An Ed25519 typed signer's address is its public key, while that of
  any other scheme is derived from its scheme identifier, a bump and its public
  key.
- **Typed signature**: An element of the `TypedSignatures` array of a v2
  transaction, carrying a scheme identifier alongside its signature and, for
  schemes other than Ed25519, the bump and public key of its signer.

## Detailed Design

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in [RFC
2119](https://www.ietf.org/rfc/rfc2119.txt) and [RFC
8174](https://www.ietf.org/rfc/rfc8174.txt).

### Signature schemes

Each signature scheme has a one-byte identifier and fixed inline bump, public
key and signature lengths:

| Scheme | Algorithm | `BUMP_LEN` | `PK_LEN` | `SIG_LEN` |
| --- | --- | ---: | ---: | ---: |
| `0x00` | Ed25519 | 0 B | 0 B | 64 B |
| `0x01` | ML-DSA-44 | 1 B | 1,312 B | 2,420 B |

Ed25519 carries no bump or public key, as an Ed25519 signer's address is its
public key. ML-DSA-44 signatures are produced with ML-DSA.Sign and verified
with ML-DSA.Verify as specified in
[FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), with the typed signer
address as the context string (see [Signing context](#signing-context)).
Pre-hashed variants (HashML-DSA) are not supported.

This proposal's feature gate enables v2 transactions with schemes `0x00` and
`0x01`. Additional schemes MAY be introduced by future proposals, each
activated by its own feature gate.

### Typed signer addresses

For schemes other than Ed25519, the address of a typed signer is the program
derived address of the System Program with the seeds `"typed-signer"`,
`scheme`, `sha256(public_key)` and `bump`:

```text
address = sha256(
    "typed-signer" ||
    scheme ||
    sha256(public_key) ||
    bump ||
    SYSTEM_PROGRAM_ID ||
    "ProgramDerivedAddress"
)
```

where `||` denotes byte concatenation and `SYSTEM_PROGRAM_ID` is the 32-byte
System Program address. The public key is hashed so the seed fits within the
32-byte seed length limit of program derived addresses.

`address` MUST be off-curve, as determined by the same check that
`create_program_address` uses to reject derived addresses: `address` is
on-curve if and only if it decompresses successfully as a compressed Edwards-Y
point. If the derived address is on-curve, signature verification MUST fail.

The address is 32 bytes and commits to its scheme and public key. No program
can sign for it via `invoke_signed`, as a program can only sign for addresses
derived from its own program ID; the System Program does not currently sign
for derived addresses, and should a signature scheme ever be compromised,
enabling it to do so would provide a convenient path to asset recovery.

#### Why the address must be off-curve

An account does not record which key or scheme controls it; any address is
authorized solely by a valid signature in the transaction. If a typed signer
address were also a valid Ed25519 curve point, its authorization could be
overloaded by Ed25519. Although no one is expected to know its discrete
logarithm barring a break in Ed25519, as a matter of cryptographic hygiene
typed signer addresses are kept off-curve, so that each address has exactly
one means of authorization and its security rests solely upon its own scheme
and the preimage and collision resistance of SHA-256.

Signers SHOULD use the canonical bump, being the largest bump in `[0, 255]`
that yields an off-curve address, as returned by `find_program_address`, so
that funds are not split across addresses. Validators MUST accept any bump
that yields an off-curve address matching the signer's address and are not
required to check canonicality.

#### Signing context

Typed signatures MUST be produced and verified with the 32-byte typed signer
address as the signing context. For ML-DSA-44, this is the context string
`ctx` of ML-DSA.Sign and ML-DSA.Verify (Algorithms 2 and 3 of FIPS 204):

```text
signature = ML-DSA.Sign(private_key, message, ctx = address)
valid     = ML-DSA.Verify(public_key, message, signature, ctx = address)
```

A single public key derives a distinct address for every bump that yields an
off-curve address. Using the address as the context delineates between these
uses of the same key, so a signature produced for one address is never valid
for another address derived from the same public key with a different bump. It
also separates Solana transaction signatures from any other use of the same
key.

#### Key derivation

Wallets SHOULD derive ML-DSA-44 keys from a 32-byte secret seed as follows:

```text
xi = sha256("solana-ml-dsa-44-key-derive-v1" || seed)
(public_key, private_key) = ML-DSA.KeyGen_internal(xi)
```

where `ML-DSA.KeyGen_internal` is Algorithm 6 of FIPS 204. A common
derivation lets a seed be restored to the same address in any wallet, and
makes every step from seed to address a fixed, deterministic function, so the
owner of an address could prove knowledge of its seed should ML-DSA-44 ever be
broken. Validators cannot enforce this derivation, as a public key reveals
nothing about how it was generated.

### Transaction format

The v2 transaction format is identical to the v1 format, as specified by
SIMD-0385, except that its `VersionByte` is `130` and its `Signatures` field is
replaced by `TypedSignatures`. Every other field is encoded and sanitized as in
v1. `TypedSignatures` holds `num_required_signatures` typed signatures, each
encoded as follows:

```text
typed_signature = scheme       (1 byte)
               || bump         (BUMP_LEN bytes)
               || public_key   (PK_LEN bytes)
               || signature    (SIG_LEN bytes)
```

The scheme prefix determines the length of each typed signature, so an Ed25519
typed signature is `scheme || signature`. As with `Signatures` in v1, the
offset of the `TypedSignatures` field is determined by parsing the message.

A v2 transaction has the same maximum size as a v1 transaction (see
[Transaction size](#transaction-size)). A v2 transaction fails sanitization
if:

- Any typed signature's `scheme` is unknown or not active.
- The typed signatures do not end exactly at the end of the transaction.

### Signature verification

Every signature signs the message, being the portion of the transaction prior
to the `TypedSignatures` field, as in SIMD-0385. For each
`TypedSignatures[i]`, sigverify reads the scheme prefix and:

- For scheme `0x00`, verifies the Ed25519 signature using `Addresses[i]` as the
  public key, unchanged from SIMD-0385.
- For any other scheme:
  1. Derives the typed signer address from `scheme`, `bump` and `public_key`.
     If the address is on-curve or not equal to `Addresses[i]`, signature
     verification MUST fail.
  2. Verifies `signature` over the message using `public_key` under `scheme`,
     with `Addresses[i]` as the signing context.

Verification requires no account state, so each signature can be verified
independently and in parallel, by any party, at any time, against any fork.

Once verified, typed signers are ordinary signers. A validator MUST allow a
typed signer to be the fee payer, a writable or readonly signer, or to occupy
any other role an Ed25519 signer can. Typed signer addresses are ordinary
system-owned accounts, so no changes to the System Program are required.

### Entry hashing

Entries commit to their transactions through a Merkle tree whose leaves are
transaction signatures. For v2 transactions, each typed signature contributes
only its `signature` field as a leaf, analogous to the 64-byte signature of an
Ed25519 signer today. Its `scheme`, `bump` and `public_key` are not hashed.

### Cost model and fees

Each typed signature counts as one signature for the per-signature
transaction fee and the cost model's signature cost, regardless of scheme.
As ML-DSA-44 verification is typically faster than Ed25519 verification, the
existing signature cost already covers its compute. This does not account for
the bandwidth costs of larger signatures and public keys; however, bandwidth is
a function of transaction size as a whole, not its signature scheme, so this
is deemed orthogonal and left to a separate future proposal.

### Transaction size

An Ed25519 typed signature takes 65 bytes, one more than in v1, and an
ML-DSA-44 typed signature takes 3,734 bytes. A v2 transaction with a single
ML-DSA-44 fee payer therefore leaves approximately 360 bytes for the message
under the current 4,096-byte limit, and approximately 4.4 KB under the
8,192-byte limit proposed by SIMD-0742. This proposal does not depend on
SIMD-0742, but is significantly more useful with it.

## Alternatives Considered

### Other signature schemes

Other standardized post-quantum schemes either have unstable specifications,
leave little room for a message, or are stateful:

| Algorithm | Public key | Signature | Left for message (8,192 B) |
| --- | ---: | ---: | ---: |
| FN-DSA-512 | 897 B | 666 B | ~6.6 KB |
| ML-DSA-65 | 1,952 B | 3,309 B | ~2.9 KB |
| ML-DSA-87 | 2,592 B | 4,627 B | ~970 B |
| SLH-DSA-128s | 32 B | 7,856 B | ~300 B |
| SLH-DSA-128f | 32 B | 17,088 B | None |
| XMSS-SHA2_10_256 | 64 B | 2,500 B | ~5.6 KB |

FN-DSA-512, derived from Falcon-512, would leave the most room, but is not yet
standardized, as FIPS 206 is not final, making it risky to enshrine in the
protocol.

Stateful hash-based schemes, such as XMSS and LMS, are small, but each key can
only produce a limited number of signatures. Once a signer has expended all of
its key's leaves, it must move to new keys, which requires onchain state that
records which keys are currently usable and can be updated. This would make
signature verification state dependent (see
[Typed signer accounts](#typed-signer-accounts)). As such, stateless schemes
are simpler to implement today. Stateful schemes MAY be revisited in a
future proposal.

### Typed signer accounts

An earlier design stored each typed signer's scheme and public key in an
immutable account created by the System Program, with only the scheme and
signature carried in the transaction. This makes signature verification state
dependent: signer metadata could differ between forks, block producers could
only safely resolve against a finalized bank, and stateless relayers as well as
remote and historical signature verification would no longer be possible.

### Omitting the signer address from the wire format

The typed signer address is determined by the scheme, bump and public key, so
a separate wire format could omit it, with validators reconstructing the full
message before signature verification, much as v0 transactions are expanded.
This splits the wire format from the signed message, requiring every
validator, relayer, RPC provider and parser to reconstruct the message before
it can be verified or inspected, to save 32 bytes per typed signer.

### Elligator 2 address derivation

Typed signer addresses could be derived without a bump. Elligator 2 computes
two candidate points from a field element, exactly one of which lies on
Curve25519. The other lies on its quadratic twist, which is exactly the set of
encodings that fail Ed25519 decompression. Selecting the twist candidate:

```text
address = Elligator2'(sha256("typed-signer" || scheme || public_key))
```

yields an address that is always off-curve, removing the bump and the search
for it. Verification costs about the same as for a program derived address, as
both reduce to a single field exponentiation, but loses 1 to 2 bits of
collision and preimage resistance compared with program derived addresses.

Program derived addresses are used instead because they already exist.
`create_program_address` and `find_program_address` are available in every
SDK, and to programs through existing syscalls, so wallets and programs can
derive typed signer addresses without new primitives. The twist branch of
Elligator 2 is not a standardized construction, and would require its own
specification and review. Reusing program derived addresses costs a one-byte
bump, and an average of two derivations when an address is first found.

### A v1 configuration bit

Typed signatures could instead be enabled by a bit of the v1
`TransactionConfigMask`. However, configuration bits request optional behaviour,
while typed signatures change the encoding of the `Signatures` field. A parser
unaware of the bit would misread every signature, and transactions with and
without the bit would need separate rules wherever signatures are parsed. A new
version makes the encoding explicit, so a parser either supports v2 or rejects
it, and v1 is unchanged.

### Signature verification precompiles

Precompiles cannot confer top-level signer privileges or authorize fee
payment, and since they are part of the message they sign, they introduce
signature digest recursion.

## Impact

Users can hold funds in, and pay fees from, accounts that are not vulnerable to
Ed25519-specific attacks.

Wallets, SDKs and transaction parsers must support the v2 format to construct
and parse transactions with typed signatures. Validators must implement the
signature verification and address derivation of each active scheme. RPC
providers and indexers should no longer assume that a transaction's first
signature is a 64-byte Ed25519 signature, or that it uniquely identifies the
transaction.

## Security Considerations

The security of a typed signer depends on that of its signature scheme and
address derivation. Since the address commits to the scheme identifier, a
public key valid under one scheme cannot be used to authorize an address
derived for another.

The public key and bump are not part of the signed message, but are bound to
it through the signer's address. Substituting either produces a different
address, which fails verification. A public key may derive more than one valid
address through non-canonical bumps, but as each is controlled by the same
key, this does not weaken security.

## Drawbacks

Post-quantum signatures and public keys are significantly larger than Ed25519
signatures, increasing bandwidth and storage costs per transaction without
being charged more (see [Cost model and fees](#cost-model-and-fees)).

## Backwards Compatibility

Legacy, v0 and v1 transactions remain unchanged, including their encoding and
size limits. Ed25519 signers remain usable in legacy, v0 and v1 transactions,
as well as in v2 transactions through scheme `0x00`, while signers of other
schemes can only sign v2 transactions. Account addresses, account locking,
program derived addresses, CPI and the program ABI remain unchanged. Programs
relying on standard signer privileges require no modifications.
