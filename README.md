<div align="center">

# Terra-Verify — Sentinel-2 Infrastructure Progress Intelligence

**Observable surface-change analytics from 10 m Sentinel-2 multispectral imagery with CI-enforced train/test isolation.**

<p>
  <img src="https://img.shields.io/badge/Domain-Earth_Observation-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-v0.3.0_%C2%B7_6--Site_Backtest_Scorecard-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `terra-verify`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `terra-verify-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Large highway corridors, runways, bulk land reclamation, and solar parks need objective progress tracking, but manual site audits are slow and many satellite ML demos suffer from spatial train/test leakage or overclaim sub-10 m precision from 10 m Sentinel-2 pixels.

### The Solution
**Terra-Verify** measures macro-scale observable surface change across user-drawn Areas of Interest (AOIs) using free Sentinel-2 L2A imagery, enforcing train/test separation directly in CI and publishing honest data-quality scores, negative control cases, and plain-English progress reports.

### Key Capabilities
- **Honest Scope Boundary**: Purpose-built for 10 m/pixel macro surface-change across highway corridors, runways, bulk land reclamation, and solar parks.
- **Leakage-Free by Construction**: Train/test separation is enforced directly in CI so pipelines fail on data leakage.
- **Six-Site Backtest Scorecard**: Evaluated across six real infrastructure sites including sourced negative cases and explicit PIF land-cover limitations.
- **Interactive AOI Workflow**: AOI-draw web interface with Server-Sent Events (SSE) progress streaming, heatmap overlays, and plain-English reports.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Spatial Resolution** | `10 m/pixel Sentinel-2` | Explicitly scoped to macro civil corridors, runways, reclamation, and solar parks |
| **Validation Scorecard** | `6 real sites` | Includes sourced negative control sites and documented PIF land-cover limits |
| **Leakage Guardrail** | `CI-enforced split` | Pipeline fails the build automatically if train/test AOIs overlap |
| **Interactive Delivery** | `SSE streaming jobs` | Next.js AOI-draw console streaming FastAPI processing stages in real time |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  AOI["AOI Draw UI (Next.js + SSE)"] --> Ingest["Sentinel-2 L2A Multispectral Ingestion"]
  Ingest --> Pipeline["Cloud/PIF Masking & Surface-Change Pipeline"]
  Pipeline --> Report["Hectares Changed · Heatmap · Data-Quality Score"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant User as Analyst (Next.js AOI Map)
  participant API as FastAPI Job Runner (SSE)
  participant S2 as Sentinel-2 L2A Archive
  participant Pipe as Rasterio + ML Change Engine
  User->>API: Submit AOI polygon + baseline/current dates
  API->>S2: Query cloud-filtered multispectral scenes
  S2-->>Pipe: Deliver 10m bands
  Pipe-->>API: Stream SSE stage progress + quality checks
  API-->>User: Return hectares changed, heatmap & report
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> AOISelected: Draw Polygon & Date Window
  AOISelected --> SceneFetch: Query Sentinel-2 L2A
  SceneFetch --> QualityCheck: Cloud & PIF Masking
  QualityCheck --> InsufficientData: High Cloud / Non-Result Disclosed
  QualityCheck --> ChangeComputed: Compute Hectares & Heatmap
  ChangeComputed --> ReportReady: Emit Scorecard & Plain-English Summary
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Sentinel-2 Ingestion** | Multispectral Stack | Fetches cloud-masked L2A scenes and aligns temporal baselines over target AOIs. |
| **Change & PIF Pipeline** | Rasterio + scikit-learn | Computes hectares changed, surface-change heatmaps, and pseudo-invariant feature (PIF) checks. |
| **CI Leakage Gate** | Automated Guardrail | Blocks any commit where spatial train/test splits leak across tiles or corridors. |
| **AOI Web Console** | Next.js + FastAPI SSE | Interactive map polygon drawing, segment detail inspection, and live job status streaming. |

### Technology Stack
`Python` `Sentinel-2` `Rasterio` `scikit-learn` `FastAPI` `Next.js` `SSE`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **CI-Enforced Leakage Protection** | `Completed` | Automated spatial split verification in GitHub Actions. |
| **v0.3.0 Six-Site Backtest Scorecard** | `Completed` | Validated across six real corridors including Samruddhi segments and negative controls. |
| **Methodology Publication** | `In Progress` | Preparing public validation methodology whitepaper. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Created public documentation, methodology transparency notes, and release tracker; model pipelines remain private.

### v0.3.0 Samruddhi & Scorecard Polish (2026-10-24)
- Rendered segment detail views against real published data and added methodology/non-result disclosures.
- Published 6-site backtest scorecard with negative control validation.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Can Terra-Verify track individual residential plots?</strong></summary>

No — Sentinel-2 is 10 m/pixel, so Terra-Verify intentionally restricts scope to macro civil infrastructure.

</details>

<details>
<summary><strong>Are non-results disclosed?</strong></summary>

Yes — when cloud cover or PIF limits prevent reliable measurement, the UI explicitly flags the non-result reason.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

