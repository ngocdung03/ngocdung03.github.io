---
order: 1
title: "CHORALE — Cross-Vendor Liver Fibrosis Staging"
subtitle: "3D multi-parametric MRI staging and segmentation evaluated on a scanner vendor unseen in development."
period: "2026"
org: "MICCAI 2026 CARE-Liver challenge"
summary: "Liver fibrosis staging and liver segmentation from 3D multi-parametric MRI with missing sequences; unseen-vendor AUC 0.8334 for cirrhosis detection, scored by the challenge organisers."
tech: ["PyTorch", "nnU-Net", "3D MRI", "Radiomics", "Domain generalization", "Docker"]
---

Cross-vendor domain shift is where medical imaging models quietly stop working.
CHORALE was built for the MICCAI 2026 CARE-Liver challenge and evaluated by the
challenge organisers on splits for which I never held labels, including a
scanner vendor absent from the training data.

## Results

- **Held-out unseen-vendor AUC 0.8334** for cirrhosis detection.
- Liver segmentation **Dice 0.9332 in-domain / 0.9409 on the unseen vendor**.
- Submitted as GPU Docker containers to the official leaderboard, which scored
  both splits; 460 training / 280 test cases.

## Pipeline

- Inputs: T1, T2, DWI and GED1–4, with sequences missing for some patients.
- nnU-Net segmentation and a TotalSegmentator region of interest.
- ShaSpec shared-specific fusion, so the model tolerates missing modalities.
- Radiomics with a gradient-boosting ensemble, ordinal staging heads, and
  Optuna tuning.

## Generalization study

A leave-one-vendor-out study, with documented negative results for
domain-adversarial training, style alignment and mutual learning. The same
problem — combining models across acquisition devices from several centres —
carries over to the fundus-grading work under review at ISBI 2027.
