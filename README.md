# SOV: Sovereign Compliance Gateway — Verifiable Payment-Data Residency

C++20 reference implementation that attests where payment data is stored, seals each attestation into an RFC 6962 transparency log, and lets a supervisor check a record against a signed root. Written for the CBN payment-data localisation circular.

> **Maturity.** A reference implementation, not a production deployment. The findings from Vlaander's review that the earlier source left open are fixed in the source you receive (commit 60d78fc, 10 October 2026): the witness and provenance tools no longer derive signing keys from a public character and refuse to run without a key file or PKCS#11 token; the central plane no longer lets an unsigned empty posture replace the signed violation count; signed heads and proofs no longer recompute the whole tree; and payload hashes use a secret per-tenant key instead of a static salt. Medium-severity findings remain open and are listed under Pending below, among them that residency is taken as declared, that the verifier does not require a witness signature, and that the central plane serves plain HTTP.

**Status:** Available
**Licence and price:** **2,400 USDC**, paid once. **[License the full SOV engine — 2,400 USDC →](https://www.vlaander.com/products/sov/)**

One-time payment in USDC on Polygon PoS. Perpetual, non-exclusive source-code licence for one company: source archive, tests and audit artefacts. Vlaander keeps ownership. No updates, support or hosted service. The invoice adds 1–99 cents to make its amount unique.

**Built for:** Banks, payment switches, payment service providers and supervisory-technology vendors.

| At a glance | Details |
|---|---|
| Design | Out-of-band inventory scan; keyed hashes; RFC 6962 transparency log; standalone Ed25519 verifier. |
| Verification | With the evidence bundle and the operator's public key, scg_verify reports VERIFIED; changing one sealed field makes verification fail. |
| Status | Reference implementation. Residency comes from the region declared in the inventory and is not independently checked. |

Read the [measured claims](CLAIMS.md), [open findings](OPEN-FINDINGS.md) and [Licence Agreement](https://www.vlaander.com/checkout/licence/) before buying. The engine cannot be run before purchase. Prefer to buy through an agent? Use MCP `https://api.vlaander.com/mcp` or the [A2A agent card](https://www.vlaander.com/.well-known/agent-card.json).

**Source archive SHA-256 (what a licensee receives):** `ae90baefbae2b98d88ddb2b5ebc79d9ffa4c7f53725b682f57c40f1ccde1c873`

## What this engine is

The engine's description on vlaander.com, copied verbatim (catalogue data of 2026-11-19):

The source includes a research brief (REGULATION.md, marked partial) on CBN circular PSS/DIR/PUB/CIR/001/004. The brief reads it as requiring payment transaction data generated in Nigeria to be stored and managed in Nigeria from 1 January 2027. The gateway is built to produce evidence of that, record by record.

It works out of band. An inventory scanner reads exports that list where stored artefacts live, such as an object-store inventory or a database catalogue export. It never opens the data and does not sit in a payment flow. Each entry is classified, checked against the residency policy, and recorded as an attestation that holds keyed hashes and metadata, not payloads.

Attestations go into a hash-chained, signed ledger and an RFC 6962 Merkle transparency log. The source also includes a witness service, an N-of-M witness quorum, threshold co-signed tree heads, a multi-tenant central plane with an HTTP API, a return renderer, and a standalone verifier that checks a record's inclusion proof and the operator's Ed25519 signature on the root.

The verifier proves that a record was attested and sealed under the operator's key. It does not re-run the policy, require a witness signature, or confirm that the region declared in the inventory is true.

## What a supervisor can verify

```text
Inventory export (locator, region, data class, content reference)
  -> classification and residency policy
  -> attestation containing HMAC-SHA-256 keyed hashes and metadata, no payload
  -> hash-chained signed ledger + RFC 6962 Merkle transparency log
  -> scg_verify with the evidence bundle and the operator's public Ed25519 key
```

| Check | Standalone verifier |
|---|---|
| Record was attested and included under a root signed by the operator | Yes |
| A sealed field was changed after attestation | Verification fails |
| Residency policy was applied correctly | No; it does not re-run the policy |
| A witness also signed the root | Not required |
| The declared storage region is physically true | No |

For a deployment outside Nigeria, the operator supplies its own policy, geo-resolver and return-renderer modules. The return schema for the CBN submission is still a draft.
Source: [SOV product page](https://www.vlaander.com/products/sov/) and [CLAIMS.md](CLAIMS.md).

## What is public here, and what is not

| Public in this repository (Apache-2.0, see `LICENSE`) | Not public |
|---|---|
| An acceptance-test harness with one placeholder case (`acceptance/`) | The engine's source code |
| The benchmark harness, workloads and result schema (`bench/`) | Build logs from the sealed source |
| The workflows that lint and scan this repository (`.github/`); the benchmark and release workflows are kept for later and do not run today | Debug symbols |
| Every claim, labelled measured or stated (`CLAIMS.md`) | |
| Known bugs and unmeasured claims (`OPEN-FINDINGS.md`) | |

The source code is delivered under a commercial Licence Agreement, after payment and business
verification, as an archive whose SHA-256 is pinned above, in [catalog.json](https://www.vlaander.com/catalog.json) and in
Schedule 1 of the Licence Agreement. The Apache-2.0 licence covers only the files in this repository.

## How to verify before you buy

What you can check today, before paying:

- **Measured figures.** Every figure Vlaander measured is on the product page, with the date, hardware and
  method, each labelled "Measured by Vlaander" or "Stated, not measured":
  https://www.vlaander.com/products/sov/. A write-up of how it was measured, what the numbers do not show, and the open findings:
  https://www.vlaander.com/benchmarks/sov/.
- **Claims and open findings** in this repository: [`CLAIMS.md`](CLAIMS.md) and [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md).
- **The archive you would receive** is pinned by the SHA-256 above, which is also published in
  [catalog.json](https://www.vlaander.com/catalog.json) and in Schedule 1 of the Licence Agreement.

Not available today: this repository has no releases, no evaluation image, no hosted sandbox and no
attested benchmark results. The benchmark and release workflows in `.github/` are kept for later and do
not run (`bench.yml` is disabled). Nothing can be run against the engine before purchase.

After purchase, check the archive you receive. The benchmark tools named on the product page ship with
the source, so you can rerun the measurements on your own hardware.

```bash
# Replace SOV.tar.gz with the file name of the archive you downloaded.
echo "ae90baefbae2b98d88ddb2b5ebc79d9ffa4c7f53725b682f57c40f1ccde1c873  SOV.tar.gz" | sha256sum -c -
```

## Claims and findings

- [`CLAIMS.md`](CLAIMS.md): every published figure, labelled "Measured by Vlaander" or "Stated, not measured".
- [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md): known bugs, open review findings and unmeasured claims, dated.
- The product page is the reference: https://www.vlaander.com/products/sov/. If this repository and the product page disagree, the product page is newer; please report the difference.

## Security

See [`SECURITY.md`](SECURITY.md). Do not report vulnerabilities in public issues.

## License the full SOV engine

**[SOV: review the engine and license the source — 2,400 USDC →](https://www.vlaander.com/products/sov/)**

1. Read the scope and open findings on the [SOV product page](https://www.vlaander.com/products/sov/).
2. Sign in, give the buying company's details and accept the Licence Agreement. An authorised agent can instead order through `https://api.vlaander.com/mcp`.
3. Pay the exact amount on the invoice in USDC on Polygon PoS, then verify the delivered archive against its SHA-256.

Separate engines for adjacent problems (not pre-integrated): [CNG — clearing and settlement](https://www.vlaander.com/products/cng/) · [MOB — stablecoin payments router](https://www.vlaander.com/products/mob/) · [PRI — proof of authorship](https://www.vlaander.com/products/pri/).

Questions before buying: [sales@vlaander.com](mailto:sales@vlaander.com).

---

Vlaander LTD, RC 8298878, Federal Republic of Nigeria.
