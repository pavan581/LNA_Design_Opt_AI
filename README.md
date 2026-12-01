# LLM-Assisted Design and Optimization of a Low-Noise Amplifier Using Open-Source EDA Tools

Design of a 6–8.4 GHz low-noise amplifier (LNA) in the open-source IHP SG13G2 SiGe BiCMOS process, done twice:

1. **Manual design**: hand calculations and simulation, with no AI assistance.
2. **LLM-assisted design**: an LLM designs and optimizes the LNA from the same specs, with simulator results fed back in a loop.

The two designs are then compared on performance, robustness and design effort.

## Key specifications

| Parameter | Target |
|---|---|
| Frequency band | 6.0 – 8.4 GHz |
| Gain (S21) | ≥ 20 dB |
| Noise figure | < 3 dB |
| Reference impedance | 50 Ω |
| Stability | Unconditionally Stable (K>1)|

The full specification, including matching, stability, linearity and power targets, is in [`docs/specs.yaml`](docs/specs.yaml). That file is the single source of truth for both design flows.

## Repository layout

```
docs/          Documentation, Specifications, and project tracking
design/
  manual/      Manual (non-AI) design: hand calculations, schematics
results/       Simulation outputs, metrics and plots
scripts/       Simulation automation, metric extraction, plotting
sim/           Testbenches and netlists
```

## Tools

- **PDK:** IHP SG13G2 (open source)
- **Simulator:** ngspice
- **Schematic entry:** xschem / Qucs-S
- **Layout:** KLayout

## Project tracking

Tasks are tracked in [`docs/LNA_project.kanban.md`](docs/LNA_project.kanban.md). Open it in VS Code with the [Markdown Kanban](https://marketplace.visualstudio.com/items?itemName=holooooo.markdown-kanban) extension.

## Status

[12.11.26] Phase 0: setup and specification.
