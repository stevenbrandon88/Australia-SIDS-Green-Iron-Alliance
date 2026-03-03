# Australia–SIDS Green Iron Alliance

**Turning Australian iron ore into green steel with near-free SIDS hydrogen**
**9.5× value multiplier · 70/30 profit split · Climate-proofing for 37 island nations**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Model Version](https://img.shields.io/badge/Model-v1.0-blue.svg)](models/SRD_Green_Iron_900Mt_Model.xlsx)
[![Nations Covered](https://img.shields.io/badge/Nations-37_SIDS-orange.svg)](docs/05_SIDS_Equity_Revenue_Share.md)

---

## Overview

Australia supplies the iron ore and processing infrastructure.
SIDS supply ultra-cheap green hydrogen/ammonia via Sovereign Resilience Debt (SRD) + 200% renewable overbuild.
SIDS take 30% equity (UN-grant funded) in the green iron/steel plants.
Australia captures 70% of a dramatically larger, greener revenue stream while reducing China dependence.

**Projected annual revenue at 900 Mt iron ore:**

| Scenario | Annual Revenue | Australia Profit | SIDS Profit |
|---|---|---|---|
| Today — raw ore to China | $90–108 billion | ~$50–60 billion | — |
| Green HBI route | $405–585 billion | ~$110–160 billion | ~$47–69 billion |
| **Green Steel to EU (mid-case)** | **$855 billion** | **$209.5 billion** | **$89.8 billion** |
| Value multiplier | **9.5×** | **3.5–4.2×** | New revenue stream |

---

## Why This Works

**1. Near-free hydrogen from SIDS**
By designing solar infrastructure to 200% of island demand — enabled by Australian sovereign guarantee and LSR-accredited project design — approximately 50–80% of generation becomes low-to-zero marginal cost excess power for electrolysis. Locals cover bond repayments and grid O&M from normal tariff revenues. The excess electrons cost almost nothing.

**2. SRD de-risks the financing**
The Australian sovereign guarantee (5% contingent exposure) cuts island borrowing costs by ~4.5 percentage points. This single intervention drops the Levelised Cost of Hydrogen (LCOH) from $6.50–9.00/kg to $2.80–4.50/kg — competitive with many non-Australian production sites.

**3. LSR accreditation ensures quality**
LSR (Lean System Review) accreditation applies a 27.8 odds-ratio uplift in project success probability. Better design quality → higher real-world capacity factors → lower effective LCOH.

**4. 30% SIDS equity funded by UN grants**
SIDS receive genuine ownership — not aid, not debt relief — through UN climate-diversification and Green Climate Fund grants. Australia gives up 30% of the processing upside but keeps 70% of a pie 9.5× larger than today. The cost to Australia is effectively zero.

**5. EU CBAM creates the premium**
The EU Carbon Border Adjustment Mechanism (fully phasing in 2026+) adds $100–220/tonne to green vs grey steel prices. This turns Australia's green processing story into a direct revenue premium captured in every tonne shipped.

---

## Key Documents

| Document | Description |
|---|---|
| [Executive Summary](docs/01_Executive_Summary.md) | 2-page briefing for ministers and officials |
| [Full Briefing Document](docs/02_Full_Briefing_Document.md) | Complete 10-page policy paper |
| [Economic Model Summary](docs/03_Economic_Model_Summary.md) | 900 Mt tables with 30/70 profit split |
| [Australia Benefit Analysis](docs/04_Australia_Benefit_Analysis.md) | Why this beats raw ore to China |
| [SIDS Equity & Revenue Share](docs/05_SIDS_Equity_Revenue_Share.md) | Island ownership and revenue model |
| [Policy Roadmap](docs/06_Policy_Roadmap.md) | Implementation phases and next steps |

---

## Financial Model

The main integrated model: [`models/SRD_Green_Iron_900Mt_Model.xlsx`](models/SRD_Green_Iron_900Mt_Model.xlsx)

**9 sheets, 159+ live formulas, zero errors:**
- `Cover` — dashboard of key outputs
- `Assumptions` — all editable blue-cell inputs
- `Value Chain` — ore → DRI/HBI → green steel price build-up
- `Revenue Model` — 900 Mt × all scenarios
- `Profit Split` — 70/30 P&L with comparison to today's model
- `SIDS H2 Economics` — 200% overbuild + SRD de-risking → LCOH
- `SIDS Nation Table` — all 37 nations with H₂ potential and revenue share
- `Sensitivity` — scenario matrix + one-at-a-time ±20% sweeps
- `Unit Tests` — 6 automated PASS/FAIL checks

---

## Repository Contents

```
australia-sids-green-iron-alliance/
├── docs/                         # Policy documents
│   ├── 01_Executive_Summary.md
│   ├── 02_Full_Briefing_Document.md
│   ├── 03_Economic_Model_Summary.md
│   ├── 04_Australia_Benefit_Analysis.md
│   ├── 05_SIDS_Equity_&_Revenue_Share.md
│   └── 06_Policy_Roadmap.md
├── models/
│   ├── SRD_Green_Iron_900Mt_Model.xlsx   # Main integrated model
│   ├── sensitivity_scenarios.xlsx
│   └── generate_green_iron_models.py
├── data/
│   ├── iron_ore_prices_2026.csv
│   ├── green_steel_premiums.csv
│   └── sids_h2_cost_assumptions.csv
├── presentations/
│   └── Minister_Briefing_10min.pptx
├── src/
│   └── lsr_green_iron_integration.py
├── images/
├── README.md
├── LICENSE
├── CITATION.cff
└── CHANGELOG.md
```

---

## Companion Repositories

| Repo | Description |
|---|---|
| [srd-barbados](https://github.com/stevenbrandon88/srd-barbados) | Pilot nation — full Monte Carlo audit trail |
| [srd-alliance](https://github.com/stevenbrandon88/srd-alliance) | 42-nation model set (Pacific + CARICOM) |
| [LSR-NCC-Replication](https://github.com/stevenbrandon88/LSR-NCC-Replication) | Scientific foundation — LSR 27.8 OR evidence base |

---

## Quick Start

1. Download [`SRD_Green_Iron_900Mt_Model.xlsx`](models/SRD_Green_Iron_900Mt_Model.xlsx)
2. Open in Excel — all blue cells are editable inputs
3. Adjust the `Assumptions` sheet for your scenario
4. All 9 sheets recalculate automatically
5. Unit Tests sheet confirms model integrity (all 6 checks should show ✓ PASS)

---

## Citation

Steven Brandon, *Australia–SIDS Green Iron Alliance: Sovereign Resilience Debt, 200% Renewable Overbuild & 9.5× Value Creation from Australian Iron Ore*, GitHub repository, March 2026.
See [`CITATION.cff`](CITATION.cff) for full citation metadata.

---

## License

MIT — open for government, academic, and commercial use. See [`LICENSE`](LICENSE).

> **Important:** Modelled estimates are for scenario planning purposes. Replace with government-endorsed data before formal submissions or negotiations.
