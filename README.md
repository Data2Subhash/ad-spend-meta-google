<div align="center">

<img src="assets/banner.png" alt="Ad Spend: Meta + Google" width="100%">

<br>

<img src="https://img.shields.io/badge/Microsoft%20Fabric-0F6CBD" alt="Microsoft Fabric"> <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Meta%20Ads%20API-0467DF?logo=meta&logoColor=white" alt="Meta Ads API"> <img src="https://img.shields.io/badge/Google%20Ads%20API-4285F4?logo=googleads&logoColor=white" alt="Google Ads API"> <img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?logo=delta&logoColor=white" alt="Delta Lake">

<sub>Case study 04 of 06 · Co-built with a teammate · by <a href="https://github.com/Data2Subhash">Subhash B</a></sub>

</div>

---

## The problem

> Marketing had no single place to see spend and results per ad across Meta and Google.

## What I built

1. Pulls both ad APIs every morning into raw files.
2. One shared transform builds the same two Silver tables for both platforms.
3. Table 1: results per ad per day. Table 2: details per ad.

## Architecture

<p align="center"><img src="assets/architecture.png" alt="Architecture sketch of Ad Spend: Meta + Google" width="100%"></p>

<details>
<summary><b>Text version of the flow</b></summary>

```mermaid
flowchart LR
  META[Meta Ads API] --> RAW[(Raw files)]
  GOOG[Google Ads API] --> RAW
  RAW --> TX[One shared transform]
  TX --> T1[(Results per ad per day)]
  TX --> T2[(Details per ad)]
```

</details>

## Key decisions

| Decision | Why |
|:---|:---|
| **Re-pull 28 days** | Conversions arrive days after the click, so a MERGE overwrites old figures. |
| **Blank is NULL, not 0** | 'Not measured here' is different from zero. |
| **Reach is not split** | Reach counts people, so splitting by platform would count some twice. |

## What I learned

> 💡 One Google campaign type returns no rows and no error. It showed up only when totals were checked against an outside export. Now I always reconcile totals.

## Read the full case study

📄 [Two-page case study (PDF)](case-study.pdf)

---

### About this repo

This pipeline runs in production at work, so **the code and data stay private**. This repo shares the design: the problem, the architecture, the decisions and what I learned. Details are simplified and no company data is shown.

**More pipelines:** [Checkout Recovery Pipeline](https://github.com/Data2Subhash/checkout-recovery-pipeline) · [Learner Lakehouse](https://github.com/Data2Subhash/learner-lakehouse) · [Hourly Payments Pipeline](https://github.com/Data2Subhash/hourly-payments-pipeline) · [Website Visits to Email Queue](https://github.com/Data2Subhash/ga4-email-queue) · [Sales Calls to Call-back List](https://github.com/Data2Subhash/sales-call-insights)

<div align="center">

<br>

<a href="https://www.linkedin.com/in/subhash-bala/"><img src="https://img.shields.io/badge/LinkedIn-Subhash%20B-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/Data2Subhash"><img src="https://img.shields.io/badge/GitHub-Data2Subhash-181717?logo=github&logoColor=white" alt="GitHub"></a>

<sub>Write-up and diagrams © 2026 Subhash B</sub>

</div>
