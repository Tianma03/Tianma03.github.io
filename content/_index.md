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
    id: research
    content:
      title: '📚 My Research'
      subtitle: ''
      text: |-
        I am an M.S. student in Computer Science at **Tianjin University of Technology (天津理工大学)**, conducting research under the supervision of [Prof. Xu Cheng (程徐)](https://cs.tjut.edu.cn/info/1211/2197.htm) and [Dr. Hanwei Zhang](https://hanwei0912.github.io/) (Dependable AI Systems Group, Saarland University).

        My research interests lie in **Deep Learning** and **Explainable AI (Interpretability)**, focusing on understanding how deep neural networks represent information and make decisions.

        Welcome to explore my research and feel free to reach out via email (`hutianma15299@stud.tjut.edu.cn` / `mitsuha152991@gmail.com`) or connect on GitHub and Google Scholar!
    design:
      columns: '1'
  - block: markdown
    id: news
    content:
      title: '📢 News'
      subtitle: ''
      text: |-
        - **2026.12** 🎉 Our paper *"Interpretable but Fragile? Robustness of Concept Bottlenecks under Geometric-Semantic Perturbations"* has been accepted to **NeurIPS 2026**!
        - **2026.09** 📄 Released our preprint on Concept Bottleneck Model robustness on [arXiv](https://arxiv.org/abs/2609.38625).
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Publications
      filters:
        folders:
          - publications
    design:
      view: pub-horizontal
---
