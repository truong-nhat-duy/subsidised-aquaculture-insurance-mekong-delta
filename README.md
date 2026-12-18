# Why Subsidised Aquaculture Insurance Does Not Reach Farmers

*Climate Hazards, Trigger Design, and Risk-Based Pricing in Vietnam's Mekong Delta*  
*(Vì sao bảo hiểm thủy sản có trợ cấp không đến được người nuôi: Hiểm họa khí hậu, thiết kế ngưỡng kích hoạt và định phí theo rủi ro ở Đồng bằng sông Cửu Long)*

[![License: CC BY 4.0 & MIT](https://img.shields.io/badge/License-CC%20BY%204.0%20%26%20MIT-1e40af.svg)](LICENSE)
![Languages: EN | VI](https://img.shields.io/badge/Papers-English%20%7C%20Ti%E1%BA%BFng%20Vi%E1%BB%87t-0f766e)
![Typesetting: XeLaTeX + Biber](https://img.shields.io/badge/Typesetting-XeLaTeX%20%2B%20Biber-008080)
![Stage: Working Paper](https://img.shields.io/badge/Stage-Working%20Paper%20(2026)-1f2937)

| Metadata | Details |
| :--- | :--- |
| **Author** | Trương Nhật Duy — Fulbright School of Public Policy and Management (FSPPM), Fulbright University Vietnam |
| **Interactive Companion & PDFs** | https://truong-nhat-duy.github.io/subsidised-aquaculture-insurance-mekong-delta/ |
| **Policy Instruments Studied** | Decree `58/2018/ND-CP`; Prime Minister Decisions `22/2019/QD-TTg`, `03/2021/QD-TTg`, and `13/2022/QD-TTg` |
| **Geographic & Peril Scope** | Five Mekong Delta pilot provinces (**Bến Tre, Trà Vinh, Sóc Trăng, Bạc Liêu, Cà Mau**); shrimp and pangasius aquaculture; natural-disaster perils only (excluding disease) |

> [!IMPORTANT]
> **Working Paper & Data Access Notice:** This manuscript is a working paper (2026) and has not yet undergone formal peer review; empirical estimates and policy simulations remain subject to revision. Restricted household and commune microdata from the Vietnam Household Living Standards Survey (VHLSS, 2002–2024) are licensed by the General Statistics Office (GSO) and are **not** included in this repository.

**Contents:**
[1. Research Question & Policy Context](#1-research-question--policy-context) ·
[2. Summary of Empirical Findings](#2-summary-of-empirical-findings) ·
[3. Analytical Figure Index](#3-analytical-figure-index) ·
[4. Data Sources & Reproducibility](#4-data-sources--reproducibility) ·
[5. Compiling the LaTeX Manuscripts](#5-compiling-the-latex-manuscripts) ·
[6. Repository Architecture](#6-repository-architecture) ·
[7. Status, Citation & Dual Licence](#7-status-citation--dual-licence)

---

## 1. Research Question & Policy Context

Under Vietnam's subsidised agricultural insurance framework (**Decree 58/2018/ND-CP** and implementing **Decisions 22/2019/QD-TTg**, **03/2021/QD-TTg**, and **13/2022/QD-TTg**), public premium subsidies are differentiated by household socio-economic status—covering up to **$90\%$** of premiums for poor and near-poor households and **$20\%$** for other farming households—while remaining nearly flat across spatial hazard zones.

Despite generous fiscal support, effective insurance coverage and claim payouts scarcely reach shrimp and pangasius farmers in the Mekong Delta. This study investigates two linked questions:
1. **Diagnostic Question:** Why does heavily subsidised aquaculture insurance fail to reach target producers across the five coastal pilot provinces (**Bến Tre, Trà Vinh, Sóc Trăng, Bạc Liêu, and Cà Mau**)?
2. **Design Question:** Can satellite- and reanalysis-based **hazard triggers** coupled with **actuarially risk-based pricing** reduce basis risk, improve fiscal efficiency, and expand viable coverage?

---

## 2. Summary of Empirical Findings

All point estimates, diagnostic metrics, and actuarial simulations reported below correspond to the compiled English and Vietnamese working papers (`docs/pdf/`).

### Table 1. Summary of Empirical, Climate, and Actuarial Findings

| Analytical Dimension | Methodology & Sample | Headline Estimate | Substantive & Policy Interpretation |
| :--- | :--- | :---: | :--- |
| **1. First-Stage Coverage & Payouts** | VHLSS household panels (2002–2024) across Mekong Delta pilot provinces | **$0\text{--}1\%$** payout rate | Almost zero aquaculture (fish- and shrimp-farming) households report receiving an insurance payout |
| **2. Causal Programme Impact** | Synthetic Difference-in-Differences (SDID) on provincial aquaculture output | **$+0.016$** ($\text{SE} = 0.066$) | Statistically indistinguishable from zero; no detectable aggregate output response to the pilot programme |
| **3. Index Trigger Basis Risk** | ROC / AUC discrimination of gridded climate indices against commune-reported disasters | **$\text{AUC} = 0.47\text{--}0.63$** | Weak to moderate classification accuracy, implying substantial basis risk for parametric weather/hazard triggers |
| **4. Secular Marine Heatwave Trend** | Coastal reanalysis temperature series across the study period | **$7 \to 53\text{ days/yr}$** | Roughly sevenfold increase in annual marine heatwave exposure, underscoring accelerating non-stationary tail risk |
| **5. Risk-Based Pricing & Take-Up** | Credibility-weighted pure premium rates & 4-regime policy simulation | Illustrative benchmarks | Risk-differentiated pricing and alternative subsidy/trigger designs reveal sharp trade-offs between take-up and fiscal outlay *(parametric assumptions detailed in papers)* |

---

## 3. Analytical Figure Index

The repository includes the LaTeX source figures (`figures/`) and web-rendered visualisations (`docs/`) shared across the English manuscript (`paper_en.tex`) and the expanded Vietnamese manuscript (`paper_vi.tex`):

| Figure | Analytical Content & Data Coverage |
| :---: | :--- |
| **Fig. 1** | Aquaculture production growth and timeline of subsidised agricultural insurance legal instruments |
| **Fig. 2** | Tropical cyclone wind hazard (IBTrACS, 1980–2023) and provincial shrimp output (2024) |
| **Fig. 3** | District-level meteorological hazard exposure across $132$ Mekong Delta districts (1991–2024 means) |
| **Fig. 4** | Secular climate trends in the Mekong Delta: extreme heat days and dry-season rainfall anomalies |
| **Fig. 5** | First-stage incidence: share of fish- and shrimp-farming households receiving payouts by VHLSS survey round |
| **Fig. 6** | Synthetic Difference-in-Differences (SDID) estimates of programme effects on provincial aquaculture output |
| **Fig. 7** | Empirical relationship between gridded hazard indices and household-level aquaculture output |
| **Fig. 8** | Basis risk evaluation: ROC/AUC performance of gridded indices in detecting disasters reported by commune officials |
| **Fig. 9** | Raw vs. credibility-weighted pure premium rates for an illustrative provincial yield-index insurance contract |
| **Fig. 10** | Simulated insurance take-up and public subsidy expenditure under four alternative contract designs *(illustrative parametric assumptions)* |

---

## 4. Data Sources & Reproducibility

### Table 2. Data Inventory and Access Conditions

| Dataset | Coverage & Resolution | Variables Used | Availability in Repo |
| :--- | :--- | :--- | :--- |
| **VHLSS Household & Commune Surveys** | 2002–2024 survey waves (Vietnam / Mekong Delta) | Aquaculture production, household poverty status, insurance payouts, commune disaster reports | **Restricted** (licensed by GSO; excluded) |
| **ERA5 Reanalysis** (ECMWF) | Gridded hourly/daily atmospheric & SST fields | Marine heatwave days, extreme heat stress indicators | Public upstream source |
| **IBTrACS** (NOAA) | 1980–2023 historical best-track archive | Tropical cyclone wind exposure by province | Public upstream source |
| **CHIRPS & SPEI** | 1991–2024 across $132$ Mekong Delta districts | Dry-season precipitation and drought severity indices | Public upstream source |

### Reproducibility & Local Configuration

* **Zero Restricted Data or Secrets:** No VHLSS microdata files, credentials, or API tokens are stored in this repository.
* **Replication Scripts (`code/`):** R and Python scripts execute econometric robustness checks, SDID estimations, ROC/AUC basis-risk evaluations, and supplementary figures, writing outputs to `robust_out/`.
* **Path Configuration:** To rerun scripts in `code/`, obtain licensed VHLSS microdata from the General Statistics Office of Vietnam (GSO), download the public ERA5, IBTrACS, and CHIRPS/SPEI inputs, and point the local path configuration file to your data directory.

---

## 5. Compiling the LaTeX Manuscripts

Both manuscripts (`paper_en.tex` and `paper_vi.tex`) share a unified preamble (`preamble_common.tex`) and use **XeLaTeX** with **Biber** (`biblatex`) for Unicode/Vietnamese diacritics and bibliography management.

### Build Commands (from Repository Root)

```bash
# Compile English working paper (main text)
xelatex paper_en && biber paper_en && xelatex paper_en && xelatex paper_en

# Compile Vietnamese working paper (including extended appendices)
xelatex paper_vi && biber paper_vi && xelatex paper_vi && xelatex paper_vi
```

* **Typography Note:** The preamble defaults to **Times New Roman** when installed on the host operating system and automatically falls back to **TeX Gyre Termes** on Linux/TeX Live environments without proprietary Microsoft fonts.
* **Pre-Compiled Outputs:** Ready-to-read PDF builds of both papers and the companion policy brief are hosted in `docs/pdf/` and linked on the [project website](https://truong-nhat-duy.github.io/subsidised-aquaculture-insurance-mekong-delta/).

---

## 6. Repository Architecture

```text
subsidised-aquaculture-insurance-mekong-delta/
├── paper_en.tex                # English working paper source (main text)
├── paper_vi.tex                # Vietnamese working paper source (with extended appendices)
├── preamble_common.tex         # Shared XeLaTeX packages, typography, and layout macros
├── references.bib              # Primary academic and policy bibliography (Biber)
├── references_pb.bib           # Supplementary bibliography for the policy brief
├── figures/                    # High-resolution vector/raster figures included in LaTeX builds
├── code/                       # R and Python scripts for SDID, basis-risk AUC, and robustness checks
├── robust_out/                 # Exported robustness regression tables (CSV) and diagnostic plots
├── docs/                       # GitHub Pages bilingual website and compiled PDFs
│   ├── index.html              # Interactive bilingual project page (EN / VI)
│   └── pdf/                    # Compiled English paper, Vietnamese paper, and MPP-556 Policy Brief
├── CITATION.cff                # Machine-readable citation metadata (CFF 1.2.0)
├── LICENSE                     # Dual license terms (CC BY 4.0 for papers/figures; MIT for code)
└── README.md                   # Repository documentation and build guide
```

---

## 7. Status, Citation & Dual Licence

### Research Status & Attribution Note

* **Working Paper Status:** Draft working paper (2026), not yet peer-reviewed; findings and specifications may evolve.
* **Policy Brief Attribution:** The companion Vietnamese Policy Brief hosted on the project website originated as a group assignment for course **MPP-556** at the Fulbright School of Public Policy and Management (Fulbright University Vietnam, Group 3) and is published with the explicit consent of all group members.

### How to Cite

Machine-readable citation metadata is provided in [`CITATION.cff`](CITATION.cff).

> Trương, Nhật Duy (2026). *Why Subsidised Aquaculture Insurance Does Not Reach Farmers: Climate Hazards, Trigger Design, and Risk-Based Pricing in Vietnam's Mekong Delta*. Working Paper, Fulbright School of Public Policy and Management (FSPPM), Fulbright University Vietnam. https://truong-nhat-duy.github.io/subsidised-aquaculture-insurance-mekong-delta/

```bibtex
@techreport{truong2026aquacultureinsurance,
  author      = {Trương, Nhật Duy},
  title       = {Why Subsidised Aquaculture Insurance Does Not Reach Farmers: Climate Hazards, Trigger Design, and Risk-Based Pricing in Vietnam's Mekong Delta},
  year        = {2026},
  institution = {Fulbright School of Public Policy and Management (FSPPM), Fulbright University Vietnam},
  type        = {Working Paper},
  url         = {[https://truong-nhat-duy.github.io/subsidised-aquaculture-insurance-mekong-delta/](https://truong-nhat-duy.github.io/subsidised-aquaculture-insurance-mekong-delta/)}
}
```

### Dual Licence

As detailed in [`LICENSE`](LICENSE), materials in this repository are licensed according to artifact type:
* **Manuscripts, Text, Figures & Compiled PDFs (`paper_en.tex`, `paper_vi.tex`, `figures/`, `docs/`):** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
* **Analytical Scripts & Build Code (`code/`):** [MIT License](https://opensource.org/licenses/MIT)
