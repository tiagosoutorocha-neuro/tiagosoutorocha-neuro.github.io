---
layout: news
title: "Three open-source research repositories"
date: 2026-12-04 09:00:00-0300
permalink: /news/open-source-repositories/
summary: >-
  I released the code of three studies on GitHub: a connectome analysis of the _Drosophila_ optic lobe, a two-cohort
  test of what resting-state EEG adds to demographics in Alzheimer's disease, and a comparison of machine learning and
  deep learning for decoding motor imagery from EEG.
images:
  - src: news/repos-cover.jpg
    caption: "Connectomics · EEG in Alzheimer's disease · Motor-imagery decoding"
hide_gallery: true
links:
  - label: CONNECTOME CODE
    url: https://github.com/tiagosoutorocha-neuro/flywire-optic-lobe-tm1-dm3-tmy
  - label: EEG–AD CODE
    url: https://github.com/tiagosoutorocha-neuro/eeg-ad-demographics
  - label: MOTOR IMAGERY CODE
    url: https://github.com/tiagosoutorocha-neuro/Neuromotor_EEG_ML_DL_Decoding
---

I made the code of three of my studies openly available on GitHub. Each repository documents, step by step, how to rebuild the analysis from public data, from the download to the final figures and tables, with fixed random seeds so that the results can be checked and reused.

#### 1. Does wiring predict function? A connectome study of the _Drosophila_ optic lobe

[**flywire-optic-lobe-tm1-dm3-tmy**](https://github.com/tiagosoutorocha-neuro/flywire-optic-lobe-tm1-dm3-tmy)

Connectomes map every synapse of a brain, but how much of a neuron's function can be read from its wiring alone? I modelled a visual circuit of the fruit fly from the [FlyWire](https://doi.org/10.1038/s41586-024-07558-y) whole-brain connectome (FAFB v783): **775 Tm1** input neurons, **1,276 Dm3** interneurons and **2,598 TmY** neurons of the right optic lobe.

- **A one-way, layered circuit.** As a directed graph weighted by synapse counts, the circuit is strongly asymmetric (asymmetry index 0.93; only 8.2% of connections reciprocated).
- **Motifs beyond chance.** Against a null model that preserves cell types and degrees, the feedforward loop Tm1 → Dm3 → TmY with a direct Tm1 → TmY shortcut is strongly over-represented (z = 278.9).
- **Input geometry predicts orientation.** The spatial layout of each neuron's Tm1 inputs predicted the preferred orientation axis of **6 of 6** key cell types, as anticipated by theory ([Seung, 2024](https://doi.org/10.1038/s41586-024-07953-5)).
- **But not selectivity.** In a connectome-constrained model, treating glutamate as inhibitory changed orientation selectivity, while the preferred axis moved by at most 2°. Wiring predicts _what_ orientation a neuron prefers, but not _how selective_ it is.

<figure class="project-figure">
  <img src="{{ '/assets/img/news/repos-flywire-brain.jpg' | relative_url }}" alt="Tm1, Dm3 and TmY neurons drawn in the Drosophila brain, frontal view" data-zoomable>
  <figcaption>Sample Tm1, Dm3 and TmY neurons (real FlyWire skeletons) in the whole fly brain, frontal view.</figcaption>
</figure>

#### 2. What does resting-state EEG add to demographics in Alzheimer's disease?

[**eeg-ad-demographics**](https://github.com/tiagosoutorocha-neuro/eeg-ad-demographics) · with Sabrina Souto

This study asks whether resting-state EEG adds information about Alzheimer's disease (AD) **beyond age, sex and education**, whether that information **survives confounder control by design**, and whether a model trained on one cohort **transfers to another**.

- **Two cohorts, one pipeline.** [BrainLat](https://doi.org/10.1038/s41597-023-02806-8) (Argentina and Chile, 128 channels) and the Greek cohort [ds004504](https://doi.org/10.18112/openneuro.ds004504.v1.0.9) (19 channels), AD and cognitively normal controls only, with the same 11 spectral and connectivity features on the 19 shared 10-20 positions and a Random Forest validated leave-one-subject-out.
- **Pre-specified analysis.** The analysis plan was frozen before any Greek diagnosis was read, and the notebooks refuse to run if it changes. Later analyses are kept as separately labelled _post hoc_ amendments.
- **Built to be checked.** Unit tests and an end-to-end run on synthetic data, a TRIPOD+AI checklist, and a reproduction check that compares a new run with 546 numbers of the original one. No participant data are stored in the repository.

<figure class="project-figure">
  <img src="{{ '/assets/img/news/repos-eeg-ad-design.jpg' | relative_url }}" alt="Study design: two cohorts, one harmonised EEG pipeline and three research questions" data-zoomable>
  <figcaption>Study design: two cohorts, one harmonised EEG pipeline and three research questions.</figcaption>
</figure>

#### 3. Decoding motor imagery from EEG: machine learning vs deep learning

[**Neuromotor_EEG_ML_DL_Decoding**](https://github.com/tiagosoutorocha-neuro/Neuromotor_EEG_ML_DL_Decoding)

Can an algorithm tell whether a person is imagining moving the left or the right hand, when it is tested on people it has never seen? Using 10 subjects of the [EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/) (PhysioNet), I built a full MNE-Python pipeline (21 sensorimotor channels, artifact removal with ICA and ICLabel) and compared six classical classifiers on several feature sets (band power, Hjorth parameters, entropy, CSP, filter-bank CSP, Riemannian) with an MLP and 2D and 3D convolutional networks. No subject ever appears in both training and test data.

- **Best model:** k-nearest neighbours on per-channel, RMS-normalised features with LDA reached **0.598 accuracy** across subjects, above chance in a permutation test.
- **Deep learning did not beat classical machine learning** with 450 trials from 10 subjects.
- **The bottleneck is the person, not the model.** How decodable a subject was on their own data predicted how well the cross-subject models worked on them (Spearman ρ = 0.91).

<figure class="project-figure">
  <img src="{{ '/assets/img/news/repos-neuromotor-pipeline.jpg' | relative_url }}" alt="Pipeline from data download to the input of the machine learning and deep learning models" data-zoomable>
  <figcaption>Pipeline: reproducible download, preprocessing per recording, data consolidation and the inputs of the models.</figcaption>
</figure>

All three repositories are public, and the FlyWire and EEG–AD code is released under the MIT license.
