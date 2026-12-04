---
layout: news
title: "Open code: what does EEG add to demographics in Alzheimer's disease?"
date: 2026-11-30 09:00:00-0300
permalink: /news/eeg-alzheimer-demographics-code/
summary: >-
  With Sabrina Souto, I released the analysis code of a two-cohort study on whether resting-state EEG adds information
  about Alzheimer's disease beyond age, sex and education.
images:
  - src: news/eeg-ad-cover.jpg
    caption: "Two cohorts, one harmonised EEG pipeline, three research questions"
hide_gallery: true
cover: project_eeg_ad.jpg # card picture; the carousel uses the image above
links:
  - label: PROJECT PAGE
    url: /projects/eeg-alzheimer-demographics/
  - label: CODE
    url: https://github.com/tiagosoutorocha-neuro/eeg-ad-demographics
---

Together with **Sabrina Souto**, I made public the analysis code of our study **"What Does Resting-State EEG Add to Demographics in Alzheimer's Disease? Incremental Value, Confounding, and Transportability Across Two Cohorts"** (version 1.3.1, MIT license).

The study uses two cohorts, [BrainLat](https://doi.org/10.1038/s41597-023-02806-8) (Argentina and Chile) and the Greek OpenNeuro dataset [ds004504](https://doi.org/10.18112/openneuro.ds004504.v1.0.9), with one harmonised EEG pipeline, and asks three questions:

- **Incremental value:** does the EEG add to age, sex and education?
- **Confounding by design:** does it still separate patients and controls who are alike in these variables?
- **Transportability:** does a model trained on one cohort work in the other?

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/eeg-ad/study_design.jpg' | relative_url }}" alt="Study design: two cohorts, one harmonised EEG pipeline and three research questions" data-zoomable>
  <figcaption>Study design: two cohorts, one harmonised EEG pipeline and three research questions.</figcaption>
</figure>

The analysis plan was frozen before any Greek diagnosis was read, and the repository includes tests, a TRIPOD+AI checklist and a check that reproduces the original run number by number. [Read more on the project page]({{ '/projects/eeg-alzheimer-demographics/' | relative_url }}).
