---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: ''
      # Show a call-to-action button under your biography? (optional)
      # button:
      #   text: Download CV
      #   url: uploads/resume.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: markdown
    id: news
    content:
      title: 'News'
      subtitle: ''
      text: |-
        - **2026.12** Our paper *"Interpretable but Fragile? Robustness of Concept Bottlenecks under Geometric-Semantic Perturbations"* has been accepted to **NeurIPS 2026** (CCF A).
        - **2026.09** Released our preprint on Concept Bottleneck Model robustness under geometric and semantic perturbations on [arXiv](https://arxiv.org/abs/2609.38625).
    design:
      columns: '1'
  - block: markdown
    id: research
    content:
      title: 'Research Focus'
      subtitle: ''
      text: |-
        <div class="research-grid">
          <div class="research-pillar">
            <span class="research-num">01</span>
            <h3>Concept-Based Interpretability</h3>
            <p>Studying how Concept Bottleneck Models (CBMs) and neural architectures encode human-understandable intermediate representations for transparent decision making.</p>
          </div>
          <div class="research-pillar">
            <span class="research-num">02</span>
            <h3>Empirical &amp; Certified Robustness</h3>
            <p>Evaluating and certifying model reliability under continuous geometric perturbations in latent space and discrete semantic interventions in concept space.</p>
          </div>
          <div class="research-pillar">
            <span class="research-num">03</span>
            <h3>Trustworthy Deep Learning</h3>
            <p>Disentangling the trade-offs between interpretability and robustness across task structures to build dependable, verifiable AI systems.</p>
          </div>
        </div>
        <p class="research-contact">Open to academic discussions and collaborations — reach me at <a href="mailto:hutianma15299@stud.tjut.edu.cn">hutianma15299@stud.tjut.edu.cn</a> or <a href="mailto:mitsuha152991@gmail.com">mitsuha152991@gmail.com</a>.</p>
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Selected Publications
      filters:
        folders:
          - publications
    design:
      view: pub-horizontal
---
