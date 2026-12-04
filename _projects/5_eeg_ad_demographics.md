---
layout: page
title: EEG Beyond Demographics in Alzheimer's Disease
description: What does resting-state EEG add to age, sex and education in Alzheimer's disease? Incremental value, confounding and transportability across two cohorts.
img: assets/img/project_eeg_ad.jpg
importance: 2
category: open-source
permalink: /projects/eeg-alzheimer-demographics/
---

<div class="project-meta">
  <span><i class="fa-solid fa-calendar"></i> November 2026</span>
  <span><i class="fa-brands fa-github"></i> Open code · v1.3.1 · MIT license</span>
  <span><i class="fa-solid fa-users"></i> 2 cohorts · BrainLat and ds004504</span>
  <span><i class="fa-solid fa-user-group"></i> With Sabrina Souto</span>
</div>

<a href="https://github.com/tiagosoutorocha-neuro/eeg-ad-demographics" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-dark" style="font-size: 0.75rem; padding: 3px 10px; border-radius: 4px;">CODE (GITHUB)</a>

#### Overview

This study asks whether resting-state EEG adds information about Alzheimer's disease (AD) **beyond age, sex and education**, whether that information **survives confounder control by design**, and whether a model trained on one cohort **works in another**.

It continues my work on explainable machine learning for AD detection from resting-state EEG in the BrainLat cohort, which won [2nd place for Best Work at the 17th CCNEC]({{ '/news/ccnec-17-awards/' | relative_url }}).

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/eeg-ad/study_design.jpg' | relative_url }}" alt="Study design: two cohorts, one harmonised EEG pipeline and three research questions" data-zoomable>
  <figcaption>Study design: two cohorts, one harmonised EEG pipeline and three research questions.</figcaption>
</figure>

#### Research questions

| Question                       | What is tested                                                                                                                                                                                             |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **RQ1. Incremental value**     | Does an EEG score add to age, sex and education? A logistic model with the demographics is compared with the same model plus the EEG score, in each cohort and in a pooled model with a cohort × EEG term. |
| **RQ2. Confounding by design** | Does the EEG still separate people who are alike? Patients and controls are compared only within groups made equal in education, age and sex: matched pairs, comparable pairs and overlap weights.         |
| **RQ3. Transportability**      | Does a model from one cohort work in the other? The model is trained on one cohort, frozen and applied once to the other, with discrimination (AUC) and calibration.                                       |

Exploratory and sensitivity analyses ask whether the EEG score tracks cognitive severity within AD (MoCA, MMSE) and whether the results depend on the feature set, the gamma band or the classifier (SVM, XGBoost).

#### Data

- **BrainLat** (Argentina and Chile, multicentre; BioSemi, 128 channels): 35 patients with AD and 32 healthy controls ([Prado et al., 2023](https://doi.org/10.1038/s41597-023-02806-8)). Access is granted by the BrainLat consortium under its data-use terms.
- **Greek cohort, OpenNeuro ds004504** (AHEPA hospital, Thessaloniki; 19 channels): 36 patients with AD and 29 healthy controls ([Miltiadous et al., 2023](https://doi.org/10.3390/data8060095); [dataset](https://doi.org/10.18112/openneuro.ds004504.v1.0.9)). Education was not recorded, and the frontotemporal dementia group was excluded by design because the question is AD versus controls.

#### Methods

- **One harmonised pipeline:** the 19 positions of the 10-20 system that exist in both cohorts, the same pass band and average reference, and non-overlapping 4-s epochs.
- **11 features per epoch:** relative θ, α, β and γ power, the θ/α and θ/β ratios, spectral entropy, phase locking (PLV) in θ, α and β, and broadband correlation, chosen from the most consistent resting-state EEG findings in AD ([Babiloni et al., 2021](https://doi.org/10.1002/alz.12311)).
- **EEG score:** a Random Forest (300 trees) trained with leave-one-subject-out validation, so each participant is scored by a model that never saw them.
- **Incremental value:** a likelihood-ratio test of the EEG score, with the p-value from a null bootstrap that re-runs the whole leave-one-subject-out procedure ([Höfling & Tibshirani, 2008](https://doi.org/10.1214/07-AOAS152)), and an E-value for the unmeasured education in the Greek cohort ([VanderWeele & Ding, 2017](https://doi.org/10.7326/M16-2607)).
- **Confounding by design:** 1:1 matching with a caliper ([Stuart, 2010](https://doi.org/10.1214/09-STS313)), overlap weights ([Li et al., 2018](https://doi.org/10.1080/01621459.2016.1260466)) and covariate-adjusted discrimination ([Janes & Pepe, 2008](https://doi.org/10.1093/aje/kwn099)).
- **Transportability:** AUC, calibration slope, calibration-in-the-large and Brier score of the frozen model in the other cohort ([Van Calster et al., 2019](https://doi.org/10.1186/s12916-019-1466-7); [Debray et al., 2015](https://doi.org/10.1016/j.jclinepi.2014.06.018)).
- **Reporting:** TRIPOD+AI ([Collins et al., 2024](https://doi.org/10.1136/bmj-2023-078378)).

#### Transparency and reproducibility

- **Pre-specified analysis.** The analysis plan fixes the features, model, seeds and the rules used to read each result. It was frozen before any Greek diagnosis was read, and the notebooks refuse to run if it changes.
- **Post hoc analyses are labelled as such.** Analyses decided after the results were seen (local recalibration, a hyperparameter grid that reports every configuration without choosing one, and an independent EEG score) each have their own frozen plan and never edit the original one.
- **Tested code.** Unit tests and an end-to-end run of all 14 notebooks on synthetic data. A reproduction check compares a new run with 546 numbers of the original analysis.
- **No participant data in the repository.** The Greek data are downloaded and checked file by file (SHA-256); only aggregated results are meant to be shared.

The article is in preparation, and its results will be added to this page once it is public.

#### Known limitations

The PLV is sensitive to volume conduction and to the reference ([Stam et al., 2007](https://doi.org/10.1002/hbm.20346)), and was kept to preserve the features of the earlier conference paper. With 35 to 36 patients with AD per cohort, calibration under transport is imprecise. Differences in equipment, original reference and artifact cleaning between the cohorts cannot be fully removed from the distributed files.

#### Code

[**github.com/tiagosoutorocha-neuro/eeg-ad-demographics**](https://github.com/tiagosoutorocha-neuro/eeg-ad-demographics)

#### References

- Babiloni, C. et al. (2021). Measures of resting state EEG rhythms for clinical trials in Alzheimer's disease: recommendations of an expert panel. _Alzheimer's & Dementia_, 17, 1528–1553. [https://doi.org/10.1002/alz.12311](https://doi.org/10.1002/alz.12311)
- Collins, G. S. et al. (2024). TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. _BMJ_, 385, e078378. [https://doi.org/10.1136/bmj-2023-078378](https://doi.org/10.1136/bmj-2023-078378)
- Debray, T. P. A. et al. (2015). A new framework to enhance the interpretation of external validation studies of clinical prediction models. _Journal of Clinical Epidemiology_, 68, 279–289. [https://doi.org/10.1016/j.jclinepi.2014.06.018](https://doi.org/10.1016/j.jclinepi.2014.06.018)
- Höfling, H., & Tibshirani, R. (2008). A study of pre-validation. _The Annals of Applied Statistics_, 2, 643–664. [https://doi.org/10.1214/07-AOAS152](https://doi.org/10.1214/07-AOAS152)
- Janes, H., & Pepe, M. S. (2008). Adjusting for covariates in studies of diagnostic, screening, or prognostic markers: an old concept in a new setting. _American Journal of Epidemiology_, 168, 89–97. [https://doi.org/10.1093/aje/kwn099](https://doi.org/10.1093/aje/kwn099)
- Li, F., Morgan, K. L., & Zaslavsky, A. M. (2018). Balancing covariates via propensity score weighting. _Journal of the American Statistical Association_, 113, 390–400. [https://doi.org/10.1080/01621459.2016.1260466](https://doi.org/10.1080/01621459.2016.1260466)
- Miltiadous, A. et al. (2023). A dataset of scalp EEG recordings of Alzheimer's disease, frontotemporal dementia and healthy subjects from routine EEG. _Data_, 8, 95. [https://doi.org/10.3390/data8060095](https://doi.org/10.3390/data8060095)
- Prado, P. et al. (2023). The BrainLat project, a multimodal neuroimaging dataset of neurodegeneration from underrepresented backgrounds. _Scientific Data_, 10, 889. [https://doi.org/10.1038/s41597-023-02806-8](https://doi.org/10.1038/s41597-023-02806-8)
- Stam, C. J., Nolte, G., & Daffertshofer, A. (2007). Phase lag index: assessment of functional connectivity from multi channel EEG and MEG with diminished bias from common sources. _Human Brain Mapping_, 28, 1178–1193. [https://doi.org/10.1002/hbm.20346](https://doi.org/10.1002/hbm.20346)
- Stuart, E. A. (2010). Matching methods for causal inference: a review and a look forward. _Statistical Science_, 25, 1–21. [https://doi.org/10.1214/09-STS313](https://doi.org/10.1214/09-STS313)
- Van Calster, B. et al. (2019). Calibration: the Achilles heel of predictive analytics. _BMC Medicine_, 17, 230. [https://doi.org/10.1186/s12916-019-1466-7](https://doi.org/10.1186/s12916-019-1466-7)
- VanderWeele, T. J., & Ding, P. (2017). Sensitivity analysis in observational research: introducing the E-value. _Annals of Internal Medicine_, 167, 268–274. [https://doi.org/10.7326/M16-2607](https://doi.org/10.7326/M16-2607)
