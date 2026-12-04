---
layout: page
title: Fly Optic Lobe Connectome
description: Does wiring predict function? Structural receptive fields and the limits of a connectome in the Drosophila optic lobe.
img: assets/img/project_drosophila.jpg
importance: 1
category: open-source
permalink: /projects/drosophila-optic-lobe-connectome/
---

<div class="project-meta">
  <span><i class="fa-solid fa-calendar"></i> December 2026</span>
  <span><i class="fa-brands fa-github"></i> Open code · MIT license</span>
  <span><i class="fa-solid fa-diagram-project"></i> FlyWire FAFB v783 · 4,649 neurons</span>
</div>

<a href="https://github.com/tiagosoutorocha-neuro/flywire-optic-lobe-tm1-dm3-tmy" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-outline-dark" style="font-size: 0.75rem; padding: 3px 10px; border-radius: 4px;">CODE (GITHUB)</a>

#### Overview

Connectomes map every synapse of a brain, but how much of a neuron's function can be read from its wiring alone remains an open question. The [FlyWire](https://doi.org/10.1038/s41586-024-07558-y) consortium reconstructed the complete brain of an adult fruit fly (_Drosophila melanogaster_) from electron microscopy, with about 140,000 neurons and their synapses, and the visual system was typed exhaustively.

I modelled one visual circuit of the right optic lobe from this connectome: **775 Tm1** input neurons, **1,276 Dm3** interneurons and **2,598 TmY** neurons of 12 types. The optic lobe is a good test case because it is organised in retinotopic columns. Each Tm1 neuron occupies one column of the eye, so the set of Tm1 cells that contact a downstream neuron defines a region of visual space. [Seung (2024)](https://doi.org/10.1038/s41586-024-07953-5) used this logic to predict that Dm3 and TmY neurons pool Tm1 inputs along lines of the hexagonal lattice, and should therefore prefer oriented stimuli.

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/drosophila/panel_1_problem.jpg' | relative_url }}" alt="The central hypothesis: a Dm3 neuron pooling aligned Tm1 columns would respond best to an oriented line" data-zoomable>
  <figcaption>The central hypothesis. Each dot is one Tm1 neuron, that is, one column of the eye. A Dm3 neuron that pools Tm1 cells aligned along a lattice axis would respond best to a line with that orientation.</figcaption>
</figure>

#### Research questions

1. How can the circuit be mapped as a directed graph and an asymmetric connectivity matrix, with the number of synaptic contacts as edge weight?
2. Which network motifs occur more often than in randomised (null) networks?
3. Can a neuron's preferred orientation be estimated only from the spatial layout of its strongest inputs?
4. How does knowing synapse counts, but not synaptic sign, limit what can be inferred about function?

#### Data and methods

- **Data:** FlyWire FAFB v783 public release: cell types and column assignments ([Matsliah et al., 2024](https://doi.org/10.1038/s41586-024-07981-1)), predicted neurotransmitters ([Eckstein et al., 2024](https://doi.org/10.1016/j.cell.2024.03.016)), the connection table and neuron skeletons.
- **Graph:** a connectivity matrix **W**[i, j] = number of synapses from neuron _i_ to neuron _j_, keeping pairs with ≥ 5 synapses, with density, reciprocity, an asymmetry index and the sensitivity of every metric to thresholds of 1–10 synapses.
- **Motifs:** reciprocal pairs, feedforward loops, 3-cycles and circuit-specific motifs, compared with 200 networks from each of two null models: an Erdős–Rényi graph and a degree-preserving rewiring within cell-type blocks ([Maslov & Sneppen, 2002](https://doi.org/10.1126/science.1065103); [Milo et al., 2002](https://doi.org/10.1126/science.298.5594.824)).
- **Structural receptive fields:** each neuron's Tm1 inputs were placed on the hexagonal retinotopic lattice and weighted by synapse count. The weighted covariance gives the principal axis (orientation), field size and elongation, tested against random rotations, shuffled positions and a bootstrap of synapse counts.
- **Signed model:** a rectified-linear, connectome-constrained model driven by oriented bars, run under three sign scenarios: unsigned, glutamate inhibitory and glutamate excitatory.

#### Key findings

**A layered, one-way circuit.** At ≥ 5 synapses the graph has 4,649 nodes and 19,774 directed edges. It is strongly asymmetric (asymmetry index 0.93): only 8.2% of connections are reciprocated, and 47% of synapses follow the Tm1 → Dm3 → TmY direction. These properties hold across synapse thresholds.

**Motifs beyond chance.** Against the null model that preserves cell types and degrees, all 7 motifs tested were over-represented, including the feedforward loop in which Tm1 reaches TmY both through Dm3 and directly (z = 278.9). Each TmY type draws its Dm3 input mainly from one subtype (TmY4 ← Dm3v, TmY9q ← Dm3p, TmY9q⊥ ← Dm3q).

<div class="row">
  <div class="col-sm-6">
    <figure class="project-figure">
      <img src="{{ '/assets/img/projects/drosophila/rq1_circuit_flow.jpg' | relative_url }}" alt="Synaptic flow between cell classes" data-zoomable>
      <figcaption>Synaptic flow between cell classes (arrow width ∝ √synapses).</figcaption>
    </figure>
  </div>
  <div class="col-sm-6">
    <figure class="project-figure">
      <img src="{{ '/assets/img/projects/drosophila/anat3_TmY4_microcircuit.jpg' | relative_url }}" alt="Microcircuit of one TmY4 neuron with its strongest Dm3 and Tm1 inputs" data-zoomable>
      <figcaption>Microcircuit of one TmY4 neuron: the feedforward loop made visible on real FlyWire morphologies.</figcaption>
    </figure>
  </div>
</div>

**Input geometry predicts orientation.** The orientation axis estimated from Tm1 inputs matched the theoretical prediction for **6 of 6** key cell types (Dm3p, Dm3q, Dm3v, TmY4, TmY9q, TmY9q⊥), with high consistency within each type (R = 0.81 to 0.94, all above the rotation null, p < 0.001). A few strong inputs are enough: with only the 5 strongest Tm1 inputs, 47% to 90% of cells per type already fall on the predicted axis.

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/drosophila/rq3_receptive_field_examples.jpg' | relative_url }}" alt="Examples of structural receptive fields for each key cell type" data-zoomable>
  <figcaption>Structural receptive fields: Tm1 inputs (size ∝ synapses) and the 2σ ellipse of one cell per key type.</figcaption>
</figure>

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/drosophila/rq3_orientation_roses.jpg' | relative_url }}" alt="Distribution of estimated orientations per cell type" data-zoomable>
  <figcaption>Estimated orientations per cell type (dashed: the axis predicted by Seung, 2024).</figcaption>
</figure>

**Without synaptic sign, selectivity is undetermined.** In the connectome-constrained model, the preferred orientation of the TmY types moved by at most 2° across sign scenarios, while selectivity changed: making the glutamatergic Dm3 pathway inhibitory raised the median orientation selectivity index by 0.08 to 0.24.

<figure class="project-figure">
  <img src="{{ '/assets/img/projects/drosophila/rq4_tuning_curves.jpg' | relative_url }}" alt="Tuning curves of TmY types under three sign scenarios" data-zoomable>
  <figcaption>Same connectivity, different signs: mean tuning curves of the TmY types under the three scenarios (dashed: predicted axis).</figcaption>
</figure>

#### What structure reveals, and what it does not

Synapse counts fix _where_ a neuron looks: the geometry of its inputs predicts the orientation it prefers. But the same graph produces more or less selective neurons depending on whether its glutamatergic synapses excite or inhibit. Orientation **preference** is a structural property, while orientation **selectivity** needs physiological information that the connectome does not contain, in line with the view that connectomes constrain, but do not fully determine, circuit function ([Lappalainen et al., 2024](https://doi.org/10.1038/s41586-024-07939-3)).

**Limitations.** Synapse count is only a proxy for synaptic strength, electrical synapses are invisible to electron microscopy, neurotransmitter identity is predicted from images and its sign depends on the receptor, the model is static, and the data come from a single brain. Natural next steps are to compare the predicted preferences with calcium-imaging recordings, add temporal dynamics and extend the analysis to other visual pathways.

#### Code and reproducibility

The repository rebuilds the whole study on a standard laptop: eight notebooks, one per stage, call a small Python package (`ol_connectome`). Every number and figure in the README is generated from the code, all parameters are in one configuration file, and a fixed random seed makes every random step reproducible. The public FlyWire files (~270 MB) are downloaded by the first notebook.

[**github.com/tiagosoutorocha-neuro/flywire-optic-lobe-tm1-dm3-tmy**](https://github.com/tiagosoutorocha-neuro/flywire-optic-lobe-tm1-dm3-tmy)

#### References

- Dorkenwald, S. et al. (2024). Neuronal wiring diagram of an adult brain. _Nature_, 634, 124–138. [https://doi.org/10.1038/s41586-024-07558-y](https://doi.org/10.1038/s41586-024-07558-y)
- Eckstein, N. et al. (2024). Neurotransmitter classification from electron microscopy images at synaptic sites in _Drosophila melanogaster_. _Cell_, 187, 2574–2594. [https://doi.org/10.1016/j.cell.2024.03.016](https://doi.org/10.1016/j.cell.2024.03.016)
- Lappalainen, J. K. et al. (2024). Connectome-constrained networks predict neural activity across the fly visual system. _Nature_, 634, 1132–1140. [https://doi.org/10.1038/s41586-024-07939-3](https://doi.org/10.1038/s41586-024-07939-3)
- Maslov, S., & Sneppen, K. (2002). Specificity and stability in topology of protein networks. _Science_, 296, 910–913. [https://doi.org/10.1126/science.1065103](https://doi.org/10.1126/science.1065103)
- Matsliah, A. et al. (2024). Neuronal parts list and wiring diagram for a visual system. _Nature_, 634, 166–180. [https://doi.org/10.1038/s41586-024-07981-1](https://doi.org/10.1038/s41586-024-07981-1)
- Milo, R. et al. (2002). Network motifs: simple building blocks of complex networks. _Science_, 298, 824–827. [https://doi.org/10.1126/science.298.5594.824](https://doi.org/10.1126/science.298.5594.824)
- Schlegel, P. et al. (2024). Whole-brain annotation and multi-connectome cell typing of _Drosophila_. _Nature_, 634, 139–152. [https://doi.org/10.1038/s41586-024-07686-5](https://doi.org/10.1038/s41586-024-07686-5)
- Seung, H. S. (2024). Predicting visual function by interpreting a neuronal wiring diagram. _Nature_, 634, 113–123. [https://doi.org/10.1038/s41586-024-07953-5](https://doi.org/10.1038/s41586-024-07953-5)
