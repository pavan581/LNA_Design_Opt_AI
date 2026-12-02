# LLM-Assisted Design and Optimization of a Low-Noise Amplifier Using Open-Source EDA Tools

## ⚪ To Do

### Manual: hand calculations and topology choice

  - tags: [phase1-manual, design]
  - priority: high
  - workload: Hard
  - steps:
      - [ ] Choose topology and justify (bandwidth is ~33% fractional)
      - [ ] Device characterization: fT, gm/Id, NFmin vs bias
      - [ ] Bias point and device sizing for noise + gain
      - [ ] Input matching network (simultaneous noise/power match)
      - [ ] Output matching / load network
      - [ ] Document all calculations in design/manual/
    ```md
    No AI used in Phase 1. Keep a time log so effort can be compared with the AI flow.
    ```

### Manual: schematic simulation and tuning

  - tags: [phase1-manual, sim]
  - priority: high
  - workload: Hard
  - steps:
      - [ ] Enter schematic and run S-param / noise sims
      - [ ] Tune to meet all specs
      - [ ] Stability check
      - [ ] Linearity check
      - [ ] PVT corner and temperature sweep
      - [ ] Monte Carlo (if PDK supports it)

### Manual: freeze baseline

  - tags: [phase1-manual, milestone]
  - priority: high
  - workload: Easy
  - steps:
      - [ ] Save final netlist and metrics JSON to results/manual/
      - [ ] Record total hours and number of simulation runs
      - [ ] git tag manual-baseline-v1
    ```md
    Once tagged, the manual design is not changed. All AI results are compared against this tag.
    ```

### Build reusable testbenches and metric extraction

  - tags: [sim, scripts, phase1-manual]
  - priority: high
  - workload: Hard
  - defaultExpanded: false
  - steps:
      - [ ] S-parameter testbench (S11, S21, S22, S12)
      - [ ] Noise testbench (NF, NFmin)
      - [ ] Stability (K / mu) calculation
      - [ ] Linearity testbench (P1dB / IIP3)
      - [ ] DC operating point / power report
      - [ ] Python script: run sim -> parse -> metrics JSON + pass/fail vs specs
      - [ ] Plotting script for standard figures
    ```md
    Shared by BOTH the manual and AI flows so the comparison is fair.
    This script is also the "tool" the LLM will call in the optimization loop.
    ```

### Layout and post-layout verification

  - tags: [layout, stretch, phase1-manual]
  - priority: medium
  - workload: Extreme
  - defaultExpanded: false
  - steps:
      - [ ] Layout of the better design in KLayout
      - [ ] DRC / LVS
      - [ ] Parasitic extraction and post-layout re-simulation

### AI: design the LLM-in-the-loop framework

  - tags: [phase2-ai, llm, scripts]
  - priority: high
  - workload: Extreme
  - steps:
      - [ ] Define loop: LLM proposes topology/params -> netlist -> ngspice -> metrics -> feedback to LLM
      - [ ] Define parameter bounds and netlist template
      - [ ] Structured LLM output (JSON) with validation of values
      - [ ] Log every prompt, response, netlist and metric set (ai/logs/)
      - [ ] Stop criteria (spec met, iteration budget, convergence)
      - [ ] Pin model name/version and temperature for reproducibility
    ```md
    Keep the manual design hidden from the LLM to avoid leakage; give it only specs, PDK info and tool access.
    ```

### AI: LLM-assisted design from specs

  - tags: [phase2-ai, llm, design]
  - priority: high
  - workload: Hard
  - steps:
      - [ ] Prompt LLM for topology selection and initial hand calcs
      - [ ] Check LLM calculations for errors / hallucinations and log them
      - [ ] Generate initial netlist and simulate

### AI: LLM-driven optimization

  - tags: [phase2-ai, llm, optimization]
  - priority: high
  - workload: Hard
  - steps:
      - [ ] Run optimization loop until specs met or budget exhausted
      - [ ] Repeat runs (e.g. 5 seeds) to measure consistency
      - [ ] Compare with a classical optimizer (e.g. Bayesian opt) on same testbench
      - [ ] Try LLM-optimizing the manual baseline as a second experiment
      - [ ] PVT / Monte Carlo verification of the final AI design
      - [ ] Save results to results/ai/

### Compare manual vs AI designs

  - tags: [phase3-compare, analysis]
  - priority: high
  - workload: Normal
  - steps:
      - [ ] Spec table: G, NF, S11, S22, K, IIP3, power (manual vs AI vs classical optimizer)
      - [ ] Overlay plots: S21, NF, S11 over 5-10 GHz
      - [ ] Effort metrics: wall-clock time, # sims, # LLM calls, token cost
      - [ ] Robustness: corner/MC yield
      - [ ] Qualitative: where the LLM helped, where it failed
      - [ ] FoM comparison against literature

### Review the impact of LNA with HermesPy

  - priority: low
  - workload: Hard
  - defaultExpanded: false

## 🔵 In Progress

### Freeze the full specification

  - tags: [phase0-setup, specs]
  - priority: high
  - workload: Easy
  - defaultExpanded: true
  - steps:
      - [x] Gain S21 >= 20 dB across 6.0-8.4 GHz (define flatness, e.g. +/-1 dB)
      - [x] NF < 3 dB across the band
      - [x] Input match S11 < -10 dB
      - [x] Output match S22 < -10 dB
      - [x] Unconditional stability K > 1 (or mu > 1) from DC to well above band
      - [ ] Linearity target (IIP3 and/or P1dB)
      - [ ] Power budget and supply voltage
      - [ ] Corners / temperature to verify against
      - [ ] Write specs to docs/specs.yaml

### Select technology and toolchain

  - tags: [phase0-setup, tools]
  - priority: high
  - workload: Normal
  - steps:
      - [ ] Decide IC (PDK) vs discrete/board-level (S-parameter device models)
      - [ ] Evaluate IHP SG13G2 (SiGe HBT, high fT) vs SKY130 / GF180 for 6-8.4 GHz NF
      - [x] Pick simulator: ngspice (and/or Xyce); schematic: xschem or Qucs-S
      - [x] Install PDK + tools (consider IIC-OSIC-TOOLS container)
      - [ ] Record exact tool and PDK versions in docs/
    ```md
    Recommendation: IHP SG13G2 (open-source 130 nm SiGe BiCMOS). Its HBTs make NF < 3 dB and 20 dB gain at ~8 GHz realistic.
    SKY130 MOSFETs have limited fT for this band; meeting the spec there is much harder.
    ```

### Literature review

  - tags: [phase0-setup, research]
  - priority: medium
  - workload: Normal
  - steps:
      - [ ] Wideband LNA topologies (inductive-degeneration cascode, resistive feedback, noise-cancelling, two-stage)
      - [ ] Survey published LNAs in 6-8.4 GHz band (table of G, NF, S11, power, technology)
      - [ ] LLM-for-analog/RF-design papers (LLM-in-the-loop sizing, agents)
      - [ ] Classical sizing optimizers (Bayesian opt, GA) as baselines

## 🟢 Done

### Set up project folder structure

  - tags: [phase0-setup]
  - priority: medium
  - workload: Easy
  - steps:
      - [x] Create design/, design/manual/, sim/, results/, docs/
      - [x] Create .gitignore and VS Code workspace
      - [x] Create project tracking board

### PDK Installation and Setup

  - tags: [phase0-setup]
  - workload: Hard
  - defaultExpanded: false

## 🟡 Backlog

### Write final report

  - tags: [phase4-report, docs]
  - priority: medium
  - workload: Hard
  - steps:
      - [ ] Introduction and motivation
      - [ ] LNA theory and topology rationale
      - [ ] Manual design flow and results
      - [ ] LLM-assisted flow, prompts and loop architecture
      - [ ] Comparison and discussion (strengths, failure modes, hallucinations)
      - [ ] Conclusions and future work
    ```md
    Report structure follows the project phases. Pull all figures from results/ via scripts, not screenshots.
    ```

### Prepare presentation and demo

  - tags: [phase4-report, docs]
  - priority: low
  - workload: Normal
  - steps:
      - [ ] Slide deck
      - [ ] Live or recorded demo of the LLM optimization loop

