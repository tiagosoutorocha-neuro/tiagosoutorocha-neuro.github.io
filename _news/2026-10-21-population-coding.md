---
layout: news
title: "Open code: one neuron versus a population"
date: 2026-10-21 09:00:00-0300
permalink: /news/population-coding-code/
summary: >-
  I released a simulation study on neural population coding: 50 noisy, cosine-tuned neurons decode stimulus direction on
  88% of single trials, while single neurons barely exceed chance.
images:
  - src: news/population-coding-cover.jpg
    caption: "Decoding accuracy grows with the number of neurons"
hide_gallery: true
cover: project_population_coding.jpg # card picture; the carousel uses the image above
links:
  - label: PROJECT PAGE
    url: /projects/neural-population-coding/
  - label: CODE
    url: https://github.com/tiagosoutorocha-neuro/Neural-Population-Coding
---

The code of my study **"One Neuron Versus a Population: Decoding Stimulus Direction from Simulated Cosine-Tuned Neurons With Poisson Noise"** is now public on GitHub.

Inspired by the direction tuning of motor cortex neurons ([Georgopoulos et al., 1982](https://doi.org/10.1523/JNEUROSCI.02-11-01527.1982)), I simulated 50 neurons with cosine tuning and Poisson noise and asked why a population can tell stimuli apart when a single neuron cannot.

- A cross-validated decoder recovered the stimulus on **88.3%** of single trials (chance 12.5%), and every error fell on a neighbouring direction.
- Neurons decoded alone reached only **23.1%** on average, and accuracy rose steadily as neurons were added.
- Two mechanisms explain the gain: **diverse preferred directions** break the ambiguity of each tuning curve, and **independent noise** averages out across neurons.

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/population-coding/fig03_pca.jpg' | relative_url }}" alt="Variance explained by principal components and single trials in the PC1-PC2 plane" data-zoomable>
  <figcaption>The population response forms a ring: single trials in the PC1–PC2 plane, coloured by stimulus direction.</figcaption>
</figure>

One notebook reproduces every number and figure in about 30 seconds, with no external data. [Read more on the project page]({{ '/projects/neural-population-coding/' | relative_url }}).
