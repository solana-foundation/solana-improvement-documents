---
simd: "0761"
title: Poseidon Syscall for BLS12-381 Scalar Field
authors:
  - Marcelo Feitoza (Cloak)
category: Standard
type: Core
status: Draft
created: 2026-12-08
feature:
---

## Summary

Add one parameter set, `Bls12381X5`, to the existing `sol_poseidon` syscall:
Poseidon with the x^5 S-box over the scalar field of BLS12-381, for 1 to 12
inputs. A program selects it with `parameters = 1`. A new feature gate
controls it. The syscall signature and the existing set, `Bn254X5`, do not
change.

## Motivation

Since [SIMD-0388] a program can verify a zero-knowledge proof over BLS12-381
with syscalls. That proposal left one piece out: "Poseidon hash support is
outside the scope of this SIMD."

Programs that keep a Merkle tree need that piece. Several private payment pools
hash their tree on chain with `Bn254X5` today, and the author's team runs one.
If they move to BLS12-381, they have no hash to move to. The Solana
Foundation's [migration examples] say the same: "there is no Poseidon syscall
for the BLS12-381 scalar field". Their hash in program code is not optimized.
It costs about 1.24 million compute units, and "a Merkle path costs that much
per level".

The hash has to match the proof. A proof shows that a leaf is in the tree, so
the circuit computes the tree hash. A program that adds new leaves by itself
has to compute the same hash on chain. (A proof can do that work instead. See
"Alternatives Considered".) A hash is cheap in a BLS12-381 circuit when it is
built from arithmetic modulo the scalar prime of that curve. The only hash
syscall of that kind is `sol_poseidon`, and it works modulo the scalar prime
of BN254.

Today such a program has to compute the hash in its own code. That does not
fit in one transaction:

| Check one proof, add two leaves   | Transactions | Compute units |
|-----------------------------------|--------------|---------------|
| BN254, hash by syscall (today)    | 1            | 141,215       |
| BLS12-381, program code (today)   | 11           | 11,432,656    |
| BLS12-381, by syscall (proposed)  | 1            | 142,207       |

The tree has depth 32, so the update takes 32 two-input hashes. The
transactions were run on a local Agave validator with a patch for this
proposal. The circuit is a test circuit. A real application costs more in every
row. The second row uses safe Rust that fits three hashes in a transaction. The
fastest code measured, `unsafe` and for sBPF v2, fits five.

The syscall was built to be extended. Its `parameters` argument was added in
review so that other curves could follow ([PR 32680]). Only the value 0 is
assigned.

This proposal asks no existing program to migrate, and it makes no claim about
the security of BLS12-381.

## Dependencies

This proposal depends on the following previously accepted proposals:

- **[SIMD-0129]: Alt_BN128 Syscalls - Simplified Error Code.** It sets which
  failures abort the call and which return 1.
- **[SIMD-0359]: Poseidon Syscall - Enforce Input Length.** It sets the length
  of every input to 32 bytes.

The hash does not use [SIMD-0388]. The applications that need the hash do.

## New Terminology

- **`Fr`**: the scalar field of BLS12-381, which is the integers modulo the
  255-bit prime
  `r = 0x73eda753299d7d483339d80809a1d80553bda402fffe5bfeffffffff00000001`.
- **Abort**: the syscall returns an error to the virtual machine and the
  instruction fails.
- **Return 1**: the syscall puts 1 in the return register and the program
  goes on.
- **Slice descriptor**: the 16-byte record by which a program passes one
  input. See "Interface".

## Detailed Design

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in [RFC 2119] and [RFC 8174].

This section and the two files it names are complete. A client can implement
the new set without reading the code of another client.

### Interface

```text
sol_poseidon(
    parameters:  u64,        // 0 is Bn254X5, 1 is Bls12381X5 (new)
    endianness:  u64,        // 0 is big-endian, 1 is little-endian
    vals:        *const u8,  // address of the slice descriptors
    val_len:     u64,        // number of inputs
    hash_result: *mut u8,    // address of the output, 32 bytes
) -> u64                     // 0: the hash was written, 1: it was not
```

The new value of `parameters` is the only change. If another proposal that
assigns the value 1 is accepted first, this one is amended before acceptance.

At the address `vals` there are `val_len` slice descriptors, one after the
other, in the order of the inputs. A slice descriptor is 16 bytes. Both of
its integers are little-endian, whatever `endianness` says:

| Offset | Size | Content                                   |
|--------|------|-------------------------------------------|
| 0      | 8    | Address of the input                      |
| 8      | 8    | Length of the input in bytes              |

The existing memory rules of the virtual machine apply:

- The descriptors are `16 * val_len` readable bytes at an address that is a
  multiple of 8. A program owned by the deprecated loader (version 1) is
  exempt from this alignment rule, as today.
- An input is as many readable bytes as its descriptor says, at any address.
  Its length is at most 2^63 - 1. An input of length 0 is not translated, so
  its address is not checked.
- The output is 32 writable bytes at any address.

A breach of one of these rules is a memory fault. If one range breaks several
of them, the length is reported first, then the mapping, then the alignment.

### Order of Checks

A call runs these steps in order. The first step that aborts or returns
decides the outcome.

1. If `parameters` is neither 0 nor 1, or if it is 1 and the feature gate is
   not active, abort with the error `InvalidParameters`.
2. If `endianness` is neither 0 nor 1, abort with the error
   `InvalidEndianness`.
3. If `val_len` is greater than 12, abort with the error `InvalidLength`.
4. Charge the cost for `val_len` inputs (see "Compute Cost"). If fewer
   compute units remain than the cost, set the remaining units to 0 and abort
   with the error for an exceeded compute budget. If not, subtract the cost.
5. Translate `hash_result` for writing. Abort on a memory fault.
6. If `val_len` is 0, return 1.
7. Translate the descriptors for reading, then each input in order. Abort at
   the first memory fault.
8. If any input is not exactly 32 bytes long, or encodes an integer that is
   not below the modulus of the parameter set, return 1. The modulus of
   `Bls12381X5` is `r`.
9. Compute the hash, write its 32 bytes to `hash_result` and return 0.

Four rules follow from this order:

- Steps 1 to 3 compare all 64 bits of the argument and charge nothing. Every
  outcome after step 4 has paid the whole cost.
- Step 7 is finished for all inputs before step 8 starts. An input that does
  not map aborts the call even when an earlier input is invalid.
- `hash_result` is written only in step 9. A call that returns 1 writes
  nothing.
- The descriptors and inputs are read before `hash_result` is written, so they
  may overlap it.

Today `sol_poseidon` runs the same steps and accepts only the value 0 in the
first. Each abort reports the error that the same fault reports today. The
error names above are Agave's. An implementation MAY work in another order if
every call ends with the same error, return value, compute units left and
memory.

### Compute Cost

For `n` inputs, where `n` is `val_len`:

```text
cost(n) = 61 * n^2 + 542
```

Two inputs cost 786 compute units, and 12 cost 9,326. This is the formula of
`Bn254X5`, which does not change.

The formula may be too low for both sets. Agave's source says that it assumes
33 ns per compute unit. Newer costs allow less. Those of [SIMD-0565] let 20
million units on one account replay within a 200 ms slot, which is 10 ns per
unit, and they settled at about 7 ([PR 695]). On two x86-64 cloud servers, an
AMD EPYC 9B14 and an Intel Xeon Platinum 8481C, the hashes took this time per
unit charged, over all 12 input counts:

| Client     | `Bn254X5`   | `Bls12381X5` |
|------------|-------------|--------------|
| Agave      | 32 to 49 ns | 24 to 41 ns  |
| Firedancer | 9 to 20 ns  | 7 to 17 ns   |

- A higher cost does not weaken the case for this proposal. At ten times the
  cost, the update in "Motivation" is still one transaction, of 368,575 units.
- `Bls12381X5` is faster in Agave mainly because the library there rebuilds
  the constants of `Bn254X5` on every call. Anza has written a faster `Bn254X5`
  ([cryptography PR 185]), which was not timed.
- Every call had new inputs. The figures are medians in Agave, over builds with
  and without link-time optimization, and the best of three runs in Firedancer,
  over gcc and clang.
- The hashes were timed as libraries, not inside a validator, and worst-case
  inputs were not searched for.

Patches for Agave and Firedancer exist, with their benchmarks, and can be shared
for review.

[OPEN, for the Agave and Firedancer teams: set the cost of `Bls12381X5`, and
say whether the cost of `Bn254X5` should follow.]

### Field Elements

This section and the next two define `Bls12381X5`.

An input is the 32-byte encoding of an integer below `r`. With `endianness` 0
the first byte is the most significant. With `endianness` 1 it is the least
significant. The output is encoded in the same way. An input is never padded
and never reduced modulo `r`.

### Hash

Let `in[1]` to `in[n]` be the inputs. The width of the state is `t = n + 1`.
There are `RF` full rounds and `RP` partial rounds:

| Inputs `n` | Width `t` | `RF` | `RP` |
|------------|-----------|------|------|
| 1 to 4     | 2 to 5    | 8    | 56   |
| 5 to 12    | 6 to 13   | 8    | 57   |

Each width has its own round constants `C`, a list of `(RF + RP) * t`
elements, and its own matrix `M` with `t` rows and `t` columns. All indexes
of `s`, `C` and `M` start at 0. All arithmetic is modulo `r`:

```text
s = [0, in[1], in[2], ..., in[n]]
for k from 0 to RF + RP - 1:
    for i from 0 to t - 1:
        s[i] = s[i] + C[k * t + i]
    if k < RF / 2 or k >= RF / 2 + RP:
        for i from 0 to t - 1:
            s[i] = s[i]^5
    else:
        s[0] = s[0]^5
    s = M * s       // new s[i] = sum over j of M[i][j] * old s[j]
hash = s[0]
```

This is the construction of `Bn254X5` with other constants and other values
of `RP`. An implementation MAY use a faster equivalent form. It MUST give the
same output for every input.

### Constants

The constants are in `assets/simd-0761/bls12381_x5_params.txt`, which is
normative. It has 6,654 constants in 432,622 bytes. Its SHA-256 is:

```text
1b3deaa99f1af1485535bf80b63b09fead229b2bc4db19e1b92a7b9a4ee9f4bf
```

The file is ASCII text. For each width from 2 to 13 it has one line with the
letter `T` and the numbers `t`, `RF` and `RP`, for example `T 3 8 56`. The
elements of `C` follow in index order, then those of `M` row by row. Each is
one line of 64 lowercase hexadecimal digits, most significant first. Each
line ends with one LF. There are no other characters and no blank lines.

A client can take the constants from the file, or generate them if it gets
the same values. They follow the Grain LFSR procedure of the Poseidon
authors' [reference script], in these steps for each width:

1. Fill 80 bits `b[0]` to `b[79]` with these numbers, each most significant
   bit first: 1 in 2 bits, 0 in 4 bits, 255 in 12 bits, `t` in 12 bits, `RF`
   in 10 bits, `RP` in 10 bits, then 30 bits that are all 1.
2. An update computes `z = b[62] ^ b[51] ^ b[38] ^ b[23] ^ b[13] ^ b[0]`,
   drops `b[0]`, moves every other bit down by one place, stores `z` as the
   new `b[79]`, and emits `z`.
3. Make 160 updates and ignore the bits they emit.
4. From then on, take emitted bits in pairs. If the first bit of a pair is 1,
   the second is an output bit. If the first is 0, drop the pair.
5. A draw is 255 output bits, read as an integer, first bit most significant.
6. `C` is `(RF + RP) * t` draws in order. A draw of `r` or more is dropped
   and drawn again.
7. Take `2 * t` more draws and reduce each modulo `r`. The first `t` are
   `x[0]` to `x[t - 1]` and the others are `y[0]` to `y[t - 1]`. Then
   `M[i][j]` is the inverse of `x[i] + y[j]` modulo `r`.

In step 7 the script draws again if two values are equal, if a sum is 0, or
if the matrix fails one of three tests. None of this happens for these
widths. The second number of step 1 tags the S-box. Some other Poseidon
instances over this field use 1 there and have other constants.

### Feature Gate

A new feature gate controls the value 1. Until it is active, `parameters = 1`
fails in step 1 exactly as an unassigned value does. Both clients gate the
new curve numbers of [SIMD-0565] in the same way. The feature key is assigned
when this proposal is accepted.

### Test Vectors

`assets/simd-0761/test-vectors.json` has 96 known answers: four sets of
inputs for each input count, in both byte orders. Its SHA-256 is:

```text
5d160e86bb1052d7a9eb11cf9407db871556a539f33500d9ff807a5f29d2d9fa
```

Four values for a quick check, big-endian where nothing else is said:

```text
inputs 1, 2
  3fb8310b0e962b75bffec5f9cfcbf3f965a7b1d2dcac8d95ccb13d434e08e5fa
inputs 1, 2, inputs and output little-endian
  fae5084e433db1cc958dacdcd2b1a765f9f3cbcff9c5febf752b960e0b31b83f
inputs 1, 2, 3, 4, 5
  2c0507691a38c8c109572be56878c10a34a741fafe3e6d04c3d1e0be60ddd781
chained value
  1d8293672b600af8c2226d8651ef1f10abab8324b485dc9e5dd03a2d84b738e2
```

The chained value covers all widths. Start with 32 zero bytes. For `n` from 1
to 12, replace the value by the hash of `n` copies of it. In a test, a change
to any one of the 6,654 constants changed the result.

### Edge Cases

- The inputs 0 and `r - 1` are valid. The inputs `r` and `2^256 - 1` return 1.
- Inputs of 0, 31 and 33 bytes return 1.
- With `val_len = 0`, a `vals` that does not map returns 1, and a
  `hash_result` that does not map aborts.
- With exactly as many compute units left as the cost, the call succeeds and
  leaves 0.
- `r` is larger than the BN254 modulus, so an input can be valid for
  `Bls12381X5` and invalid for `Bn254X5`.

### Validator Components Affected

| Validator Component             | Impact                              |
|---------------------------------|-------------------------------------|
| Transaction Execution (Runtime) | New parameter set in `sol_poseidon` |
| Virtual Machine                 | None                                |
| Block Packing                   | None                                |
| Consensus                       | Clients must agree on every result  |
| Gossip                          | None                                |
| Turbine                         | None                                |
| Snapshots                       | None                                |
| On-Chain Core BPF Programs      | None                                |
| Other (please describe)         | Conformance fixtures                |

## Alternatives Considered

1. **Hash in program code.** It works today, in 11 transactions instead of
   one (see "Motivation"). The tree is locked until the last one lands.
2. **Let the proof compute the new root.** It works today, and the program
   does no hashing. The circuit has to do it: a test circuit that adds two
   leaves at height 32 contains 63 hashes, and a laptop made its proof in
   161 ms. Each proof leads from one root to the next, so concurrent users need
   a queue. This proposal is for programs that keep the tree themselves, as
   programs on BN254 can.
3. **General arithmetic syscalls.** [SIMD-0529] is implemented in both clients
   and not active yet. It prices a 32-byte modular exponentiation with the
   exponent 5 at 924 compute units, and one two-input hash contains 80 fifth
   powers. But it prices the reduction of a 64-byte product at 56, which could
   make program code cheaper. So could `sol_multi3` of [SIMD-0645], which Agave
   does not implement yet. Neither was measured.
4. **Poseidon2.** It is a newer and faster design, and [Discussion 569]
   proposes it for BN254. The published Poseidon2 instances for this field
   differ from each other, so there is no single one to adopt. It can be a
   later value of `parameters`.
5. **A new syscall.** It would do the same work with more surface. The
   `parameters` argument exists for this case.
6. **SHA-256 as the tree hash.** It is cheaper on chain and far larger in the
   circuit. In the author's test circuits one two-input hash takes 75,438
   constraints with SHA-256 and 238 with Poseidon, and every proof pays that.
7. **Only the two-input hash.** It is the case in "Motivation". All 12 input
   counts are kept so that both parameter sets have the same interface.

## Impact

- Program developers: a program that verifies BLS12-381 proofs can keep a
  Poseidon tree on chain. To move an existing BN254 program still takes a new
  circuit, a new tree and, for Groth16, a new trusted setup.
- Validators: nothing beyond a client version that has the feature.
- Core contributors: one parameter set, one table of constants and the
  conformance fixtures in each client.

## Security Considerations

- **Round numbers.** They follow the algorithm of the [reference script] for a
  255-bit prime, x^5 and a target of 128 bits, and include its margin. The
  target is an input of that algorithm, not a proven security level. At ten of
  the 12 input counts `RP` is one to nine below that of `Bn254X5`, which uses
  the same numbers rounded up to a multiple of `t`.
- **Mode.** The hash is one permutation of the inputs and a zero, and the
  result is read from the element that held the zero. This is the mode of
  `Bn254X5`. The Poseidon paper ([ePrint 2019/458]) makes its collision and
  preimage claim for a sponge that reads its result from another element, so
  that claim does not cover this mode. The output is one element of `Fr`, so
  a generic collision search takes about 2^127 hashes.
- **Known attacks.** Two papers solve public challenges on reduced versions
  over this field, at width 3 with 6 full and 8 or 9 partial rounds
  ([ePrint 2025/937], [ePrint 2026/150]). This set has 8 and 56 there. The
  challenges pose a related problem, so this is not a bound on the best
  attack.
- **Choice of constants.** They equal those of two public libraries:
  [poseidon-bls12381-circom] at every width and [soroban-poseidon] at widths
  2 to 6. The second states that its authors generated them with the
  [reference script].
- **Domain separation.** There is none. Two uses with the same number of
  inputs, such as leaves and inner nodes, are the same function. A program
  that needs them to differ has to separate them by itself.
- **Canonical inputs.** An input of `r` or more is refused. If it were
  reduced, two byte strings would have the same hash.
- **Consensus.** Clients that differ in a hash, a failure or a charge would
  fork. This is why the order of checks and the constants file are normative.
- **Denial of service.** The whole cost is charged before any input is read.
  The cost itself may be too low. See "Compute Cost".

[OPEN, for cryptographers: review the mode of this hash at all 12 widths.]

## Drawbacks

- Every client maintains one more parameter set and table of constants.
- If proof systems over this field go out of use, the set has to stay.

## Backwards Compatibility

`Bn254X5` keeps its outputs, failures and cost. A call with `parameters = 1`
aborts today and computes a hash after activation. No program can depend on a
call that aborts.

In the Rust SDK, `Parameters` is an exhaustive public enum, so the new value
needs a new major version of `solana-poseidon`. In Agave that library is what
refuses the value 1 today. The gate MUST be merged before Agave takes a
version of the library that accepts it.

## Conformance

Each client MUST reproduce the 96 test vectors and the chained value.

Syscall fixtures are added to the test-vector repository that the clients
share. Each fixture compares the error, the return value, the compute units
left and the memory. The fixtures cover:

- the value 1 with the feature gate on and off, at every input count and in
  both byte orders;
- each way to abort or return 1 in "Order of Checks", and calls with two
  faults;
- each case in "Edge Cases", a misaligned descriptor array, an output that
  overlaps an input, and a budget one unit below the cost.

[cryptography PR 185]: https://github.com/anza-xyz/cryptography/pull/185
[Discussion 569]: https://github.com/solana-foundation/solana-improvement-documents/discussions/569
[ePrint 2019/458]: https://eprint.iacr.org/2019/458
[ePrint 2025/937]: https://eprint.iacr.org/2025/937
[ePrint 2026/150]: https://eprint.iacr.org/2026/150
[migration examples]: https://github.com/solana-foundation/program-examples/tree/afbb92d6a6d00b94e240cc0cc1d1985474a6c8d2/cryptography/bn254-to-bls12-381
[poseidon-bls12381-circom]: https://github.com/jmagan/poseidon-bls12381-circom
[PR 32680]: https://github.com/solana-labs/solana/pull/32680
[PR 695]: https://github.com/solana-foundation/solana-improvement-documents/pull/695
[reference script]: https://extgit.isec.tugraz.at/krypto/hadeshash/-/blob/208b5a164c6a252b137997694d90931b2bb851c5/code/generate_params_poseidon.sage
[RFC 2119]: https://www.ietf.org/rfc/rfc2119.txt
[RFC 8174]: https://www.ietf.org/rfc/rfc8174.txt
[SIMD-0129]: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0129-alt-bn128-simplified-error-code.md
[SIMD-0359]: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0359-poseidon-enforce-input-length.md
[SIMD-0388]: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0388-bls12-381-syscalls.md
[SIMD-0529]: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0529-big-integer-modexp-syscall.md
[SIMD-0565]: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0565-secp256r1-syscalls.md
[SIMD-0645]: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0645-svm-jit-intrinsics.md
[soroban-poseidon]: https://crates.io/crates/soroban-poseidon/25.0.1
