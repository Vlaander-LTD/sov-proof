# Evaluation image

`ghcr.io/vlaander-ltd/sov-eval:<version>` is built by
`.github/workflows/release.yml` from the sealed source, inside CI, and pushed with a provenance
attestation and an SPDX SBOM attestation. Only the image is published, never the source or the build log.

Limits of every evaluation build:

- **Expiry:** it stops working 30 days after it was built (label `com.vlaander.eval.expires`, Unix time).
- **Cap:** Not yet set for SOV; it is defined, with the 30-day expiry, before the first release (decision D4).
- **Symbols:** stripped.
- **Use:** evaluation only. It is not licensed for production; a licence is at https://www.vlaander.com/products/sov/.

```bash
gh attestation verify oci://ghcr.io/vlaander-ltd/sov-eval:<version> -R Vlaander-LTD/sov-proof
docker run --rm ghcr.io/vlaander-ltd/sov-eval:<version> ./acceptance/run.sh
```
