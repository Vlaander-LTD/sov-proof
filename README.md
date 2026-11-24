# SOV: Sovereign Compliance Gateway — Verifiable Payment-Data Residency

C++20 reference implementation that attests where payment data is stored, seals each attestation into an RFC 6962 transparency log, and lets a supervisor check a record against a signed root. Written for the CBN payment-data localisation circular.

> **Maturity.** A reference implementation, not a production deployment. The findings from Vlaander's review that the earlier source left open are fixed in the source you receive (commit 60d78fc, 10 October 2026): the witness and provenance tools no longer derive signing keys from a public character and refuse to run without a key file or PKCS#11 token; the central plane no longer lets an unsigned empty posture replace the signed violation count; signed heads and proofs no longer recompute the whole tree; and payload hashes use a secret per-tenant key instead of a static salt. Medium-severity findings remain open and are listed under Pending below, among them that residency is taken as declared, that the verifier does not require a witness signature, and that the central plane serves plain HTTP.

**Status:** Available
**Licence and price:** https://www.vlaander.com/products/sov/ ("License this")
**Source archive SHA-256 (what a licensee receives):** `ae90baefbae2b98d88ddb2b5ebc79d9ffa4c7f53725b682f57c40f1ccde1c873`

## What this engine is

The engine's description on vlaander.com, copied verbatim (catalogue data of 2026-11-19):

The source includes a research brief (REGULATION.md, marked partial) on CBN circular PSS/DIR/PUB/CIR/001/004. The brief reads it as requiring payment transaction data generated in Nigeria to be stored and managed in Nigeria from 1 January 2027. The gateway is built to produce evidence of that, record by record.

It works out of band. An inventory scanner reads exports that list where stored artefacts live, such as an object-store inventory or a database catalogue export. It never opens the data and does not sit in a payment flow. Each entry is classified, checked against the residency policy, and recorded as an attestation that holds keyed hashes and metadata, not payloads.

Attestations go into a hash-chained, signed ledger and an RFC 6962 Merkle transparency log. The source also includes a witness service, an N-of-M witness quorum, threshold co-signed tree heads, a multi-tenant central plane with an HTTP API, a return renderer, and a standalone verifier that checks a record's inclusion proof and the operator's Ed25519 signature on the root.

The verifier proves that a record was attested and sealed under the operator's key. It does not re-run the policy, require a witness signature, or confirm that the region declared in the inventory is true.

## What is public here, and what is not

| Public in this repository (Apache-2.0, see `LICENSE`) | Not public |
|---|---|
| Interfaces: declarations only (`interfaces/`) | The engine's source code |
| The black-box acceptance suite (`acceptance/`) | Build logs from the sealed source |
| The benchmark harness, workloads and result schema (`bench/`) | Debug symbols |
| Attested benchmark results, one file per run (`results/`) | |
| The workflows that build, test, benchmark and scan (`.github/`) | |
| Every claim, labelled measured or stated (`CLAIMS.md`) | |
| Known bugs and unmeasured claims (`OPEN-FINDINGS.md`) | |

The source code is delivered under a commercial Licence Agreement, after payment and business
verification, as an archive whose SHA-256 is pinned above, in [catalog.json](https://www.vlaander.com/catalog.json) and in
Schedule 1 of the Licence Agreement. The Apache-2.0 licence covers only the files in this repository.

## How to verify before you buy

Each release publishes a capped evaluation image built inside CI from the sealed source (the source
itself never enters this repository, its logs or its artifacts). The image stops working 30 days after
it is built and is capped as described in `eval/README.md`; symbols are stripped. Every image and every
benchmark result is attested by GitHub Actions, so you can check where it was built and from which
commit of this repository.

```bash
gh attestation verify results/<date>-bench.json -R Vlaander-LTD/sov-proof
gh attestation verify oci://ghcr.io/vlaander-ltd/sov-eval:<version> -R Vlaander-LTD/sov-proof
docker run --rm ghcr.io/vlaander-ltd/sov-eval:<version> ./acceptance/run.sh
```

Each release also carries a diligence pack as release assets: the SPDX SBOM of the evaluation image,
the latest attested results, `OPEN-FINDINGS.md`, and a link to the current Licence Agreement.

After purchase, check the archive you receive:

```bash
sha256sum SOV.tar.gz   # must equal source_sha256 in catalog.json and in the attested run
```

## Claims and findings

- [`CLAIMS.md`](CLAIMS.md): every published figure, labelled "Measured by Vlaander" or "Stated, not measured".
- [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md): known bugs, open review findings and unmeasured claims, dated.
- The product page is the reference: https://www.vlaander.com/products/sov/. If this repository and the product page disagree, the product page is newer; please report the difference.

## Security

See [`SECURITY.md`](SECURITY.md). Do not report vulnerabilities in public issues.

---

Vlaander LTD, RC 8298878, Federal Republic of Nigeria. Rendered from the Vlaander catalogue by `apps/web/scripts/new-proof-repo.ts` in Vlaander-Shop; edit the catalogue there, not this file.
