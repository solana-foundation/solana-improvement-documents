---
simd: '0788'
title: SHAKE256 Syscall
authors:
  - nyk (@0xNyk)
category: Standard
type: Core
status: Draft
created: 2026-12-21
feature: (fill in with feature key and github tracking issues once accepted)
---

## Summary

Introduce a `sol_shake256` syscall that computes the NIST FIPS 202 SHAKE256
extendable-output function (XOF) over a caller-provided slice array and writes
a caller-specified number of output bytes to a destination buffer.

## Motivation

Post-quantum signature verification on Solana relies heavily on SHAKE256 across
all major standardized and candidate schemes:

- **FIPS 204 (ML-DSA-44):** Uses SHAKE256 for public-key hashing
  (`tr = SHAKE256(pk, 64)`), message representative hashing (`mu`), challenge
  sampling (`SampleInBall`), and commitment verification (`c_tilde'`).
- **FIPS 205 (SLH-DSA-SHAKE-128s/f):** Uses SHAKE256 for all WOTS+, FORS, and
  hypertree hashing (2,092 calls per verify for 128s; 6,096 calls for 128f).
- **FIPS 206 / Falcon v1.2 (FN-DSA / Falcon-512):** Uses SHAKE256 as its
  hash-to-point XOF, squeezing 1,092 to 1,496 bytes per signature.
- **NIST Round 3 MAYO-2:** Uses SHAKE256 for message digesting and target
  derivation (`t || lambda_seed`).

Solana already exposes `sol_keccak256`, which executes the identical
`Keccak-p[1600, 24]` permutation inside every validator, but `sol_keccak256`
hardcodes Ethereum's `0x01` domain byte and a fixed 32-byte digest. Programs
that need FIPS 202 SHAKE256 (`0x1f` domain separator and variable XOF output)
must emulate `Keccak-p[1600, 24]` in SBF bytecode today.

Mollusk SVM benchmarks (`mollusk-svm 0.15.1`, `cargo-build-sbf 4.2.0`) of
Blueshift's Bertoni lane-complemented `solana-shake 0.1.1` crate on both
SBF v3 and SBF v0 show identical CU counts (~10,000 CU per permutation):

- **FN-DSA / Falcon-512 (prepared key, 9-block XOF):** `101,270 CU` (32 B
  msg) to `193,095 CU` (1,260 B TxV2 msg) spent on SHAKE256 alone. A native
  `sol_shake256` syscall cuts total Falcon-512 verify CU by **57.1% to
  71.3%** (`174,894 -> 74,974 CU` at 32 B; `267,227 -> 76,710 CU` at
  1,260 B).
- **ML-DSA-44:** `101,726 CU` (prepared key, 32 B msg) to `203,794 CU`
  (runtime public key, 32 B msg) spent on SHAKE256. A native syscall cuts total
  verification by **36.6% to 53.4%** (`274,300 -> 173,820 CU` prepared;
  `377,000 -> 175,857 CU` runtime key) and drops `tr` hashing from
  `102,068 CU` to `1,405 CU`.
- **MAYO-2:** `20,330 CU` (32 B msg) to `112,155 CU` (1,260 B msg) spent on
  SHAKE256, cutting total verification by **4.6% to 21.0%**
  (`435,000 -> 414,936 CU` at 32 B; `527,000 -> 416,339 CU` at 1,260 B).
- **SLH-DSA-SHAKE-128s / 128f:** Pure-SBF emulation requires `21,512,332 CU`
  (128s) and `62,714,366 CU` (128f), exceeding Solana's 1.4M CU transaction
  cap by 15x and 45x. With `sol_shake256`, SHAKE256 syscall CU drops to
  `323,623 CU` (128s) and `~943,000 CU` (128f), bringing both parameter sets
  inside a single 1.4M CU transaction.

Removing this emulation cost also prevents protocol fragmentation. Without a
native SHAKE256 syscall, programs fall back to non-standard `sol_keccak256`
counter-mode substitutes that break hardware-wallet and FIPS interoperability
while still spending `7,151 CU` (32 B msg) to `31,097 CU` (1,260 B msg) on
Falcon-512 hash-to-point. At Solana's 200ms slot cadence (5 slots/sec), cutting
per-verify compute directly expands post-quantum smart-account throughput per
block.

## New Terminology

- **XOF (Extendable-Output Function):** A sponge construction defined in NIST
  FIPS 202 that absorbs an arbitrary-length byte stream and squeezes an
  arbitrary caller-requested number of output bytes.
- **SHAKE256 Rate:** The 136-byte (1,088-bit) block size of the SHAKE256 sponge
  (`r = 1600 - 2 * 256 = 1088` bits), using domain separation suffix `0x1f`
  and `pad10*1` multi-rate padding.

## Detailed Design

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in [RFC
2119](https://www.ietf.org/rfc/rfc2119.txt) and [RFC
8174](https://www.ietf.org/rfc/rfc8174.txt).

### Syscall Signature

`sol_shake256` extends the existing `SyscallHash` interface (`sol_sha256`,
`sol_keccak256`, `sol_blake3`, and `SIMD-0512` `sol_sha512`) with a
fourth argument specifying the requested XOF output length in bytes:

```rust
#[repr(C)]
pub struct SolBytes {
    pub addr: *const u8,
    pub len: u64,
}

define_syscall!(fn sol_shake256(
    vals: *const SolBytes,
    val_len: u64,
    out: *mut u8,
    out_len: u64,
) -> u64);
```

The C ABI equivalent is:

```c
uint64_t sol_shake256(
    const SolBytes *vals,
    uint64_t val_len,
    uint8_t *out,
    uint64_t out_len
);
```

- `vals`: Guest pointer to an array of `val_len` `SolBytes` descriptors
  (16 bytes each: little-endian 8-byte pointer `addr`, little-endian 8-byte
  length `len`).
- `val_len`: Number of input slices in `vals`. Slices are absorbed in order
  as a single contiguous byte stream with no implicit separators between slices.
- `out`: Guest pointer to a writable byte buffer of at least `out_len`
  bytes.
- `out_len`: Number of SHAKE256 XOF output bytes to squeeze into `out`.

The syscall returns `0` on success. Any validation failure, memory
translation failure, or compute-budget exhaustion MUST abort virtual machine
execution without returning to the calling program and without writing partial
output to `out`.

### Constants and Limits

- `SHAKE256_RATE = 136` bytes.
- `SHAKE256_MAX_SLICES = sha256_max_slices` (currently `20_000` in
  `SVMTransactionExecutionBudget`).
- `SHAKE256_MAX_OUTPUT_LEN = 65_536` bytes (64 KiB). This bound exceeds all
  post-quantum verification XOF outputs (Falcon-512 uses <= 2 KiB; ML-DSA
  challenge expansion uses <= 1 KiB; SLH-DSA uses <= 64 B) while preventing
  unbounded host buffer allocation or multi-megabyte squeeze loops inside one
  syscall invocation.

### Compute Unit Usage

Compute metering reuses Agave's existing `SVMTransactionExecutionCost`
parameters and aligns both absorb and squeeze permutations with `SIMD-0579`'s
calibrated 24-round `Keccak-p[1600]` cost (`130 CU` per permutation):

- `sha256_base_cost = 85`
- `sha256_byte_cost = 1` (applied at full `1 CU/byte` rather than
  `SyscallHash`'s SHA-NI `len / 2` divisor, yielding `136 CU` per 136-byte
  absorb permutation, within 4.6% of `SIMD-0579`'s `130 CU`)
- `mem_op_base_cost = 10`
- `shake256_squeeze_block_cost = 130` (matches `Keccak-p[1600, 24]` in
  `SIMD-0579`; adding `136 / 8 = 17 CU` write cost yields `147 CU` per
  136-byte squeeze block)
- `shake256_write_bytes_per_cu = 8`

Total compute units consumed for an invocation are:

```text
absorb_cost = sha256_base_cost
            + sum_{i=0..val_len-1} max(
                mem_op_base_cost,
                sha256_byte_cost * vals[i].len,
              )

extra_squeeze_blocks = 0                      if out_len == 0
                     = (out_len - 1) / 136    if out_len > 0

squeeze_cost = extra_squeeze_blocks * shake256_squeeze_block_cost
             + (out_len / shake256_write_bytes_per_cu)

total_cu = absorb_cost + squeeze_cost
```

All arithmetic uses unsigned integer division (floor) and saturating
multiplication and addition. On host hardware, an absorb permutation and a
squeeze permutation execute the identical `Keccak-p[1600, 24]` function
(~362 ns on x86_64). Charging `1 CU/byte` eliminates the 2.09x absorb vs.
squeeze asymmetry that `len / 2` would otherwise inherit from SHA-NI
`sol_sha256`, keeping absorb-heavy (16 KiB: `2.53 ns/CU`), squeeze-heavy
(16 KiB: `2.35 ns/CU`), and mixed PQ workloads (`2.33` to `2.78 ns/CU`)
within a tight 1.08x wall-clock calibration band in Agave release benchmarks.

Representative single-slice costs under this formula:

| Operation | In (B) | Out (B) | Total CU |
|---|---:|---:|---:|
| Empty slice (`[b""]`), 32 B digest | 0 | 32 | 99 |
| PoKoS leaf hash | 32 | 32 | 121 |
| SLH-DSA `F` hash | 64 | 16 | 151 |
| ML-DSA-44 `tr = SHAKE256(pk, 64)` | 1,312 | 64 | 1,405 |
| Falcon-512 `hash_to_point` (32 B msg) | 72 | 1,224 | 1,350 |
| Falcon-512 `hash_to_point` (1,260 B msg) | 1,300 | 1,224 | 2,578 |
| 4,096 B v1 tx digest | 4,096 | 64 | 4,189 |
| 12,288 B large tx digest | 12,288 | 64 | 12,381 |

### Open Parameters

Following the cryptographic syscall review workflow in `SIMD-0709`, the
following parameters remain open for final calibration against Agave and
Firedancer reference benchmarks prior to acceptance:

- `shake256_squeeze_block_cost` (proposed: `130`)
- `shake256_write_bytes_per_cu` (proposed: `8`)
- `SHAKE256_MAX_OUTPUT_LEN` (proposed: `65_536`)
- Feature gate public key

### Validation, Memory Translation, and Execution Order

Implementations MUST validate, meter, and execute in the following strict order
so all validator clients produce identical error behavior and compute-unit
accounting:

1. **Slice count check:** Abort the VM with `SyscallError::TooManySlices`
   whenever `val_len > SHAKE256_MAX_SLICES`.
2. **Output length check:** Abort the VM with `SyscallError::InvalidLength`
   whenever `out_len > SHAKE256_MAX_OUTPUT_LEN`.
3. **Base cost deduction:** Deduct `sha256_base_cost` (85 CU). Insufficient
   remaining CUs abort the VM.
4. **Output buffer pre-translation:** Translate `[out, out + out_len)` as a
   writable byte slice using standard SBF guest memory translation (1-byte
   alignment, matching `SyscallHash`) whenever `out_len > 0`. Any address
   overflow in `out + out_len` or non-writable byte aborts the VM. Zero-length
   outputs (`out_len == 0`) MUST NOT dereference `out`.
5. **Input slice translation, per-slice metering, and absorption:**
   Initialize a fresh FIPS 202 SHAKE256 sponge state (200-byte zeroed state).
   Given `val_len > 0`:
   - Translate `vals` as a readable slice of `val_len` `SolBytes` structs
     (8-byte aligned under standard SBF ABI rules).
   - For each descriptor `i` in `0..val_len`:
     - Translate `[vals[i].addr, vals[i].addr + vals[i].len)` as a readable
       byte slice whenever `vals[i].len > 0`. Empty slices
       (`vals[i].len == 0`) MUST NOT dereference `vals[i].addr`, matching
       `SyscallHash`.
     - Compute
       `slice_cost = max(mem_op_base_cost, sha256_byte_cost * vals[i].len)`
       (with `sha256_byte_cost = 1`) and deduct `slice_cost` CUs before
       absorbing.
     - Absorb `vals[i]` bytes into the SHAKE256 sponge.
   - Because all input slices are fully absorbed into the internal 200-byte
     sponge state before any output byte is written to `out`, overlapping
     input and output guest buffers are well-defined without extra copies.
6. **Squeeze cost deduction:** Compute `squeeze_cost` from `out_len` and
   deduct it before squeezing. Insufficient remaining CUs abort the VM without
   writing to `out`.
7. **Finalize and squeeze:** Apply FIPS 202 SHAKE256 padding (`0x1f` domain
   byte and `0x80` high bit at byte 135 of the final rate block) and squeeze
   exactly `out_len` bytes directly into the translated `out` region.
8. Return `0`.

### Edge Cases

- **`val_len == 0`:** Absorbs the empty byte string `""`. `vals` MUST NOT
  be dereferenced. Total cost for `out_len == 32` is `85 + 0 + 4 = 89 CU`
  (versus `99 CU` when passed as a single empty slice `[b""]`).
- **`out_len == 0`:** Valid no-op squeeze. Absorbs all input slices (charging
  all absorb CUs), writes 0 bytes, and does not dereference `out`.
- **Exact rate multiples (`in_len % 136 == 0` or `out_len % 136 == 0`):**
  - Input length 136 B requires 2 absorb permutations (one full block plus one
    padding block containing `0x1f ... 0x80`).
  - Output length 136 B requires 0 extra squeeze permutations (all 136 bytes
    come from the finalized state). Output length 137 B requires 1 extra squeeze
    permutation (`extra_squeeze_blocks = (137 - 1) / 136 = 1`).
- **Input/output overlap:** Allowed and deterministic because absorption
  completes into the host sponge state before `out` is written.
- **Integer overflow in address calculation:** Any overflow in
  `vals + val_len * 16`, `vals[i].addr + vals[i].len`, or `out + out_len`
  MUST abort the VM during memory translation.
- **Slice count vs. output length DoS:** Capping `val_len <= 20_000` and
  `out_len <= 65_536` plus charging `mem_op_base_cost` (10 CU) per slice
  and `130 CU` per extra 136-byte squeeze block keeps worst-case wall-clock
  execution proportional to CUs consumed.

### Validator Components Affected

| Validator Component | Impact |
|---|---|
| Runtime | Registers `sol_shake256` behind a feature gate. |
| Virtual Machine | Adds syscall in Agave and Firedancer VM. |
| Block Packing | None (uses standard CU accounting). |
| Consensus | Feature-gate activation at epoch boundary. |
| Gossip / Turbine / Snapshots | None. |
| Core BPF Programs | None required; PQ programs opt in. |
| SDK / Tooling | Adds wrapper in `solana-define-syscall` and Mollusk. |

## Alternatives Considered

### 1. `SIMD-0579` (`sol_keccak_p1600` Raw Permutation Syscall)

`SIMD-0579` (currently `status: Idea`) proposes exposing the raw
`Keccak-p[1600, rounds]` permutation (12 or 24 rounds) at `130 CU` per
24-round call, and briefly notes `sol_shake256` as an alternative. The two
proposals are complementary rather than mutually exclusive:

- **Advantages of `sol_shake256` over `sol_keccak_p1600`:**
  - **1.52x to 2.11x lower net CU by eliminating SBF sponge glue:** Even with
    symmetric `1 CU/byte` absorb pricing and an unrolled 64-bit lane-XOR
    sponge in SBF, Mollusk SVM benchmarks (`0xNyk/shake256-vs-keccakp1600-bench`)
    show `sol_keccak_p1600` spends 36.1% to 57.9% of total CU on SBF sponge
    glue (state zeroing, lane XOR, `0x1f`/`0x80` padding, output copy, and
    N syscall boundaries). For 1,312 B ML-DSA `tr`, `sol_shake256` takes
    `1,421 net CU` vs `2,212 net CU` for `sol_keccak_p1600` (1.56x faster).
    For 1,260 B Falcon-512 `hash_to_point`, `sol_shake256` takes
    `2,598 net CU` vs `4,334 net CU` (1.67x faster). For a 12,288 B tx
    digest, `sol_shake256` takes `12,401 net CU` vs `19,343 net CU` (1.56x
    faster). Scaled to SLH-DSA-SHAKE-128f (~6,240 tiny calls),
    `sol_shake256` fits inside Solana's 1.4M CU transaction cap (~1.13M net
    CU) whereas `sol_keccak_p1600` projects to ~1.92M net CU.
  - **Single-call safety and smaller ELFs:** Programs pass slices directly
    without hand-rolling sponge absorption, `0x1f`/`0x80` FIPS 202 padding,
    or rate-boundary state management in SBF bytecode, reducing program binary
    size under `SIMD-0186` loaded-account limits.
- **Advantages of `sol_keccak_p1600`:**
  - Supports arbitrary Keccak constructions (SHAKE128, TurboSHAKE128/256,
    KangarooTwelve, Merlin transcripts) via one primitive. In particular,
    FIPS 204 ML-DSA-44 runtime `ExpandA` uses SHAKE128 (rate 168 B), where
    `sol_keccak_p1600` cuts hashing from `977,766 CU` in pure SBF down to
    `16,270 CU` (60.1x faster).
  - Supports streaming incremental sponge state and rejection samplers without
    picking an upfront squeeze size. In practice, Falcon-512 and ML-DSA
    `SampleInBall` can request a fixed 9-block or 1-block buffer in one
    `sol_shake256` call.

If both syscalls ship, `sol_shake256` covers the FIPS 202 post-quantum fast
path at `SyscallHash` parity while `sol_keccak_p1600` covers custom sponge
constructions.

### 2. Adding a `sol_shake128` Syscall or Parameterized Rate

ML-DSA-44's `ExpandA` uses SHAKE128 (rate 168 B), though on-chain verifiers
usually precompute the expanded matrix `A_hat` in a prepared public-key
account. Keeping `sol_shake256` dedicated avoids a mode or rate argument in
the syscall ABI and follows Solana's one-function-per-hash convention
(`sol_sha256`, `sol_keccak256`, `sol_blake3`, `sol_sha512`). A separate
`sol_shake128` syscall can follow the same pattern if runtime `ExpandA`
demand warrants it.

### 3. Status Quo (Pure-SBF Emulation or `sol_keccak256` CTR Workaround)

Pure-SBF emulation burns ~10,000 CU per permutation, keeping SLH-DSA-SHAKE
outside a 1.4M CU transaction and adding a 36.8% to 71.5% compute tax on
ML-DSA-44 and Falcon-512. Substituting `sol_keccak256` CTR mode breaks FIPS
204/205/206 interoperability and still costs `7,151 CU` to `31,097 CU` for
Falcon-512 hash-to-point.

## Impact

- **Dapp & Wallet Developers:** Standardized FIPS 204 (ML-DSA), FIPS 205
  (SLH-DSA-SHAKE), FIPS 206 (FN-DSA / Falcon), and MAYO-2 verifiers become
  36.8% to 98.8% cheaper on chain without non-standard hash substitutions.
- **Validators:** Minimal implementation footprint. Both Agave and Firedancer
  already link tested, SIMD-accelerated `Keccak-p[1600, 24]` implementations
  for `sol_keccak256`.
- **Network Capacity:** Lower per-verify CU frees block compute budget within
  Solana's 200ms slots (5 slots/sec) for post-quantum smart accounts and DeFi
  CPIs.

## Security Considerations

- **Standardization:** SHAKE256 is standardized in NIST FIPS 202 with 256-bit
  security against collision (for >= 64 B output) and preimage attacks.
- **Compute Metering & DoS Resistance:** Every input slice pays at least
  `mem_op_base_cost` (10 CU), every input byte pays `1 CU` (`136 CU` per
  136-byte absorb permutation, matching `SIMD-0579`'s `130 CU` per 24-round
  `Keccak-p[1600]` permutation within 4.6%), every additional 136-byte
  squeeze permutation pays `130 CU` plus `out_len / 8` write cost
  (`147 CU` per squeeze block), and output length is capped at 65,536 bytes.
  Per-slice metering runs before absorption and satisfies the split-slice
  invariant (`sum max(10, len_i) >= max(10, total_in)`), so fragmenting
  inputs across 136-byte boundaries or sending 20,000 tiny slices
  (`200,089 CU`, `0.38` to `0.86 ns/CU` in Agave release benchmarks) cannot
  underpay host CPU or trigger large host allocations.
- **Memory Safety:** Strict validation order prevents host code from reading
  untranslated guest slices or writing past translated `out` bounds.
  Overlapping input and output buffers are safe because the sponge absorbs all
  input before squeezing into `out`.
- **Constant-Time Execution:** On-chain signature verification operates on
  public inputs (public keys, signatures, messages). Validator implementations
  SHOULD still use standard constant-time Keccak implementations (such as
  `tiny-keccak`, `sha3`, or Firedancer's `fd_sha3` backend) to avoid
  timing variance.

## Drawbacks

- Adds one more hash syscall to maintain across Agave, Firedancer, and other
  validator clients.
- Does not cover SHAKE128 or 12-round TurboSHAKE directly (which remain served
  by `SIMD-0579` if adopted).

## Backwards Compatibility

This is an additive change gated behind a runtime feature flag. Existing
programs and syscalls are unaffected. Programs calling `sol_shake256` prior
to feature activation fail ELF verification or syscall resolution like any
other unactivated syscall.

## Conformance

All validator implementations MUST pass a shared conformance suite covering:

1. **NIST FIPS 202 Known-Answer Tests:** Empty input, `"abc"`, single-block
   (135 B), exact rate-boundary (136 B, 272 B), multi-slice equivalence
   (`hashv(&[a, b]) == hash(a || b)`), and multi-block XOF outputs (16 B,
   32 B, 64 B, 136 B, 137 B, 1,224 B, 1,496 B, 65,536 B).
2. **Edge Cases:** `val_len == 0`, `out_len == 0`, empty interior slices,
   and overlapping input/output guest buffers.
3. **Rejection & Abort Conditions:**
   - `val_len == SHAKE256_MAX_SLICES + 1` (20,001) aborts with
     `TooManySlices`.
   - `out_len == SHAKE256_MAX_OUTPUT_LEN + 1` (65,537) aborts with
     `InvalidLength`.
   - Invalid or non-writable `out` pointer when `out_len > 0` aborts.
   - Invalid or non-readable `vals` or slice pointer when `len > 0` aborts.
   - Address overflow in `vals`, `vals[i]`, or `out` aborts.
4. **Exact CU Accounting:** Exact CU match against the specification formula
   across all test vectors, plus abort verification when remaining CU is 1 CU
   below `total_cu` (confirming `out` is unmodified on out-of-CU abort).
