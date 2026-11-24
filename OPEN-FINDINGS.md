# SOV open findings

Known bugs, open review findings and unmeasured claims, mirroring the "Scope and maturity" section of
https://www.vlaander.com/products/sov/#scope. Copied verbatim from the catalogue data of 2026-11-19.

## Maturity

A reference implementation, not a production deployment. The findings from Vlaander's review that the earlier source left open are fixed in the source you receive (commit 60d78fc, 10 October 2026): the witness and provenance tools no longer derive signing keys from a public character and refuse to run without a key file or PKCS#11 token; the central plane no longer lets an unsigned empty posture replace the signed violation count; signed heads and proofs no longer recompute the whole tree; and payload hashes use a secret per-tenant key instead of a static salt. Medium-severity findings remain open and are listed under Pending below, among them that residency is taken as declared, that the verifier does not require a witness signature, and that the central plane serves plain HTTP.

## Pending (open)

- Open medium findings: residency is taken from the inventory's declared region without a cross-check, and any non-empty lawful-basis string approves a cross-border transfer of personal data; the verifier needs no witness signature; split views at different sizes go undetected; the 5 s socket timeouts apply per read, so one slow client can block the single-threaded witness; recovery checks the hash chain but not record signatures, and the central plane stores heads without their signatures.
- Open low findings: records name the jurisdiction and facility in plain text; provenance skips build directories and some file types; plane threads can outlive the plane at shutdown; a partial-period seal signs the same bytes as a full seal of the same size; without libsodium the tests pass with signature checks skipped; libsodium is not version-pinned.
- The central plane serves plain HTTP without TLS, and tenant registration is open unless SCG_PLANE_ADMIN_TOKEN is set.
- Final CBN return schedule: the return schema is a draft, and the source's regulation brief is marked partial.

## Claims not measured by Vlaander

None: every figure published for SOV is measured by Vlaander.

## Fuzzing per release

Fuzzing runs in the private source repository; only the summary is published here.

| Release | Date | Targets | Fuzz hours | Crashes | Notes |
|---|---|---|---|---|---|
| (none yet) | | | | | No release of this proof repository has been made. |

## How this list changes

A finding is removed only when the fix is in the archive buyers receive (new SHA-256 in `catalog.json`)
and, where it can be, a regression test is in `acceptance/`. Report a new one as described in `SECURITY.md`.
