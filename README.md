<div align="center">

# Terra-Verify — Sentinel-2 Infrastructure Progress Intelligence

**Observable surface-change analytics from 10 m Sentinel-2 multispectral imagery with CI-enforced train/test isolation.**

<p>
  <img src="https://img.shields.io/badge/Status-v0.3.0_%C2%B7_6--Site_Backtest_Scorecard-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `terra-verify`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `terra-verify-core`.

## Overview

Terra-Verify: automated macro construction-progress monitoring from Sentinel-2 satellite imagery with CI-enforced leakage checks, 6-site backtest scorecard, and AOI-draw UI. Public docs & updates.

## Key Capabilities

- **Honest Scope Boundary**: Purpose-built for 10 m/pixel macro surface-change across highway corridors, runways, bulk land reclamation, and solar parks.
- **Leakage-Free by Construction**: Train/test separation is enforced directly in CI so pipelines fail on data leakage.
- **Six-Site Backtest Scorecard**: Evaluated across six real infrastructure sites including sourced negative cases and explicit PIF land-cover limitations.
- **Interactive AOI Workflow**: AOI-draw web interface with Server-Sent Events (SSE) progress streaming, heatmap overlays, and plain-English reports.

## High-Level Architecture

```mermaid
flowchart LR
  AOI["AOI Draw UI (Next.js + SSE)"] --> Ingest["Sentinel-2 L2A Multispectral Ingestion"]
  Ingest --> Pipeline["Cloud/PIF Masking & Surface-Change Pipeline"]
  Pipeline --> Report["Hectares Changed · Heatmap · Data-Quality Score"]
```

## Technology Stack

| Component / Technology |
|---|
| `Python` |
| `Sentinel-2` |
| `Rasterio` |
| `scikit-learn` |
| `FastAPI` |
| `Next.js` |
| `SSE` |

## Latest Updates

### v0.3.0 Samruddhi & Scorecard Polish (2026-10-24)
- Rendered segment detail views against real published data and added methodology/non-result disclosures.
- Published 6-site backtest scorecard with negative control validation.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
