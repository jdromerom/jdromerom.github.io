---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing

# Browser tab and link-preview title
seo:
  title: "{brand} · Senior Data Scientist, AI for Science"

design:
  # Default section spacing
  spacing: "5rem"

sections:
  - block: resume-biography-3
    id: about
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      # Leave empty to use the biography from the author profile
      text: ""
      headings:
        about: About
        education: Education
        interests: Interests
      button:
        text: Download CV
        url: /uploads/resume.pdf
    design:
      css_class: hbx-bg-gradient
      avatar:
        size: medium # Options: small (150px), medium (200px), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle, square, rounded

  - block: resume-experience
    id: experience
    content:
      title: Experience
      # Roles, logos and summaries are in `work` in content/authors/admin/_index.md
      username: admin
    design:
      date_format: 'Jan 2006'

  - block: skill-groups
    id: skills
    content:
      title: Skills
      groups:
        - name: Generative AI
          items: [Diffusion models, Normalizing flows, Implicit neural representations]
        - name: Deep learning
          items: [PyTorch, CNNs, Self-supervised learning, Segmentation, Denoising]
        - name: Probabilistic ML
          items: [Bayesian deep learning, Variational inference, Uncertainty quantification]
        - name: Inverse problems
          items: [Proximal & convex optimization, Plug-and-Play priors, PyLops, PyProximal]
        - name: LLMs & agents
          items: [Retrieval-augmented generation (RAG), LLM agents]
        - name: HPC & GPU
          items: [Multi-GPU training, Slurm, CUDA (Numba), CuPy]
        - name: Cloud & data
          items: [Azure (Azure ML), Microsoft Fabric, OSDU]
        - name: Software
          items: [Python, Bash, MATLAB, Git, Dash web apps]
        - name: Geoscience
          items: [Seismic inversion & interpretation, 4D seismic, AVO, History matching, CO₂ monitoring]
    design:
      css_class: section-alt

  - block: collection
    id: publications
    content:
      title: Selected Publications
      filters:
        folders:
          - publication
        featured_only: true
      count: 0
    design:
      view: paper-card

  - block: repo-cards
    id: software
    content:
      title: Open-Source Software
      text: Research code released alongside my papers.
      items:
        - name: IntraSeismic
          url: https://github.com/DeepWave-KAUST/IntraSeismic
          description: Seismic inversion with implicit neural representations.
          tags: [PyTorch, PyLops, CuPy]
          paper: romero-seismic-2024
        - name: B-IntraSeismic
          url: https://github.com/DeepWave-KAUST/B-IntraSeismic-pub
          description: Bayesian seismic inversion with implicit neural representations and normalizing flows.
          tags: [PyTorch, Zuko, tiny-cuda-nn, PyLops]
          paper: romero-bayesian-2025
        - name: StrainProx
          url: https://github.com/DIG-Kaust/strainprox
          description: Time-lapse seismic time-strain inversion with proximal solvers.
          tags: [PyProximal, PyLops, CuPy]
          paper: romero-strainprox-2026
        - name: 4DProximal
          url: https://github.com/DIG-Kaust/4DProximal
          description: GPU-accelerated joint inversion–segmentation of 4D seismic data.
          tags: [PyProximal, PyLops, Numba]
          paper: romero-seeing-2023
        - name: Seismic_PnP
          url: https://github.com/DIG-Kaust/Seismic_PnP
          description: Plug-and-Play post-stack seismic inversion with CNN-based denoisers.
          tags: [PyTorch, PyProximal, PyLops]
          paper: romero-plug-2022
      more:
        text: More on GitHub
        url: https://github.com/jdromerom
    design:
      css_class: section-alt

  - block: resume-list
    id: awards
    content:
      title: Awards
      username: admin
      lists:
        - field: awards

  - block: collection
    id: all-publications
    content:
      title: All Publications
      filters:
        folders:
          - publication
      count: 0
    design:
      view: citation
---
