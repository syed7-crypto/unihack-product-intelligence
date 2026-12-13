[![Python CI](https://github.com/syed7-crypto/unihack-product-intelligence/actions/workflows/ci.yml/badge.svg)](https://github.com/syed7-crypto/unihack-product-intelligence/actions/workflows/ci.yml)
[![Build and Sign Container & Zarf Package](https://github.com/syed7-crypto/unihack-product-intelligence/actions/workflows/release.yml/badge.svg)](https://github.com/syed7-crypto/unihack-product-intelligence/actions/workflows/release.yml)

# UniHack Product Intelligence

UniHack Product Intelligence enriches sparse catalogue rows and product documents into structured product data without turning plausible guesses into accepted facts. It is a hackathon MVP built around traceability, deterministic checks, and explicit human-review boundaries.

## Key Capabilities

- **Source & Document Grounding:** Extracts and normalizes structured attributes and evidence from product pages and supporting documents while keeping unverified values clearly separated.
- **Photo Quality & Media Assessment:** Evaluates product images for blur, framing, resolution, visibility, and duplicates, with optional vision checks and background removal.
- **Pricing & Market Signals:** Applies deterministic pricing rules with bounded trend adjustments and explicit margin/cost guardrails.
- **Delivery Mapping & Auditability:** Maps verified product data into target delivery schemas with field-level provenance and review flags.

## Project Layout

- `src/product_intelligence/` — Core extraction, media assessment, pricing, and delivery mapping modules.
- `k8s/` — Kubernetes Deployment and Service manifests for containerized hosting.
- `zarf.yaml` — Zarf package definition bundling the container image and Kubernetes resources for air-gapped environments.
- `.github/workflows/` — Continuous integration (`ci.yml`) and container/Zarf release signing (`release.yml`) workflows.
- `tests/` — Automated `pytest` unit, integration, and regression test suite.
- `docs/` — Architecture, data schema, testing, and benchmark documentation.

## Documentation

- [Requirements](REQUIREMENTS.md)
- [Data Schema](DATA_SCHEMA.md)
- [Testing Guide](TESTING.md)
- [Benchmark Notes](docs/BENCHMARK.md)

## Running Tests

```bash
pytest
```

## Performance & Benchmark Notes

Pipeline runtime depends on input size, document parsing, and external API/model latency rather than a fixed constant, so slow runs should be treated as a latency/throughput signal rather than an unsafe automatic delivery. See [docs/BENCHMARK.md](docs/BENCHMARK.md) for the full benchmark context, latest timing, external-factor caveats, and runtime optimization roadmap. The latest supplied 10-row run took approximately **8 minutes 31 seconds**.

## Air-Gapped Packaging & Supply Chain Verification

This repository builds a containerized deployment (`k8s/deployment.yaml`) and packages it into an offline Zarf bundle (`zarf.yaml`) signed via keyless Sigstore/Cosign in GitHub Actions.

### Verify the Signed Zarf Package

```bash
zarf package verify zarf-package-product-intelligence-amd64-0.1.0.tar.zst \
  --certificate-identity-regexp="https://github.com/syed7-crypto/unihack-product-intelligence/.*" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com"
```
