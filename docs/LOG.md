# Project Log

Design decisions, spec changes, key results and problems. Tasks live in [`LNA_project.kanban.md`](LNA_project.kanban.md); current spec values live in [`specs.yaml`](specs.yaml).

## Open questions

- [ ] **Remaining specs:** supply voltage, power, corners and temperature range.

## Entries

### L-002 | 2026-11-16 | `DECISION` | Technology: IHP SG13G2

- **What:** PDK Installation and project setup.
- **Other targets:** Marked `proposed` in `specs.yaml`.
- **Rationale:** High-fT HBTs suit the gain and NF targets at 6-8.4 GHz. Not yet backed by simulation.
- **AI involvement:** Assistance in project setup and proposed specs.

### L-001 | 2026-11-12 | `SPEC` | Initial specification (v0.1, not frozen)

- **Fixed:** 6.0-8.4 GHz, S21 >= 20 dB, NF < 3 dB, 50 ohm reference.
- **Decision:** Use the open-source IHP SG13G2 130 nm SiGe BiCMOS PDK.
- **AI involvement:** N/A


**How to use**
- Add new entries at the top of **Entries**, numbered in sequence (`L-001`, `L-002`, ...).
- Don't rewrite old entries. If a decision changes, add a new entry and mark the old one `Superseded by L-xxx`.
- Types: `DECISION`, `SPEC`, `RESULT`, `ISSUE`, `NOTE`.
- For results, record the git commit, spec version and tool/PDK versions.
- Mark any AI involvement, so the manual and LLM-assisted flows stay separable.

## Entry template

```md
### L-xxx | YYYY-MM-DD | `TYPE` | Short title

- **Decision / What:**
- **Rationale:**
- **Alternatives:**
- **Evidence:** (sim file, plot, reference, commit)
- **Impact:** (specs, schedule, other blocks)
- **AI involvement:** None / describe
```
