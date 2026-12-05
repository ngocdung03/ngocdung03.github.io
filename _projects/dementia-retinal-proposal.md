---
order: 4
title: "Retinal Imaging and AI for Dementia Risk Prediction"
subtitle: "Government-funded R&D project with a university hospital — study design and data access. No results are reported here."
period: "2026 – present"
org: "Mediage · government-funded R&D project"
summary: "Participating researcher on a dementia risk-prediction project combining retinal and carotid imaging with clinical data from a longitudinal aging cohort; proposed the study design and prepared the CLSA data-access application."
tech: ["Study design", "Multimodal deep learning", "Retinal imaging", "Survival analysis", "Cohort data"]
---

I am a participating researcher on a government-funded R&D project on
dementia risk prediction, carried out jointly with a university hospital. I
proposed the original research objectives and study design, which supported the
company's funding application, and prepared the content of the data-access
application to the Canadian Longitudinal Study on Aging (CLSA): study
objectives, requested variables, and the analysis plan for retinal imaging,
carotid ultrasound and longitudinal cognitive measures. The project combines
retinal and carotid imaging with clinical data, using survival models, causal
inference and multimodal architectures that tolerate missing inputs.

This page describes the study design. No results are reported here.

Dementia affects more than 55 million people worldwide, and the majority remain
undiagnosed until late symptomatic stages, by which point disease-modifying
intervention is substantially less effective. The diagnostic gold standards —
cerebrospinal-fluid biomarkers and PET imaging — are invasive, expensive, and
unavailable in community settings, which leaves population-scale early screening
without a practical instrument.

The retina is a plausible route to one. As a direct anatomical extension of the
central nervous system, it undergoes structural and vascular change that tracks
neurodegenerative processes in the brain, and non-mydriatic colour fundus
photography is already standard equipment in optometry clinics and population
cohorts, acquired in under two minutes without pharmacological dilation.

## The setting

The proposal is built around the Canadian Longitudinal Study on Aging, whose
Comprehensive Cohort of roughly 30,000 participants undergoes deep clinical
assessment at eleven standardised sites, including fundus photography,
neuropsychological testing, biospecimens, and cardiometabolic measures, with
incident dementia confirmed longitudinally against ICD-10.

One constraint shapes every methodological choice: the CLSA deliberately collects
no optical coherence tomography, favouring throughput and cross-site
standardisation. All retinal data are therefore standard 2D colour photographs,
and any proposed method has to work from those alone.

## What the proposal specifies

- Three candidate pipelines, compared rather than assumed: **multimodal
  intermediate fusion** of image features with clinical metadata, **two-step
  machine-to-machine transfer** followed by risk prediction, and
  **segmentation-guided prediction** through vascular structures.
- An **image-quality screening stage**, since undilated photography acquired
  across eleven sites varies in quality in ways that would otherwise be learned
  as signal.
- An evaluation framework treating discrimination and calibration separately,
  consistent with the time-to-event framing that incident dementia requires.

The design draws on published work applying deep learning to CLSA fundus images,
where photographs alone explained 9.3% of variance in global cognition and
metadata fusion raised that to 22.4% — a result that sets realistic expectations
for what standard colour photography can carry, and motivates the emphasis on
fusion over image-only modelling.
