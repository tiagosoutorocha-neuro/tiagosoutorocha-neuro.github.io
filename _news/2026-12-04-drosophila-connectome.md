---
layout: news
title: "Open code: does wiring predict function in the fly brain?"
date: 2026-12-04 09:00:00-0300
permalink: /news/drosophila-connectome-code/
summary: >-
  I released the code of a connectome study of the _Drosophila_ optic lobe (FlyWire): the geometry of a neuron's inputs
  predicts which orientation it prefers, but not how selective it is.
images:
  - src: news/drosophila-cover.jpg
    caption: "Tm1 → Dm3 → TmY circuit of the fly optic lobe · FlyWire connectome"
hide_gallery: true
cover: project_drosophila.jpg # card picture; the carousel uses the image above
links:
  - label: PROJECT PAGE
    url: /projects/drosophila-optic-lobe-connectome/
  - label: CODE
    url: https://github.com/tiagosoutorocha-neuro/flywire-optic-lobe-tm1-dm3-tmy
---

The code of my study **"Does wiring predict function? Structural receptive fields and the limits of a connectome in the _Drosophila_"** is now public on GitHub, under the MIT license.

Using the [FlyWire](https://doi.org/10.1038/s41586-024-07558-y) whole-brain connectome, I modelled a visual circuit of the fruit fly with 775 Tm1, 1,276 Dm3 and 2,598 TmY neurons and asked how much of their function can be read from the wiring alone.

- The circuit is **layered and one-way**, and a feedforward loop in which Tm1 reaches TmY both directly and through Dm3 is strongly over-represented.
- The spatial layout of each neuron's inputs predicted the **preferred orientation of 6 of 6 key cell types**, as anticipated by [Seung (2024)](https://doi.org/10.1038/s41586-024-07953-5).
- But changing only the **sign** of the synapses changed how selective the neurons were: the connectome alone cannot tell.

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/drosophila/anat1_whole_brain.jpg' | relative_url }}" alt="Tm1, Dm3 and TmY neurons drawn in the Drosophila brain, frontal view" data-zoomable>
  <figcaption>Sample Tm1, Dm3 and TmY neurons (real FlyWire skeletons) in the whole fly brain, frontal view.</figcaption>
</figure>

The repository rebuilds the whole study from the public FlyWire data on a laptop, from the download to every figure. [Read more on the project page]({{ '/projects/drosophila-optic-lobe-connectome/' | relative_url }}).
