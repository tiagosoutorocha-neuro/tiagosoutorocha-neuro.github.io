---
layout: page
title: Neural Population Coding
description: One neuron versus a population. Decoding stimulus direction from simulated cosine-tuned neurons with Poisson noise.
img: assets/img/project_population_coding.jpg
importance: 3
category: open-source
permalink: /projects/neural-population-coding/
---

<div class="project-meta">
  <span><i class="fa-solid fa-calendar"></i> October 2026</span>
  <span><i class="fa-brands fa-github"></i> Open code</span>
  <span><i class="fa-solid fa-microchip"></i> Simulation · 50 neurons · runs in about 30 s</span>
</div>

<a href="https://github.com/tiagosoutorocha-neuro/Neural-Population-Coding" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-dark" style="font-size: 0.75rem; padding: 3px 10px; border-radius: 4px;">CODE (GITHUB)</a>

#### Overview

Neurons in sensory and motor cortex are broadly tuned and noisy, so the response of any single cell is an unreliable report of the stimulus. Georgopoulos and colleagues showed that motor cortex neurons fire most for a preferred movement direction, with tuning well described by a cosine, and that preferred directions differ across cells ([Georgopoulos et al., 1982](https://doi.org/10.1523/JNEUROSCI.02-11-01527.1982)). Direction is therefore represented by the cooperation of many cells: a **population code** ([Pouget et al., 2000](https://doi.org/10.1038/35039062)).

This project asks, with a minimal simulation: **why can a population of neurons tell stimuli apart when a single neuron cannot?**

#### Model

Each of 50 neurons has a preferred direction $$\varphi_i$$, a baseline rate $$b_i$$ and a gain $$g_i$$. Its mean firing rate for a stimulus moving in direction $$\theta$$ is

$$
f_i(\theta) = b_i + g_i \, \frac{1 + \cos(\theta - \varphi_i)}{2},
$$

and on each trial its spike count in a window of $$T$$ seconds is drawn independently, $$n_i \sim \mathrm{Poisson}\big(f_i(\theta)\,T\big)$$. Noise is therefore private to each neuron, with a Fano factor of 1.

- **Stimuli:** 8 directions, 45° apart, as in Georgopoulos et al. (1982), with 60 trials each (480 trials) and a 0.2-s counting window.
- **Population response:** heatmaps of the trial-averaged and single-trial responses, and principal component analysis (PCA) for visualisation only ([Cunningham & Yu, 2014](https://doi.org/10.1038/nn.3776)).
- **Decoding:** L2-regularised multinomial logistic regression on single-trial spike counts, with stratified 5-fold cross-validation and a 200-permutation label test ([Ojala & Garriga, 2010](https://jmlr.org/papers/v11/ojala10a.html)).
- **One neuron versus many:** the same decoder applied to each neuron alone and to random subsets of 1 to 50 neurons (a neuron-dropping curve).

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/population-coding/fig01_tuning_curves.jpg' | relative_url }}" alt="Cosine tuning curves and single-trial Poisson counts" data-zoomable>
  <figcaption>Cosine tuning and Poisson variability. (A) Tuning curves of four example neurons. (B) Single-trial counts of one neuron: two directions on either side of its preferred direction evoke the same expected count, and counts for neighbouring stimuli overlap.</figcaption>
</figure>

#### Results

**The population response forms a ring.** With neurons sorted by preferred direction, the trial-averaged response shows a diagonal band that wraps around from 315° back to 0°. Expanding the cosine shows that, once the mean is removed, the noise-free population response lies in a two-dimensional plane, and PCA confirmed it: the first two components captured 100% of the noise-free variance. In single trials they explained 39.6%, over a flat floor of about 2% per component produced by the independent Poisson noise.

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/population-coding/fig03_pca.jpg' | relative_url }}" alt="Variance explained by principal components and single trials in the PC1-PC2 plane" data-zoomable>
  <figcaption>Low-dimensional geometry. (A) Variance explained by the first 10 components of the noise-free responses and of the single trials. (B) Single trials in the PC1–PC2 plane: the stimulus means lie on a ring in the order of the directions.</figcaption>
</figure>

**The population decodes direction far above chance, and its errors are local.** The full population decoded the stimulus on **88.3%** of held-out trials (chance 12.5%; permutation p = 0.005, the smallest value attainable with 200 permutations). Every error assigned a trial to a neighbouring direction, 45° away.

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/population-coding/fig04_decoder.jpg' | relative_url }}" alt="Confusion matrix and distribution of decoding errors" data-zoomable>
  <figcaption>Decoding performance. (A) Confusion matrix from cross-validated predictions. (B) Difference between the decoded and the true direction.</figcaption>
</figure>

**A population outperforms its best member.** Decoded alone, single neurons reached 23.1% on average (best 32.3%). The population of 50 was 3.8 times more accurate than the average neuron, and accuracy was still rising at 50 neurons.

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/population-coding/fig05_single_vs_population.jpg' | relative_url }}" alt="Accuracy of each neuron alone and accuracy as a function of population size" data-zoomable>
  <figcaption>Single neurons versus the population. (A) Accuracy of each neuron decoded alone; the orange line marks the full population. (B) Accuracy as a function of the number of neurons in the decoder.</figcaption>
</figure>

| Neurons  | 1    | 2    | 4    | 8    | 16   | 32   | 50   |
| -------- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| Accuracy | 0.22 | 0.31 | 0.43 | 0.59 | 0.72 | 0.84 | 0.88 |

#### Why the population wins

- **Symmetry breaking.** A cosine tuning curve cannot tell $$\varphi_i - \delta$$ from $$\varphi_i + \delta$$. Neurons with other preferred directions are confused by other pairs of stimuli, so the ambiguity of one neuron is resolved by another. This requires heterogeneous preferred directions.
- **Noise averaging.** Because the Poisson noise is independent across neurons, evidence about the stimulus accumulates as neurons are added while the noise partly cancels ([Averbeck et al., 2006](https://doi.org/10.1038/nrn1888)).
- **Geometry explains the errors.** Neighbouring directions are neighbours on the ring in neural space, so noise blurs them into each other first.

**Limitations.** The model is deliberately minimal. Noise was independent, whereas cortical noise correlations are common, and correlations aligned with the signal limit the information a population can carry no matter how many neurons are added ([Moreno-Bote et al., 2014](https://doi.org/10.1038/nn.3807)). Accuracy also treats a 45° error and a 180° error alike, and the results come from one decoder, one counting window and one simulated dataset. Adding correlated noise is the natural next step.

#### Code and reproducibility

A single notebook contains the simulation, every analysis and every figure. It needs no external data, runs in about 30 seconds, pins its library versions, and derives every random number from one seed, so the results can be reproduced exactly. GitHub shows every figure and result without running anything.

[**github.com/tiagosoutorocha-neuro/Neural-Population-Coding**](https://github.com/tiagosoutorocha-neuro/Neural-Population-Coding)

#### References

- Averbeck, B. B., Latham, P. E., & Pouget, A. (2006). Neural correlations, population coding and computation. _Nature Reviews Neuroscience_, 7, 358–366. [https://doi.org/10.1038/nrn1888](https://doi.org/10.1038/nrn1888)
- Cunningham, J. P., & Yu, B. M. (2014). Dimensionality reduction for large-scale neural recordings. _Nature Neuroscience_, 17, 1500–1509. [https://doi.org/10.1038/nn.3776](https://doi.org/10.1038/nn.3776)
- Georgopoulos, A. P., Kalaska, J. F., Caminiti, R., & Massey, J. T. (1982). On the relations between the direction of two-dimensional arm movements and cell discharge in primate motor cortex. _Journal of Neuroscience_, 2, 1527–1537. [https://doi.org/10.1523/JNEUROSCI.02-11-01527.1982](https://doi.org/10.1523/JNEUROSCI.02-11-01527.1982)
- Moreno-Bote, R. et al. (2014). Information-limiting correlations. _Nature Neuroscience_, 17, 1410–1417. [https://doi.org/10.1038/nn.3807](https://doi.org/10.1038/nn.3807)
- Ojala, M., & Garriga, G. C. (2010). Permutation tests for studying classifier performance. _Journal of Machine Learning Research_, 11, 1833–1863. [https://jmlr.org/papers/v11/ojala10a.html](https://jmlr.org/papers/v11/ojala10a.html)
- Pouget, A., Dayan, P., & Zemel, R. (2000). Information processing with population codes. _Nature Reviews Neuroscience_, 1, 125–132. [https://doi.org/10.1038/35039062](https://doi.org/10.1038/35039062)
