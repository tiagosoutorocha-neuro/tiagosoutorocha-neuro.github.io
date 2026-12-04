---
layout: news
title: "Open code: decoding motor imagery from EEG"
date: 2026-05-03 09:00:00-0300
permalink: /news/motor-imagery-decoding-code/
summary: >-
  I released a full EEG pipeline that compares classical machine learning with deep learning for decoding imagined left-
  and right-hand movements across subjects.
images:
  - src: news/motor-imagery-cover.jpg
    caption: "Motor imagery decoding: machine learning vs deep learning"
hide_gallery: true
cover: project_motor_imagery.jpg # card picture; the carousel uses the image above
links:
  - label: PROJECT PAGE
    url: /projects/motor-imagery-decoding/
  - label: CODE
    url: https://github.com/tiagosoutorocha-neuro/Neuromotor_EEG_ML_DL_Decoding
---

The code of my project **"Neuromotor Decoding from EEG Signals via Machine Learning and Deep Learning"** is now public on GitHub.

Using 10 subjects of the [EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/) (PhysioNet), I built a complete MNE-Python pipeline and compared classical classifiers with an MLP and convolutional networks, always testing on subjects the model had never seen.

- The best model, k-nearest neighbours on RMS-normalised features with LDA, reached **0.598 accuracy** across subjects, above chance.
- **Deep learning did not beat classical machine learning** with this amount of data.
- The main bottleneck was **individual differences**: how decodable a subject was on their own data predicted cross-subject performance (Spearman ρ = 0.91).

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/motor-imagery/pipeline.jpg' | relative_url }}" alt="Pipeline from data download to the input of the machine learning and deep learning models" data-zoomable>
  <figcaption>Pipeline: reproducible download, preprocessing, data consolidation and the inputs of the models.</figcaption>
</figure>

[Read more on the project page]({{ '/projects/motor-imagery-decoding/' | relative_url }}).
