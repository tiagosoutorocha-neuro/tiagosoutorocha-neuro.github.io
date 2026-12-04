---
layout: page
title: Explainable EEG Classifier for Alzheimer's Disease
description: An explainable machine learning pipeline that separates Alzheimer's disease from healthy controls with resting-state EEG in the BrainLat cohort.
img: assets/img/project_brainlat_xai.jpg
importance: 5
category: open-source
permalink: /projects/explainable-eeg-alzheimer/
---

<div class="project-meta">
  <span><i class="fa-solid fa-calendar"></i> April 2026</span>
  <span><i class="fa-brands fa-github"></i> Open code · NeuroComp</span>
  <span><i class="fa-solid fa-users"></i> BrainLat · 35 AD and 32 controls</span>
  <span><i class="fa-solid fa-trophy"></i> 2nd place, Best Work, 17th CCNEC</span>
</div>

<a href="https://github.com/neurocomp-nutes/BrainLat_dataset_Alzheimer_EEG" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-dark" style="font-size: 0.75rem; padding: 3px 10px; border-radius: 4px;">CODE (GITHUB)</a>
<a href="{{ '/assets/pdf/poster_rocha2026xai.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-dark" style="font-size: 0.75rem; padding: 3px 10px; border-radius: 4px;">POSTER (PDF)</a>

#### Overview

Can resting-state EEG separate people with Alzheimer's disease (AD) from healthy controls, and can we see _why_ a model decides as it does? This pipeline answers both with a compact set of spectral features, validation at the level of the participant, and explanations with SHAP. It is the code behind our work that won [2nd place for Best Work at the 17th CCNEC]({{ '/news/ccnec-17-awards/' | relative_url }}).

The data come from the [BrainLat](https://doi.org/10.1038/s41597-023-02806-8) dataset (Argentina and Chile, BioSemi 128 channels). The study was later extended to a second cohort in [EEG Beyond Demographics in AD]({{ '/projects/eeg-alzheimer-demographics/' | relative_url }}).

#### Pipeline

- **Preprocessing:** average reference, 0.5–45 Hz band-pass filter, EEG channels only, 4-s epochs and RMS normalisation per participant.
- **7 spectral features (Welch):** relative θ, α, β and γ power, the θ/α and θ/β ratios, and spectral entropy, all chosen from the literature on EEG slowing in AD.
- **Models:** Random Forest, SVM with an RBF kernel and XGBoost.
- **Validation:** leave-one-subject-out, with scaling fitted on the training set only and one decision per participant, from the mean probability of their epochs. Epochs of the same person are highly correlated, so letting them appear in both training and test data would inflate performance.
- **Sanity tests:** a permutation test with labels shuffled per participant, a leakage audit, a comparison with naive baselines and a check that each feature separates the groups (Cohen's d, Mann–Whitney U with Bonferroni correction).

#### Results

| Model         |   AUC | Sensitivity | Specificity |
| ------------- | ----: | ----------: | ----------: |
| Random Forest | 0.701 |       0.600 |       0.625 |
| SVM (RBF)     | 0.684 |       0.657 |       0.656 |
| XGBoost       | 0.662 |       0.600 |       0.531 |

Random Forest reached the best AUC, and the SVM the best balance between sensitivity and specificity.

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/brainlat-xai/confusion.jpg' | relative_url }}" alt="Confusion matrices of the three classifiers, leave-one-subject-out" data-zoomable>
  <figcaption>Confusion matrices of the three classifiers (leave-one-subject-out, one decision per participant).</figcaption>
</figure>

**What drives the decisions.** Aggregated over all folds, SHAP ranked relative θ power and the θ/α and θ/β ratios as the most important features, the classic EEG slowing pattern of neurodegeneration.

<div class="row">
  <div class="col-sm-6">
    <figure class="project-figure">
      <img src="{{ '/assets/img/projects/brainlat-xai/shap_importance.jpg' | relative_url }}" alt="Global SHAP importance of the seven features" data-zoomable>
      <figcaption>Global SHAP importance (mean |SHAP| ± SD across folds).</figcaption>
    </figure>
  </div>
  <div class="col-sm-6">
    <figure class="project-figure">
      <img src="{{ '/assets/img/projects/brainlat-xai/shap_summary.jpg' | relative_url }}" alt="SHAP summary plot of the seven features" data-zoomable>
      <figcaption>SHAP summary: points to the right increase the predicted probability of AD.</figcaption>
    </figure>
  </div>
</div>

**The model's probability tracks cognition.** The predicted probability of AD fell as cognitive scores rose, for the MoCA (ρ = −0.354, p = 0.010, n = 52) and the INECO Frontal Screening (ρ = −0.404, p = 0.003, n = 53). Errors were not random: controls classified as AD and patients classified as controls tended to have cognitive profiles closer to the other group.

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/brainlat-xai/cognition.jpg' | relative_url }}" alt="Predicted probability of AD against MoCA and IFS, and MoCA by outcome group" data-zoomable>
  <figcaption>Predicted probability of AD against MoCA (A) and IFS (B), MoCA by outcome group (C) and the distribution of probabilities (D).</figcaption>
</figure>

#### Limitations and next steps

Performance is moderate, the model uses only compact spectral features, some control recordings could not be loaded because a data file was missing, and the 0.5 decision threshold was not tuned. Natural extensions are connectivity and regional features, threshold tuning by clinical cost, harmonisation across sites and probability calibration.

#### Code

[**github.com/neurocomp-nutes/BrainLat_dataset_Alzheimer_EEG**](https://github.com/neurocomp-nutes/BrainLat_dataset_Alzheimer_EEG)

#### References

- Prado, P. et al. (2023). The BrainLat project, a multimodal neuroimaging dataset of neurodegeneration from underrepresented backgrounds. _Scientific Data_, 10, 889. [https://doi.org/10.1038/s41597-023-02806-8](https://doi.org/10.1038/s41597-023-02806-8)
