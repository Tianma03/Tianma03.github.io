---
title: 'Interpretable but Fragile? Robustness of Concept Bottlenecks under Geometric-Semantic Perturbations'

authors:
  - Hanwei Zhang
  - me
  - Gaojie Jin
  - Xu Cheng
  - Ronghui Mu

date: '2026-12-01T00:00:00Z'
publishDate: '2026-12-01T00:00:00Z'

publication_types: ['paper-conference']

publication:
  name: "Advances in Neural Information Processing Systems (NeurIPS)"
  short_name: "NeurIPS 2026"

peer_reviewed: true

abstract: >-
  Concept Bottleneck Models (CBMs) are designed to provide interpretable intermediate representations, yet how such bottlenecks affect robustness remains unclear, with existing studies reporting mixed and sometimes contradictory findings. We argue that these discrepancies arise from conflating different robustness notions and perturbation regimes, rather than from fundamental disagreements about CBMs themselves. To disentangle these factors, we introduce a generator-based evaluation framework that enables controlled comparisons between standard classifiers and CBMs under two distinct perturbation types: continuous geometric perturbations in latent space and discrete semantic interventions in concept space. Within this framework, we evaluate robustness both empirically, via prediction and concept-level sensitivity metrics, and certifiably, using randomized smoothing in latent and concept spaces. Across experiments, we reconcile previously conflicting findings by clarifying when, and in what sense, concept bottlenecks do or do not improve robustness. By further analyzing robustness under varying task conditions, including class semantic similarity and concept vocabulary size, we show that interpretability does not inherently confer robustness. Instead, concept bottlenecks shift where and how sensitivity manifests, revealing a nuanced interpretability robustness trade off that depends critically on the perturbation regime and task structure. Together, our results show that interpretability and robustness are distinct objectives: interpretable intermediate representations do not uniformly improve robustness, but instead redistribute sensitivity across perturbation spaces and model families.

summary: 'We introduce a generator-based evaluation framework to compare standard classifiers and Concept Bottleneck Models (CBMs) under continuous geometric perturbations and discrete semantic interventions, showing that interpretability redistributes rather than uniformly improves robustness.'

tags:
  - Deep Learning
  - Explainable AI
  - Concept Bottleneck Models
  - Robustness

featured: true

ccf_rank: 'CCF A'
github_repo: 'Tianma03/Interpretable-but-Fragile-Robustness-of-Concept-Bottlenecks-under-Geometric-Semantic-Perturbations'

links:
  - type: preprint
    label: arXiv
    url: https://arxiv.org/abs/2609.38625
  - type: preprint
    label: OpenReview
    url: https://openreview.net/forum?id=GckHR5gDV2
  - type: code
    label: Code
    url: https://github.com/Tianma03/Interpretable-but-Fragile-Robustness-of-Concept-Bottlenecks-under-Geometric-Semantic-Perturbations

image:
  caption: 'Overview of the generator-based evaluation framework under geometric and semantic perturbations.'
  focal_point: 'Center'
  preview_only: false

projects: []
slides: ""
---

> **TL;DR:** Interpretability and robustness are distinct objectives — interpretable concept bottlenecks do not inherently or uniformly improve robustness, but instead redistribute model sensitivity across geometric and semantic perturbation spaces.

### Key Contributions

- **Disentangled Evaluation Framework:** Introduces a generator-based framework enabling controlled comparisons between standard classifiers and Concept Bottleneck Models (CBMs) under two distinct regimes: *continuous geometric perturbations* in latent space and *discrete semantic interventions* in concept space.
- **Empirical & Certified Robustness Analysis:** Evaluates robustness both empirically (via prediction and concept-level sensitivity metrics) and certifiably (via randomized smoothing in both latent and concept spaces).
- **Reconciling Prior Findings:** Clarifies how task conditions—including class semantic similarity and concept vocabulary size—govern the nuanced interpretability–robustness trade-off across model families.

### BibTeX

```bibtex
@inproceedings{zhang2026interpretable,
  title={Interpretable but Fragile? Robustness of Concept Bottlenecks under Geometric-Semantic Perturbations},
  author={Zhang, Hanwei and Hu, Tianma and Jin, Gaojie and Cheng, Xu and Mu, Ronghui},
  booktitle={Advances in Neural Information Processing Systems (NeurIPS)},
  year={2026}
}
```
