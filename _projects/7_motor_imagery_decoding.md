---
layout: page
title: Motor Imagery Decoding
description: Decoding imagined left- and right-hand movements from EEG, comparing classical machine learning with deep learning across subjects.
img: assets/img/project_motor_imagery.jpg
importance: 4
category: open-source
permalink: /projects/motor-imagery-decoding/
---

<div class="project-meta">
  <span><i class="fa-solid fa-calendar"></i> April – May 2026</span>
  <span><i class="fa-brands fa-github"></i> Open code</span>
  <span><i class="fa-solid fa-brain"></i> PhysioNet EEGBCI · 10 subjects · 450 trials</span>
</div>

<a href="https://github.com/tiagosoutorocha-neuro/Neuromotor_EEG_ML_DL_Decoding" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-dark" style="font-size: 0.75rem; padding: 3px 10px; border-radius: 4px;">CODE (GITHUB)</a>

#### Overview

Can an algorithm tell whether a person is imagining opening and closing the **left** or the **right** hand, when it is tested on people it has never seen? Motor imagery is a classic paradigm for brain–computer interfaces, and decoding it across subjects is hard because brains, and how well people perform the task, differ.

This project builds a complete EEG pipeline in MNE-Python and compares classical machine learning with deep learning on the same data, under validation that never lets a subject appear in both training and test data.

#### Data

- **Dataset:** the [EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/) (EEGBCI, PhysioNet), recorded with the BCI2000 system ([Schalk et al., 2004](https://doi.org/10.1109/TBME.2004.827072)).
- **Subset:** 10 subjects drawn reproducibly from the 109 available, runs 4, 8 and 12 (imagined left versus right hand), 160 Hz.
- **Trials:** 450 epochs of 4 s after the cue, perfectly balanced (225 per class).

#### Pipeline

- **Preprocessing:** 21 channels over the sensorimotor cortex (FC, C and CP rows), common average reference, notch and band-pass filtering for the mu and beta rhythms, ICA fitted per subject with automatic component labelling (ICLabel), and a time-frequency check of the expected contralateral ERD/ERS pattern at C3 and C4.
- **Representations:** band power (mu, low beta, high beta), variance, Hjorth parameters and spectral entropy per channel; CSP and filter-bank CSP; SPoC and Riemannian tangent space; short-time Fourier spectrograms; and a 3×5 topographic grid.
- **Models:** Naive Bayes, k-nearest neighbours, logistic regression, linear and RBF SVM, Random Forest, an MLP, a 2D CNN over spectrograms and a 3D CNN combining space, time and frequency.
- **Also tested:** PCA, LDA and feature selection; class balancing (SMOTE and undersampling) in an induced-imbalance scenario; voting ensembles; and confidence-based rejection.

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/motor-imagery/pipeline.jpg' | relative_url }}" alt="Pipeline from data download to the input of the machine learning and deep learning models" data-zoomable>
  <figcaption>From reproducible download and preprocessing to the data consolidation and the inputs of the machine learning and deep learning models.</figcaption>
</figure>

#### Validation

All experiments use GroupKFold (5 folds) and leave-one-subject-out validation, with a check in every fold that no subject is in both training and test data. Scaling and dimensionality reduction are fitted on the training folds only. Sanity checks include a dummy classifier, a permutation test, and a demonstration of leakage: ignoring the subject grouping inflated accuracy by 10 to 25 percentage points.

#### Key findings

- **Best model:** k-nearest neighbours on per-channel, RMS-normalised features with LDA reached **0.598 accuracy** across subjects, statistically above chance (permutation test). Logistic regression (0.596) and an RBF SVM (0.582) were practically tied.
- **Deep learning did not beat classical machine learning** with 450 trials from 10 subjects: the MLP and the CNNs stayed below the best classical models.
- **Ensembles did not help** (0.555 hard voting, 0.546 soft voting), because the best models fail on the same difficult subjects.
- **Rejection trades coverage for reliability:** accepting only confident predictions (threshold 0.60) kept about 55% of trials with about 68% accuracy, useful when abstaining is safer than a wrong command.
- **The bottleneck is the person, not the model.** Half of the subjects were decodable on their own data and half were not ("BCI literacy"), and how decodable a subject was on their own data predicted cross-subject performance on them (Spearman ρ = 0.91).

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/motor-imagery/fold_variance.jpg' | relative_url }}" alt="Fold-to-fold variance of accuracy, F1, ROC AUC and balanced accuracy for the six final models" data-zoomable>
  <figcaption>Fold-to-fold variation of the six final models (each box: 5 folds). Dashed line: chance level.</figcaption>
</figure>

An accuracy near 0.60 across subjects is not a failure of the pipeline: it is consistent with the literature for cross-subject motor imagery with few subjects. The value of the project lies in a strict anti-leakage design, a systematic map of representations, models and strategies, and the finding that individual differences, rather than model choice, limit performance.

#### Next steps

Use all 109 subjects, add individual calibration and transfer learning (Euclidean or Riemannian alignment, pre-trained networks), test architectures designed for EEG such as EEGNet, and add connectivity and complexity features.

#### Code

[**github.com/tiagosoutorocha-neuro/Neuromotor_EEG_ML_DL_Decoding**](https://github.com/tiagosoutorocha-neuro/Neuromotor_EEG_ML_DL_Decoding)

#### References

- Goldberger, A. L. et al. (2000). PhysioBank, PhysioToolkit, and PhysioNet: components of a new research resource for complex physiologic signals. _Circulation_, 101, e215–e220. [https://doi.org/10.1161/01.CIR.101.23.e215](https://doi.org/10.1161/01.CIR.101.23.e215)
- Schalk, G., McFarland, D. J., Hinterberger, T., Birbaumer, N., & Wolpaw, J. R. (2004). BCI2000: a general-purpose brain-computer interface (BCI) system. _IEEE Transactions on Biomedical Engineering_, 51, 1034–1043. [https://doi.org/10.1109/TBME.2004.827072](https://doi.org/10.1109/TBME.2004.827072)
- EEG Motor Movement/Imagery Dataset, version 1.0.0. PhysioNet. [https://physionet.org/content/eegmmidb/1.0.0/](https://physionet.org/content/eegmmidb/1.0.0/)
