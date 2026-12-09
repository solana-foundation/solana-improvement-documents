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
[Vector](https://github.com/blueshift-gg/vector)). This allows users to hold
funds in post-quantum wallets: program derived addresses whose assets can only
be moved by a program upon verification of a post-quantum signature. However,
every transaction still requires an Ed25519 fee payer, and an attacker capable
of forging Ed25519 signatures can sign for any Ed25519 fee payer.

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

### Impact on post-quantum wallets

The assets held by a post-quantum wallet cannot be stolen this way, as the
attacker cannot produce its post-quantum signature. However, the wallet can
only be used through a transaction with an Ed25519 fee payer. An attacker can
drain or brick every fee payer the user funds as soon as it is funded,
including those of relayers acting on the user's behalf, as every relayer is
an Ed25519 fee payer too. Any lamports, rent or buffers that the wallet's
program directs to or places under the control of the fee payer are exposed to
theft or griefing.

The result is a denial of service: the user's assets are safe, but frozen. The
safety of post-quantum wallets is therefore bounded by the liveness of the
Ed25519 fee payers they depend upon.

### Scope

This proposal decouples Solana's account model from its signature scheme by
introducing typed signers: 32-byte addresses that commit to a signature scheme
and public key, and which are authorized directly by the transaction's
signature verification stage.

The goal of this proposal is simply to close the denial of service vector
against Ed25519 fee payers described above, by allowing transactions to be paid
for by post-quantum fee payers. It is not a
goal of this proposal to:

- Support every signature scheme. A small set of schemes practical with
  8,192-byte transactions is proposed, with others left to future proposals.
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
    with the 8,192-byte v1 transaction size limit.

[SIMD-0385]: https://github.com/solana-foundation/solana-improvement-documents/pull/385
[SIMD-0742]: https://github.com/solana-foundation/solana-improvement-documents/pull/742

## New Terminology

- **Signature scheme**: A signature algorithm with a fixed public key length
  and a fixed signature length, identified by a one-byte scheme identifier.
- **Typed signer**: An address derived from a signature scheme identifier, a
  bump and a public key, whose signing authority is granted by a valid
  signature under that scheme.
- **Typed signature**: An entry in the `Signatures` array of a v1 transaction
  that carries a scheme identifier alongside its signature and, for schemes
  other than Ed25519, the bump and public key of its signer.

## Detailed Design

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in [RFC
2119](https://www.ietf.org/rfc/rfc2119.txt) and [RFC
8174](https://www.ietf.org/rfc/rfc8174.txt).

### Signature schemes

Each signature scheme is assigned a one-byte identifier, a fixed public key
length `PK_LEN` and a fixed signature length `SIG_LEN`. Ed25519 public keys
are not carried inline, as an Ed25519 signer's address is its public key, so
its `PK_LEN` is zero.

| Scheme | Algorithm | `PK_LEN` | `SIG_LEN` |
| --- | --- | ---: | ---: |
| `0x00` | Ed25519 | 0 B | 64 B |
| `0x01` | ML-DSA-44 | 1,312 B | 2,420 B |

ML-DSA-44 signatures are verified with ML-DSA.Verify as specified in
[FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), with an empty context
string. Pre-hashed variants (HashML-DSA) are not supported.

Each scheme other than `0x00` is activated by its own feature gate. Additional
schemes MAY be introduced by future proposals. Stateful signature schemes,
such as Winternitz and XMSS, are out of scope and remain at the program level.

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

This ensures that:

- Addresses remain 32 bytes.
- The address commits to its signature scheme and public key.
- No corresponding Ed25519 private key exists.
- No program can authorize the address via `invoke_signed`, as a program can
  only sign for addresses derived from its own program ID, and the System
  Program does not sign for derived addresses.

Ed25519 signer addresses are not derived.

#### Why a bump is required

Solana's account model is stateless with respect to signing authority: an
account does not record which key, or which kind of key, controls it. Any
32-byte address is authorized solely by the presence of a valid signature for
it in the transaction.

Typed signers coexist with Ed25519 signers in the same address space. If a
derived typed signer address were a valid Ed25519 curve point, it would also be
a valid Ed25519 public key, and the runtime would have no way to differentiate
which scheme governs the account. An adversary capable of computing Ed25519
discrete logarithms, which is precisely the adversary post-quantum schemes
defend against, could recover an Ed25519 private key for that address and
sign for it with scheme `0x00`, bypassing the typed signer entirely.

Requiring the address to be off-curve guarantees that no Ed25519 private key
exists for it. As with program derived addresses, roughly half of all
derivations land on-curve, so a bump is iterated until an off-curve address is
found. The bump is carried inline in the typed signature so that validators
verify a single derivation rather than searching for one.

Signers SHOULD use the canonical bump, being the largest bump in `[0, 255]`
that yields an off-curve address, as returned by `find_program_address`.
Validators MUST accept any bump that yields an off-curve address matching the
signer's address and are not required to check canonicality.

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

Bit 5 of the `TransactionConfigMask` enables typed signatures. As with other
config bits, it is accompanied by a 4-byte `ConfigValue`. This value is
reserved and MUST be zero. If it is non-zero, the transaction fails
sanitization. As in SIMD-0385, the offset of the `Signatures` field is
determined by parsing the message.

When bit 5 is set, `Signatures` is an array with `num_required_signatures`
entries, each encoded as follows:

```rust
// scheme == 0x00
struct Ed25519Signature {
    scheme: u8,
    signature: [u8; 64],
}

// scheme != 0x00
struct TypedSignature {
    scheme: u8,
    bump: u8,
    public_key: [u8; PK_LEN],
    signature: [u8; SIG_LEN],
}
```

The scheme prefix determines both the layout and length of each entry. Ed25519
entries omit the bump and public key, as the signer's address is its public
key. When bit 5 is not set, `Signatures` is encoded as specified by SIMD-0385.

The transaction fails sanitization if:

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

Verification requires no account state. Each signature can be verified
independently and in parallel, by any party, at any time, against any fork.

Upon successful verification, typed signers are treated as ordinary signers by
the runtime. A typed signer MAY be the fee payer, a writable or readonly
signer, or occupy any other role an Ed25519 signer can.

### System Program and fee payment

No changes to the System Program are required. A typed signer address is an
ordinary system-owned account. It can receive lamports, pay fees, and be the
signer of any System Program instruction exactly as an Ed25519 address can.

### Cost model and fees

Typed signatures are charged identically to Ed25519 signatures, regardless of
scheme. Each typed signature counts as one signature for the purposes of the
per-signature transaction fee and the cost model's signature cost.

Charging the same amount as existing signatures avoids creating a disincentive
to migrate to post-quantum fee payers, and keeps the cost model as simple as
possible. Pricing signatures according to their scheme's verification cost may
be debated further in a follow-up proposal.

### Transaction identifiers

The first signature has historically served as a transaction's identifier.
Typed signatures may be large, and may be randomized, so a transaction can be
signed many times over with different signatures. Transactions with bit 5 set
are therefore identified by their message hash instead:

```text
message_hash = blake3("solana-tx-message-v1" || message)
```

where `message` is the portion of the transaction prior to the `Signatures`
field. This is the hash validators already use to deduplicate transactions in
the status cache, so it is unique among processed transactions and requires no
additional computation. Like a signature, it is encoded in base58 by RPC
methods.

RPC methods that accept or return transaction signatures, such as
`getSignatureStatuses`, `getTransaction`, `getSignaturesForAddress` and
`sendTransaction`, MUST accept and return the message hash for transactions
with bit 5 set. The identifiers of transactions without bit 5 set are
unchanged.

### Entry hashing

Each entry commits to its transactions through a Merkle tree whose leaves are
the signatures of every transaction in the entry. Signatures serve as compact
commitments to their transactions, as each verifies only against its exact
message. The resulting entry hashes are chained, and the final hash of each
block becomes its recent blockhash.

Typed signatures are large and may be randomized, so transactions with bit 5
set instead contribute a single leaf: their message hash, as defined above.
This commits the entry directly to the transaction's message and matches its
identifier. Transactions without bit 5 set continue to contribute one leaf per
signature, in order. As entry hashes determine blockhashes, this change is
part of consensus and is activated by this proposal's feature gate.

An entry therefore does not commit to the exact signatures of transactions
with bit 5 set. This does not weaken any guarantee relied upon today:

- Signatures are not visible to programs and do not affect execution, fees or
  the bank hash. Any valid set of signatures authorizes identical execution.
- Deduplication is keyed on the message hash, so a transaction cannot be
  executed twice with different signatures.
- Signature validity is attested by validators verifying every signature
  during replay before voting on the block ID, which commits to the full block
  contents including signatures. The entry hash does not, and never did,
  attest to signature validity.

Using message hashes as leaves for all transactions, and replacing the Merkle
tree with a simpler commitment, is left to a follow-up proposal.

### Transaction size

The size of each `Signatures` entry is:

| Scheme | 1 signer | 2 signers | 12 signers |
| --- | ---: | ---: | ---: |
| Ed25519 | 65 B | 130 B | 780 B |
| ML-DSA-44 | 3,734 B | 7,468 B | 44,808 B |

Under the current 4,096-byte v1 limit, a single ML-DSA-44 signer would leave
only approximately 360 bytes for the message. SIMD-0742 raises the limit to
8,192 bytes and is expected to activate before this proposal, at which point a
transaction with a single ML-DSA-44 fee payer leaves approximately 4.4 KB for
the message.

Other standardized post-quantum schemes consume most or all of an 8,192-byte
transaction, making them impractical:

| Algorithm | Public key | Signature | 1 signer | Remaining |
| --- | ---: | ---: | ---: | ---: |
| ML-DSA-65 | 1,952 B | 3,309 B | 5,263 B | ~2.9 KB |
| ML-DSA-87 | 2,592 B | 4,627 B | 7,221 B | ~970 B |
| SLH-DSA-128s | 32 B | 7,856 B | 7,890 B | ~300 B |
| SLH-DSA-128f | 32 B | 17,088 B | 17,122 B | None |

These schemes either leave little room for a useful message, particularly with
multiple signers, or do not fit at all, and are therefore not proposed
initially. They MAY be introduced by
future proposals alongside further transaction size increases.

## Alternatives Considered

### Typed signer accounts

An earlier design stored each typed signer's scheme and public key in an
immutable account created by the System Program, with only the scheme and
signature carried in the transaction. Sigverify would resolve the public key
from account state.

This makes signature verification state dependent. Signer metadata could
differ between forks, block producers could only safely resolve against a
finalized bank, and stateless relayers as well as remote and historical
signature verification would no longer be possible. Address lookup tables
deliberately exclude signers for the same reason. Carrying the public key
inline costs more bytes, but bandwidth becomes cheaper over time while state
dependence does not.

### Omitting the signer address from the wire format

Since the typed signer address is fully determined by the scheme, bump and
public key carried in the signature, it is redundant on the wire. A separate
wire format could omit the 32-byte address of each typed signer, with the
validator deriving it and reconstructing the full message before signature
verification, similar to how v0 transactions are expanded on the validator
into the message that is executed. The signed message would be unchanged.

This is deemed impractical. It splits the wire format from the signed message,
requiring every validator, relayer, RPC provider and parser to reconstruct the
message before it can be verified or inspected, for a saving of 32 bytes per
typed signer. The desire to save those bytes is a symptom of the need for much
larger transaction sizes, which is better addressed directly.

### A new transaction version

Typed signatures could be introduced as a new transaction version. However,
the change is confined to the encoding of the `Signatures` field, and the v1
`TransactionConfigMask` exists to extend the format without a new version.
Senders that do not use typed signatures are unaffected.

### FN-DSA (Falcon)

FN-DSA-512, standardized from Falcon-512, has a 897-byte public key and a
666-byte signature, so a typed signature would take 1,565 bytes compared with
3,734 bytes for ML-DSA-44. This leaves approximately 6.6 KB for the message in
an 8,192-byte transaction, rather than 4.4 KB.

FN-DSA is excluded for now because its standardization as FIPS 206 is not yet
final, and its encoding and parameters may still change. It MAY be introduced
as an additional scheme by a future proposal once the standard is stable.

### Stateful hash-based signatures

Stateful hash-based schemes, such as XMSS and LMS as specified in NIST SP
800-208, are small enough to carry inline. XMSS-SHA2_10_256, for example, has
a 64-byte public key and a 2,500-byte signature, and its security rests only on
the hash function.

However, each one-time key may only ever sign a single message, so the signer
must track which keys have been used. Reusing one, for example by restoring a
backup, signing from two devices, or re-signing a transaction that failed to
land, can allow signatures to be forged. Fee payers sign frequently, often from
several devices and relayers, making them a poor fit for stateful schemes.

Stateful schemes are better suited to program derived address wallets, where
the program can record which one-time keys have been used on-chain and reject
reuse, and so remain at the program level. Such wallets currently roll back
their key rotation whenever an action they authorize fails, leaving a
broadcast signature for a key that remains in use. They are expected to become
practical once recoverable CPI (`try_invoke_signed_v2`, see
[discussion #755]) allows the key rotation to be committed even if the action
fails.

[discussion #755]: https://github.com/solana-foundation/solana-improvement-documents/discussions/755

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
the signature verification and address derivation of each active scheme, and
the entry hashing rule for transactions with bit 5 set. RPC providers and
indexers must support message hash identifiers for transactions with bit 5
set.

## Security Considerations

The security of a typed signer depends on that of its signature scheme and
address derivation. Since the address commits to the scheme identifier, a
public key valid under one scheme cannot be used to authorize an address
derived for another.

The public key and bump are not part of the signed message, but are bound to
the signed message through the signer's address. Substituting either produces
a different address, which fails verification.

Each public key may derive more than one valid address through non-canonical
bumps. Since every such address is controlled by the same key, this does not
weaken security, but wallets SHOULD use the canonical bump to avoid funds being
split across addresses.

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
