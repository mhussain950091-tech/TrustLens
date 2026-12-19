<div align="center">

# TrustLens
### Trustworthy AI · Confidence Calibration Lab

A privacy-first workbench to measure whether AI prediction confidence reflects observed correctness.

![Architecture](https://img.shields.io/badge/architecture-browser--first-12A594)
![Node tests](https://img.shields.io/badge/tests-11%20passed-22C55E)
[![CI](https://github.com/mhussain950091-tech/TrustLens/actions/workflows/ci.yml/badge.svg)](https://github.com/mhussain950091-tech/TrustLens/actions/workflows/ci.yml)
[![Live demo](https://img.shields.io/badge/live%20demo-Vercel-111827)](https://trustlens-amber.vercel.app)
![Runtime dependencies](https://img.shields.io/badge/runtime%20dependencies-0-64748B)
![License](https://img.shields.io/badge/license-Apache--2.0-64748B)

**[Launch live application](https://trustlens-amber.vercel.app)**

</div>

## Overview

Modern AI systems can be confidently incorrect. TrustLens makes that failure mode measurable: import model predictions and verified correctness labels, inspect reliability, fit a scalar temperature on a calibration split, then evaluate held-out results and explore abstention thresholds. It is an AI research and model evaluation tool, **not an automatic hallucination detector**.

![TrustLens dashboard](docs/screenshots/dashboard.png)

## Capabilities

- **Reliability analysis:** Expected Calibration Error (ECE), Brier score, negative log loss, AUROC and observed accuracy.
- **Temperature scaling:** deterministic 60/40 label-stratified split; optimize calibration-set negative log loss; evaluate on the held-out rows.
- **Reliability diagram:** mean confidence and observed accuracy for configurable probability bins.
- **Selective prediction:** risk–coverage analysis and configurable confidence threshold.
- **Custom datasets:** upload bounded numeric CSV with validation; use reproducible synthetic demo data.
- **Export:** download JSON report containing aggregate, split and threshold results.
- **Privacy:** everything runs locally; input data is neither uploaded nor persisted.
- **Responsive design:** keyboard-operable native controls, desktop and mobile layout.

## Quick start

Requires Node.js 20+ (tested with Node.js 24). No dependencies or API key are required.

```bash
npm install
npm test
npm run build
npm run dev
```

Open http://127.0.0.1:4173. A synthetic demonstration loads automatically.

## Input specification

```csv
confidence,correct
0.91,1
0.82,0
0.43,1
0.22,0
```

- Confidence must represent a probability that the prediction is correct, in [0,1].
- Correctness is an externally verified label (1 = correct, 0 = incorrect).
- Up to 20,000 rows and 2 MB; minimum 2 rows. A useful calibration split requires sufficient labeled observations in each class.
- Use simple comma-separated numeric columns (plain header, unquoted fields).

Download the bundled [synthetic predictions CSV](public/samples/predictions.csv) to test the import workflow.

## Methodology

For each nonempty bin, compute the average confidence and correctness rate. ECE is the sample-weighted mean absolute gap. Brier score is the mean squared difference between confidence and binary correctness. AUROC measures ranking ability with tie-aware rank calculation; a single-class set yields N/A. Temperature scaling applies a positive scalar T to confidence logits, minimizing binary negative log loss on calibration data. Threshold metrics calculate coverage and conditional error among accepted held-out rows.

The split is deterministic and interleaved within each class. It is not a substitute for an independent temporally or group-separated benchmark. Clipped probabilities prevent numerical singularities. An improved calibration score is not guaranteed on holdout. The example dataset is synthetic, not an LLM performance benchmark.

## Architecture

```mermaid
flowchart LR
  A[CSV or synthetic demo] --> B[Input validation]
  B --> C[Label-stratified split]
  C --> D[Calibration subset]
  C --> E[Held-out subset]
  D --> F[Temperature fitting]
  F --> G[Apply temperature to holdout]
  E --> G
  E --> H[Unscaled metrics]
  G --> I[Scaled metrics and risk coverage]
  H --> J[Interactive dashboard]
  I --> J
  J --> K[Local JSON export]
```

```
public/          static app, pure evaluation functions, canvas charts
test/            Node.js unit tests
docs/screenshots/ verified interface captures
server.mjs       local development server
check-build.mjs  static build validation
vercel.json      Vercel output and security headers
.github/workflows/ci.yml  automated build/test checks
```

## Verification and deployment

- 11 automated Node tests validate parsing, calibration metrics, rank ties, empty bins, temperature optimization, split isolation and thresholds.
- Chromium browser smoke checks passed on desktop (1440 × 1000) and mobile (390 × 844): demo, chart controls, CSV import, local report download, no page errors and no horizontal page overflow on mobile. See [verification notes](docs/VERIFICATION.md).
- `npm run build` validates asset presence and JavaScript syntax.
- Deploy on Vercel by importing this repository, selecting Other framework, build command `npm run build`, output directory `public`. No environment variables are required. Vercel configuration is provided.
- Production is deployed on Vercel: [https://trustlens-amber.vercel.app](https://trustlens-amber.vercel.app). Public HTTP 200 and matching application assets verified on 19 December 2026. GitHub repository connected for automatic deployments.

![Full workspace](docs/screenshots/full-workspace.png)

<details>
<summary>Mobile interface</summary>

![Mobile screenshot](docs/screenshots/mobile.png)

</details>

## Responsible use

No cloud uploads, no telemetry, no user accounts or saved medical/financial data. Do not interpret confidence as certainty; evaluate performance using appropriate independent data. There is no online model inference, attack detection or clinical advice. For production organizational usage, add registered model/version metadata, independently curated test splits, cohort analysis, governance, auditability and operational monitoring.

## License

Apache License 2.0 · Muhammad Hussain. Source available for learning, research and extension.
