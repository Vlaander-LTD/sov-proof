# SOV claims

Every figure published for SOV on https://www.vlaander.com/products/sov/, copied verbatim from the catalogue data of 2026-11-19.
Each one is labelled:

- **Measured by Vlaander**: produced by Vlaander from the source archive buyers receive, on the hardware recorded below. A licensee can rerun it after delivery; from the first attested run on, the result file is in `results/`.
- **Stated, not measured**: as given in the catalogue, not measured by Vlaander, and not a guarantee. Third-party or catalogue information is provided for general identification only and has not been independently verified by Vlaander. It is not a promise, warranty, representation or guarantee of present or future performance.

## Performance

- **Signed head after one append, 1,000,000 entries**: 9.1 µs median (transparency-dev/merkle: 4.1 µs at v0.0.2, 2.5 µs at current main) (*Measured by Vlaander*)
- **Inclusion proof, generated and verified, 1,000,000 entries**: 20.1 µs median (transparency-dev/merkle: 10.5 µs at v0.0.2, 6.6 µs at main) (*Measured by Vlaander*)
- **Consistency proof, generated and verified, 1,000,000 entries**: 25.6 µs median (transparency-dev/merkle: 11.3 µs at v0.0.2, 6.7 µs at main) (*Measured by Vlaander*)
- **Versus transparency-dev/merkle, 10,000 to 1,000,000 entries**: 1.5–2.9× the time of v0.0.2 and 1.7–3.8× the time of current main on every operation, with byte-identical roots; 3.5–8.3× at 10,000,000 entries (*Measured by Vlaander*)

## Value

- **Supervisor verification**: With the evidence bundle and the operator's public Ed25519 key, scg_verify reports VERIFIED. Changing one field of the sealed record makes it fail, and with the wrong key it reports authenticity unconfirmed (checked by Vlaander on the delivered source, 10 October 2026). It does not check witness signatures or re-run the policy. (*Measured by Vlaander*)
- **Rewriting sealed history**: Detectable. In the scg_trust demonstration, a forged root fails the consistency check from the earlier head and the witness flags the equivocation (checked by Vlaander on the delivered source, 10 October 2026). Witnesses now refuse backdated timestamps. Split views at different tree sizes are still not flagged. (*Measured by Vlaander*)
- **Crash recovery**: In scg_pilot, a ledger rebuilt from its durable store verifies its chain and reproduces the live Merkle root (checked by Vlaander on the delivered source, 10 October 2026). A torn write at the end of the log is now set aside and the intact records are recovered, instead of recovery stopping. (*Measured by Vlaander*)
- **Transparency-log cost**: At 1,000,000 entries, a new signed head took 8–13 µs and an inclusion or consistency proof, generated and verified, 22–37 µs, against 1.8–2.9 s for the same operations in the previous source (scg_mlog_bench, one core, two runs each, measured by Vlaander, 11 October 2026). (*Measured by Vlaander*)

## Assurance

- **Size**: About 6,800 lines of C++ in src and include, plus about 1,500 lines of tests and a 110-line benchmark (counted by Vlaander) (*Measured by Vlaander*)
- **Build**: No warnings with g++ 13.3 or clang 18.1.3 under the project's warning flags plus -Werror, in Release and sanitizer builds, on Ubuntu 24.04 (checked by Vlaander on the delivered source, 10 October 2026). The 20 clang warnings reported earlier are fixed. (*Measured by Vlaander*)
- **Tests**: With libsodium 1.0.18 and the p11-kit header, all 6 ctest suites pass: unit, transparency log (including randomised byte-for-byte checks of the incremental tree against the original algorithm), central plane, signing-key checks on the shipped tools, PKCS#11 signing through the soft token, and the Engine pipeline. The first five pass with g++ 13.3 and clang 18.1.3, in Release and under AddressSanitizer and UndefinedBehaviorSanitizer (checked by Vlaander on the delivered source, 10 October 2026); all six pass with g++ 13.3 in Release on the archive delivered since 17 November 2026 (checked by Vlaander that day). Without libsodium only 3 suites are built. They report passing, but the central-plane suite skips all its checks and the other two skip their Ed25519 checks (*Measured by Vlaander*)
- **Transparency log**: RFC 6962 Merkle tree. Roots were byte-identical to transparency-dev/merkle at 10,000, 100,000 and 1,000,000 entries (measured by Vlaander, 7 October 2026), and the incremental tree in the delivered source produces the same roots (measured by Vlaander, 11 October 2026) (*Measured by Vlaander*)
- **Scalability**: Signed heads and proofs are served from an incremental tree. At 1,000,000 entries: 8–13 µs per signed head and 22–37 µs per inclusion or consistency proof (generate and verify), against 1.8–2.9 s with the previous source on the same machine (measured by Vlaander on one pinned core of a shared AMD EPYC 7763 Codespace, 11 October 2026). The tree keeps about two hashes per entry in memory. (*Measured by Vlaander*)
- **Internal review**: Vlaander quality review, 7 October 2026: 1 critical, 4 high, 7 medium and 11 low findings. Fixed in the delivered source: the critical finding and all 4 high findings (offshore storage recorded as an approved Nigerian facility; unknown data classes approved; fake tree sizes accepted; signing keys derived from a public character; violation counts replaceable through the central plane), the medium scalability finding, backdated witness timestamps, and several low findings (commits 131ae45 and 60d78fc, 8 and 10 October 2026). Still open: the medium and low findings listed under Pending. (*Measured by Vlaander*)

Rows on the product page that carry no figure are descriptions and are not repeated here.

## How the measured figures were produced

- **Date**: 2026-10-11
- **Hardware**: AMD EPYC 7763, GitHub Codespace (shared Azure VM), 4 vCPU (2 cores), 15 GiB
- **Toolchain**: g++ 13.3.0 and clang 18.1.3, CMake 3.28.3, CMake Release (-O3) with the project's warning and hardening flags plus -Werror; Debug builds with AddressSanitizer and UndefinedBehaviorSanitizer; libsodium 1.0.18 and the p11-kit 0.25.3 header; Ubuntu 24.04 host, no container
- **Source archive measured (SHA-256)**: `10c5c25b0cc3d276050e2e70ab1f01859bb59d341cd700617e560777efe696b7`
- **Method**: Built from the delivered source archive, extracted into an empty directory. Builds and ctest with g++ and clang, each in Release and under ASan+UBSan, all with -Werror (10 October 2026). Demonstrations rerun from the g++ Release build: scg_demo then scg_verify (unchanged bundle, one changed field, all-zero key); scg_pilot with and without key files; scg_trust; scg_quorum_demo against three scg_witness processes with key files. Log cost (11 October 2026): scg_mlog_bench, which ships in the source, pinned to one core, two interleaved runs at 10,000, 100,000 and 1,000,000 entries; leaf values SHA-256 of the little-endian index; 20 timed operations of each kind at 1,000,000. The same benchmark file, added as a build target to the previous archive (c65d0edc…a79c), gives the before figures. Performance figures: a head-to-head on 11 October 2026 between the shipped TransparencyLog (driven by the shipped bench/mlog_bench.cpp with one untimed setup change, compiled -O2, libsodium 1.0.18, g++ 13.3) and the in-memory tree of transparency-dev/merkle (v0.0.2, the latest tag, and main at 21 September 2026; Go 1.27.2, default build), each pinned to one core, 1,000 operations per measurement, interleaved over 15 rounds at 10,000 to 1,000,000 entries and 5 rounds at 10,000,000; the medians across rounds are shown.

Notes:

- Measured on the archive above. The archive delivered since 21 October 2026 (SHA-256 b4c4ae87380255277a686781b7d7dcfbf2f38c80450a6bfce867b5b8054afcd2) was rebuilt from it with only its LICENSE file and the licence line of README.md rewritten for licensing; the code, tests and benchmark tools are byte-identical. The archive delivered since 17 November 2026 (SHA-256 ae90baefbae2b98d88ddb2b5ebc79d9ffa4c7f53725b682f57c40f1ccde1c873) adds a sixth test suite for the Engine pipeline and the default stubs the shipped tools use (tests/test_engine.cpp, with its CMake entry and README line); the library code is unchanged.
- Every operation is dominated by SHA-256. SOV uses its own portable implementation without the CPU's SHA-NI instructions, while Go's crypto/sha256 uses them on this CPU; a hardware-accelerated SHA-256 would probably close much of the gap, but that was not tried. SOV's log is slower than that library on every operation measured; no performance lead is claimed.
- The Performance figures come from the head-to-head (1,000 operations per measurement, 15 rounds). The Value and Assurance rows quote SOV's shipped benchmark (fewer operations, two runs each, under heavier load), which is why their ranges are wider. The head-to-head harness for transparency-dev/merkle is Vlaander's own and is not in the archive; the shipped bench/mlog_bench.cpp reruns SOV's side.
- The previous scalability figures (about 1.3 s per signed head on 7 October 2026) were measured with a different harness on the earlier source. The before figures here come from the same benchmark as the after figures, on the same machine.
- The VM was shared (1-minute load average 3–8 during the log benchmark), so the before figures vary by up to about 1.6× between runs; the after figures stayed in the microsecond range in every run.
- Building a log of 1,000,000 entries still hashes every entry once (about 2.5–2.7 s in these runs, before and after). What changed is the cost of each signed head and proof after that.
- The roots at 10,000, 100,000 and 1,000,000 entries equal those that matched transparency-dev/merkle on 7 October 2026 (first 12 hex digits compared). The test suite also checks the incremental tree byte for byte against the original algorithm on random input.
