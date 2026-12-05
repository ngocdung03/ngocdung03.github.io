---
order: 2
title: "CanAttend — Multi-Cancer Risk and Survival"
subtitle: "A transformer model for multi-task survival analysis across 10 cancer types, designed as a clinical decision-support application."
period: "2024 – 2026"
org: "MoAdata"
summary: "Attention-based multi-task survival model for 10 cancer types on KCPS-II and SEER, with 5/10/15-year horizons and an interactive decision-support application."
tech: ["PyTorch", "Attention", "Multi-task learning", "IPCW C-index", "Streamlit"]
repo: "https://github.com/ngocdung03/CanAttend"
---

Cancer risk is usually modelled one cancer at a time. CanAttend predicts risk for
10 cancer types at once, sharing a representation across related outcomes, and
uses attention over patient features to show which covariates drive an
individual prediction.

## Two prediction modes

- **Development risk** for people without cancer, on the Korean Cancer
  Prevention Study II (KCPS-II).
- **Post-diagnosis survival** for patients, on SEER.

## Evaluation

- 5, 10 and 15-year horizons, evaluated by the IPCW C-index with competing
  events.
- Baselines: DeepSurv, DeepHit and Random Survival Forest.
- Best-in-panel discrimination for lung, prostate, liver and kidney cancer.
- Attention analysis surfaced biomarker interactions (creatinine clearance rate,
  lipid profile).

## Decision support

The model is designed as an interactive clinical decision-support application
with interpretable risk and survival trajectories:
[canattend.streamlit.app](https://canattend.streamlit.app).
