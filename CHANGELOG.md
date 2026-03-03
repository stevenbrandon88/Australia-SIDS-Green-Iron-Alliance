# Changelog

All notable changes to the Australia–SIDS Green Iron Alliance model and documentation are recorded here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.0.0] — 2026-03-03

### Added
- Initial release of `SRD_Green_Iron_900Mt_Model.xlsx` — 9-sheet integrated financial model, 159 live formulas, zero errors
- Full repo structure: `docs/`, `models/`, `data/`, `presentations/`, `src/`, `images/`
- `docs/01_Executive_Summary.md` — 2-page ministerial briefing
- `docs/02_Full_Briefing_Document.md` — complete 10-page policy paper
- `docs/03_Economic_Model_Summary.md` — 900 Mt table with 30/70 profit split
- `docs/04_Australia_Benefit_Analysis.md` — strategic case vs raw ore to China
- `docs/05_SIDS_Equity_Revenue_Share.md` — island ownership and revenue model
- `docs/06_Policy_Roadmap.md` — phased implementation plan
- `README.md` — full project overview with companion repo links
- `LICENSE` — MIT
- `CITATION.cff` — academic citation metadata
- 70/30 Australia/SIDS profit split model (SIDS equity via UN climate-diversification grants)
- 200% solar overbuild + SRD de-risking → LCOH $2.80–4.50/kg sensitivity analysis
- All 37 SIDS nations covered (17 Pacific Islands Forum + 20 CARICOM)
- Unit tests: 6 automated PASS/FAIL checks including 9.5× multiplier and 70/30 split verification

### Model version history
- `v1.0` — baseline 900 Mt green steel scenario, March 2026 prices

---

## [Unreleased]

### Planned
- `sensitivity_scenarios.xlsx` — standalone sensitivity workbook
- `generate_green_iron_models.py` — Python generator script for per-nation models
- `data/` CSV files — iron ore prices, green steel premiums, SIDS H₂ cost assumptions
- `presentations/Minister_Briefing_10min.pptx` — 10-slide ministerial deck
- `src/lsr_green_iron_integration.py` — LSR accreditation integration module
- Monte Carlo stress-testing (extending srd-barbados methodology)
- SSRN working paper submission
- Per-nation model variants (extending srd-alliance generator)
