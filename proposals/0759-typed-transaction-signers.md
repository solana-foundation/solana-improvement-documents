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

Extend the v1 transaction format with typed signatures, allowing transaction
signers, including the fee payer, to authorize a transaction with signature
schemes other than Ed25519, such as post-quantum signature schemes. Each typed
signature carries its scheme identifier, a bump, the signer's public key and
the signature inline. The signer's 32-byte address is derived from these
values, so signature verification remains stateless and Solana's message
structure, address format and program ABI are unchanged.

## Motivation

Solana programs can already verify post-quantum signatures efficiently (see
[Vector](https://github.com/blueshift-gg/vector)), so users can hold funds in
post-quantum wallets: program derived addresses whose assets can only be moved
upon verification of a post-quantum signature. However, every transaction
still requires an Ed25519 fee payer.

### Attacks against Ed25519 fee payers

An attacker able to forge a fee payer's signature has every privilege the
fee payer's owner has, and can:

- **Drain** the fee payer by transferring its lamports to an address of their
  choosing.
- **Brick** the fee payer by using the System Program to assign it to another
  owner or allocate data to it. The account is then no longer a valid fee
  payer and its lamports can no longer be moved by the System Program.
- **Grief buffers** created or controlled by the fee payer. Post-quantum
  signatures and proofs are frequently staged in buffer accounts across
  multiple transactions. Where a buffer's authority or rent recipient is an
  Ed25519 key, the attacker can overwrite it, close it and claim its rent, or
  front-run its use.

A post-quantum wallet's assets cannot be stolen this way, but the wallet can
only be used through transactions with an Ed25519 fee payer, including those
of relayers acting on the user's behalf. An attacker can drain or brick every
such fee payer as soon as it is funded, and steal or grief any lamports, rent
or buffers the wallet directs to it. The user's assets are safe, but frozen:
post-quantum wallets are only as live as the Ed25519 fee payers they depend
upon.

### Scope

This proposal closes this denial of service by introducing typed signers:
32-byte addresses that commit to a signature scheme and public key, are
authorized directly by signature verification, and can pay fees. It is not a
goal of this proposal to:

- Support every signature scheme. ML-DSA-44 is proposed as the standardized
  post-quantum scheme most practical within 8,192-byte transactions, with
  others left to future proposals (see
  [Other signature schemes](#other-signature-schemes)).
- Support the composition of signature schemes, such as hybrid or multi-scheme
  signatures. Composability is already available at the program level, either
  within a signed message or through multisig wallets.
- Migrate existing Ed25519 accounts to post-quantum schemes. Users opt in by
  moving funds to typed signer addresses, and the migration of accounts whose
  keys are already compromised is left to future proposals.

## Dependencies

This proposal depends on the following proposals:

- **[SIMD-0385]: Transaction V1 Format**

    Typed signatures are enabled through the v1 `TransactionConfigMask`.

- **[SIMD-0742]: Increase TxV1 Size Limit to 8192 Bytes**

    Post-quantum public keys and signatures are only practical to carry inline
    with the 8,192-byte v1 transaction size limit, which MUST be active before
    this proposal is activated.

[SIMD-0385]: https://github.com/solana-foundation/solana-improvement-documents/pull/385
[SIMD-0742]: https://github.com/solana-foundation/solana-improvement-documents/pull/742

## New Terminology

- **Signature scheme**: A signature algorithm with a fixed public key length
  and a fixed signature length, identified by a one-byte scheme identifier.
- **Typed signer**: An address derived from a signature scheme identifier, a
  bump and a public key, whose signing authority is granted by a valid
  signature under that scheme.
- **Typed signature**: An entry in the `Signatures` array of a v1 transaction
  with bit 5 set, carrying a scheme identifier alongside its signature and,
  for schemes other than Ed25519, the bump and public key of its signer.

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
public key. ML-DSA-44 signatures are verified with ML-DSA.Verify as
specified in [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), with an
empty context string. Pre-hashed variants (HashML-DSA) are not supported.

This proposal's feature gate enables bit 5 with schemes `0x00` and `0x01`.
Additional schemes MAY be introduced by future proposals, each activated by
its own feature gate.

### Typed signer addresses

For schemes other than Ed25519, the address of a typed signer is:

```rust
create_program_address(
    &[b"typed-signer", &[scheme], &sha256(public_key), &[bump]],
    &system_program::ID,
)
```

That is, `sha256("typed-signer" || scheme || sha256(public_key) || bump ||
system_program::ID || "ProgramDerivedAddress")`, which MUST NOT be a valid
Ed25519 curve point. The public key is hashed so the seed fits within the
32-byte seed length limit.

The address is 32 bytes and commits to its scheme and public key. No program
can sign for it via `invoke_signed`, as a program can only sign for addresses
derived from its own program ID, and the System Program does not sign for
derived addresses.

#### Why the address must be off-curve

An account does not record which key, or which kind of key, controls it. Any
address is authorized solely by a valid signature for it in the transaction.
If a typed signer address were a valid Ed25519 curve point, it would also be a
valid Ed25519 public key. An adversary able to compute Ed25519 discrete
logarithms, precisely the adversary post-quantum schemes defend against, could
then recover its Ed25519 private key and sign for it with scheme `0x00`,
bypassing the typed signer entirely. An off-curve address has no Ed25519
private key.

As with program derived addresses, roughly half of all derivations land
on-curve, so a bump is iterated until an off-curve address is found. The bump
is carried inline so that validators verify a single derivation rather than
searching for one.

Signers SHOULD use the canonical bump, being the largest bump in `[0, 255]`
that yields an off-curve address, as returned by `find_program_address`, so
that funds are not split across addresses. Validators MUST accept any bump
that yields an off-curve address matching the signer's address and are not
required to check canonicality.

#### Key derivation

Wallets SHOULD derive ML-DSA-44 keys from a 32-byte secret seed as follows:

```text
xi = sha256("solana-ml-dsa-44-key-derive-v1" || seed)
(public_key, private_key) = ML-DSA.KeyGen_internal(xi)
```

where `ML-DSA.KeyGen_internal` is Algorithm 6 of FIPS 204. Every step from
seed to address is then a fixed, deterministic function, so should ML-DSA-44
ever be broken, the owner of an address can prove knowledge of the seed
behind it, for example with a STARK, without revealing the seed. This
derivation is not enforced by validators.

### Transaction format

Bit 5 of the `TransactionConfigMask` enables typed signatures. Its 4-byte
`ConfigValue` is reserved and MUST be zero. When bit 5 is set, `Signatures`
holds `num_required_signatures` entries, each encoded as follows:

```rust
struct TypedSignature {
    scheme: u8,
    bump: [u8; BUMP_LEN],
    public_key: [u8; PK_LEN],
    signature: [u8; SIG_LEN],
}
```

The scheme prefix determines the length of each entry, so an Ed25519 entry is
`scheme || signature` and its bump is treated as zero. As in
SIMD-0385, the offset of the `Signatures` field is determined by parsing the
message. When bit 5 is not set, `Signatures` is encoded as specified by
SIMD-0385.

The transaction fails sanitization if:

- Bit 5 is set and its `ConfigValue` is non-zero.
- Any entry's scheme is unknown or not active.
- The entries do not end exactly at the end of the transaction.

### Signature verification

Every signature signs the message, being the portion of the transaction prior
to the `Signatures` field, as in SIMD-0385. For each `Signatures[i]`, sigverify
reads the scheme prefix and:

- For scheme `0x00`, verifies the Ed25519 signature using `Addresses[i]` as the
  public key, unchanged from SIMD-0385.
- For any other scheme:
  1. Derives the typed signer address from `scheme`, `bump` and `public_key`,
     and checks that it is off-curve and equal to `Addresses[i]`.
  2. Verifies `signature` over the message using `public_key` under `scheme`.

Verification requires no account state, so each signature can be verified
independently and in parallel, by any party, at any time, against any fork.

Once verified, typed signers are ordinary signers. A typed signer MAY be the
fee payer, a writable or readonly signer, or occupy any other role an Ed25519
signer can. Typed signer addresses are ordinary system-owned accounts, so no
changes to the System Program are required.

### Cost model and fees

Each typed signature counts as one signature for the per-signature
transaction fee and the cost model's signature cost, regardless of scheme.
This avoids a disincentive to migrate to post-quantum fee payers and keeps the
cost model simple. Pricing signatures by their scheme's verification cost is
left to a follow-up proposal.

### Transaction identifiers

A transaction has historically been identified by its first signature. As a
transaction may be validly signed many times over, particularly with
randomized schemes such as ML-DSA, transactions with bit 5 set are instead
identified by their message hash:

```text
message_hash = blake3("solana-tx-message-v1" || message)
```

This is the hash validators already use to deduplicate transactions, so it is
unique among processed transactions and requires no additional computation.

RPC methods that accept or return transaction signatures, such as
`getSignatureStatuses`, `getTransaction`, `getSignaturesForAddress` and
`sendTransaction`, MUST accept and return the base58-encoded message hash for
transactions with bit 5 set. The identifiers of other transactions are
unchanged.

### Entry hashing

Each entry commits to its transactions with a Merkle tree over the signatures
of every transaction in the entry. Entry hashes are chained, and the final
hash of each block becomes its recent blockhash, so entry hashing is part of
consensus.

Typed signatures are committed in the same way, with one leaf per entry of
`Signatures`, in transaction order and then signature order:

```text
leaves = []
for tx in entry.transactions:
    for signature in tx.signatures:
        if signature.scheme == 0x00:
            leaves.append(signature.signature)    // 64 bytes
        else:
            leaves.append(signature.scheme || signature.bump ||
                          signature.public_key || signature.signature)
```

Ed25519 leaves omit the scheme prefix, so the leaves of a transaction with only
Ed25519 signers are the same whether or not bit 5 is set. Other leaves include
it, so that leaves of different schemes cannot be confused. The Merkle tree is
computed from `leaves` as today:

```text
level = [sha256(0x00 || leaf) for leaf in leaves]
while len(level) > 1:
    level = [sha256(0x01 || level[2i] || level[2i + 1]) for each pair,
             pairing a final unpaired node with itself]
root = level[0]
```

`root` is mixed into the entry hash as today, which with the `num_hashes` of 1
required by Alpenglow is `sha256(previous_entry_hash || root)`.

### Transaction size

An Ed25519 typed signature takes 65 bytes, one more than without bit 5, and an
ML-DSA-44 typed signature takes 3,734 bytes. A transaction with a single
ML-DSA-44 fee payer therefore leaves approximately 4.4 KB for the message
within the 8,192-byte limit of SIMD-0742, compared with approximately 360
bytes under the current 4,096-byte limit.

## Alternatives Considered

### Other signature schemes

Other standardized post-quantum schemes either have unstable specifications or
leave little room for a message:

| Algorithm | Public key | Signature | Left for message |
| --- | ---: | ---: | ---: |
| FN-DSA-512 | 897 B | 666 B | ~6.6 KB |
| ML-DSA-65 | 1,952 B | 3,309 B | ~2.9 KB |
| ML-DSA-87 | 2,592 B | 4,627 B | ~970 B |
| SLH-DSA-128s | 32 B | 7,856 B | ~300 B |
| SLH-DSA-128f | 32 B | 17,088 B | None |
| XMSS-SHA2_10_256 | 64 B | 2,500 B | ~5.6 KB |

FN-DSA-512, standardized from Falcon-512, would leave the most room, but its
standardization as FIPS 206 is not yet final, and its encoding and parameters
may still change. The larger ML-DSA and SLH-DSA parameter sets leave little
room for a message, particularly with multiple signers, or do not fit at all.
These MAY be introduced by future proposals, once FIPS 206 is final or
alongside further transaction size increases.

Stateful hash-based schemes, such as XMSS and LMS as specified in NIST SP
800-208, are small and rely only on the hash function, but each one-time key
may only ever sign a single message. Reusing one, for example by restoring a
backup, signing from two devices, or re-signing a transaction that failed to
land, can allow signatures to be forged. Fee payers sign frequently, often
from several devices and relayers, making them a poor fit.

Stateful schemes are better suited to program derived address wallets, where
the program records which one-time keys have been used on-chain. Such wallets
currently roll back their key rotation whenever an action they authorize
fails, leaving a broadcast signature for a key that remains in use. Recoverable
CPI (`try_invoke_signed_v2`, see [discussion #755]) would allow the key
rotation to be committed even if the action fails.

[discussion #755]: https://github.com/solana-foundation/solana-improvement-documents/discussions/755

### Typed signer accounts

An earlier design stored each typed signer's scheme and public key in an
immutable account created by the System Program, with only the scheme and
signature carried in the transaction. This makes signature verification state
dependent: signer metadata could differ between forks, block producers could
only safely resolve against a finalized bank, and stateless relayers as well as
remote and historical signature verification would no longer be possible.
Address lookup tables deliberately exclude signers for the same reason.
Carrying the public key inline costs more bytes, but bandwidth becomes cheaper
over time while state dependence does not.

### Omitting the signer address from the wire format

The typed signer address is determined by the scheme, bump and public key, so
a separate wire format could omit it, with validators reconstructing the full
message before signature verification, much as v0 transactions are expanded.
This splits the wire format from the signed message, requiring every
validator, relayer, RPC provider and parser to reconstruct the message before
it can be verified or inspected, to save 32 bytes per typed signer. Larger
transaction sizes address the same need directly.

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
both reduce to a single field exponentiation. The map is 4-to-1, as `r`, `-r`
and `±1/(2r)` yield the same point, losing 1 to 2 bits of collision and
preimage resistance compared with program derived addresses.

Program derived addresses are used instead because they already exist.
`create_program_address` and `find_program_address` are available in every
SDK, and to programs through existing syscalls, so wallets and programs can
derive typed signer addresses without new primitives. The twist branch of
Elligator 2 is not a standardized construction, and would require its own
specification and review. Reusing program derived addresses costs a one-byte
bump, and an average of two derivations when an address is first found.

### A new transaction version

Typed signatures could be introduced as a new transaction version. However,
the change is confined to the encoding of the `Signatures` field, and the v1
`TransactionConfigMask` exists to extend the format without a new version.

### Message hash entry leaves

Transactions with bit 5 set could instead contribute their message hash as a
single entry leaf, matching their identifier. This would be safe, as
signatures do not affect execution and their validity is attested by
validators during replay, but introduces a new kind of leaf. Signature leaves
were originally intended for light client inclusion proofs, which are no
longer used, so committing typed signatures as signatures are committed today
is the smaller change. Using message hashes as leaves for all transactions,
and replacing the Merkle tree with a simpler commitment, is left to a
follow-up proposal.

### Signature verification precompiles

Precompiles cannot confer top-level signer privileges or authorize fee
payment, and since they are part of the message they sign, they introduce
signature digest recursion.

## Impact

Users can hold funds in, and pay fees from, accounts that are not vulnerable to
Ed25519 forgery. Programs require no changes, as typed signers are presented to
programs as ordinary signers.

Wallets, SDKs and transaction parsers must support the typed signature encoding
to construct and parse transactions with bit 5 set. Validators must implement
the signature verification, address derivation and entry hashing of each
active scheme. RPC providers and indexers must support message hash
identifiers for transactions with bit 5 set.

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

Typed signers do not protect existing Ed25519 accounts. Users must migrate
funds to typed signer addresses to benefit from them.

## Drawbacks

Post-quantum signatures and public keys are significantly larger than Ed25519
signatures, increasing bandwidth and storage costs per transaction.
Post-quantum signature verification may also be more expensive than Ed25519
verification, while being charged the same.

## Backwards Compatibility

Legacy, v0 and v1 transactions without bit 5 set remain unchanged, including
their encoding, identifiers and contribution to entry hashes. Account
addresses, account locking, program derived addresses, CPI and the program ABI
remain unchanged. Programs relying on standard signer privileges require no
modifications.
