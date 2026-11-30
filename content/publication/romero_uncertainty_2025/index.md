---
title: Uncertainty quantification in HSI reconstruction using physics-aware diffusion priors
  and optics-encoded measurements
authors:
- admin
- Qiang Fu
- Matteo Ravasi
- Wolfgang Heidrich
date: '2025-11-25'
publication_types:
- article
publication: '*arXiv preprint*, arXiv:2511.18473'
featured: true
summary: >-
  A pixel-level diffusion prior with posterior sampling gives diverse, measurement-consistent
  hyperspectral reconstructions and calibrated uncertainty, even for metamers.
abstract: >-
  Hyperspectral image reconstruction from a compressed measurement is a highly ill-posed inverse
  problem. Current data-driven methods suffer from hallucination due to the lack of spectral
  diversity in existing hyperspectral image datasets, particularly when they are evaluated
  for the metamerism phenomenon. In this work, we formulate hyperspectral image (HSI) reconstruction
  as a Bayesian inference problem and propose a framework, HSDiff, that utilizes an unconditionally
  trained, pixel-level diffusion prior and posterior diffusion sampling to generate diverse
  HSI samples consistent with the measurements of various hyperspectral image formation models.
  We propose an enhanced metameric augmentation technique using region-based metameric black
  and partition-of-union spectral upsampling to expand training with physically valid metameric
  spectra, strengthening the prior diversity and improving uncertainty calibration. We utilize
  HSDiff to investigate how the studied forward models shape the posterior distribution and
  demonstrate that guiding with effective spectral encoding provides calibrated informative
  uncertainty compared to non-encoded models. Through the lens of the Bayesian framework,
  HSDiff offers a complete, high-performance method for uncertainty-aware HSI reconstruction.
  Our results also reiterate the significance of effective spectral encoding in snapshot hyperspectral
  imaging.
tags:
- Diffusion models
- Uncertainty quantification
- Bayesian inference
- Hyperspectral imaging
links:
- type: preprint
  url: https://arxiv.org/abs/2511.18473
- type: pdf
  url: https://arxiv.org/pdf/2511.18473
---
