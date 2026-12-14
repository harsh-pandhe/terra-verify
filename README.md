<div align="center">

# terra-verify — Sentinel-2 Satellite Construction Progress Monitor

**10m Multi-Spectral Change Detection · Hectares-Changed Analytics · Audit-Ready Verification**

[![Sentinel-2](https://img.shields.io/badge/Imagery-Sentinel--2%20(10m)-0d9488?style=for-the-badge)]()
[![Python](https://img.shields.io/badge/Backend-Python%20%2B%20FastAPI-3776AB?style=for-the-badge)]()
[![TypeScript](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-3178C6?style=for-the-badge)]()

<img src="docs/assets/hero_bento.png" alt="terra-verify Real Satellite Bento Showcase" width="100%" />

</div>

---

## Overview
**terra-verify** automates physical construction-progress verification from **10m Sentinel-2 satellite imagery**—computing exact hectares changed over time and exporting audit-grade verification reports with CI-enforced train/test separation.

## Pipeline Architecture
```mermaid
flowchart LR
  SAT["Sentinel-2 10m Imagery"] --> PRE["Cloud Masking & Alignment"]
  PRE --> DIFF["Change Detection & Area Quantification"]
  DIFF --> REP["Hectares-Changed Audit Report + Web UI"]
```

---
Built by **Harsh Pandhe** · [Portfolio](https://harshpandhe.com) · [LinkedIn](https://www.linkedin.com/in/harshpandhe/)
