# Literature Review

| Path | Contents |
|---|---|
| `references.bib` | BibTeX entry for every source; also used by the final report |
| `lna_survey.csv` | Published LNA performance, one row per design |
| `notes/` | One note per important paper |
| `pdfs/` | Local PDFs, ignored by git (copyright) |

## Topics and search strings

**A. Wideband LNA topologies** (Phase 1)
- `"low noise amplifier" AND (SiGe OR BiCMOS OR HBT) AND (wideband OR broadband)`
- `LNA AND ("inductive degeneration" OR "resistive feedback" OR "noise cancelling") AND cascode`

**B. LLMs for analog/RF design** (Phase 2)
- `("large language model" OR LLM) AND ("analog circuit" OR RF) AND (sizing OR design OR optimization)`

**C. Classical sizing optimizers** (Phase 2 baseline)
- `("Bayesian optimization" OR "genetic algorithm") AND "analog circuit" AND sizing`

## Synthesis

### A. Topologies

| Topology | Strengths | Weaknesses | Fit for this project | Keys |
|---|---|---|---|---|
| Inductively degenerated cascode | | | | |
| Resistive feedback | | | | |
| Noise cancelling | | | | |
| Two-stage | | | | |

### B. LLM-based design: methods and gaps

### C. Classical optimizer chosen as baseline
