---
layout: page
title: "Motion Planning with Control Barrier Functions (NASA-ULI, Purdue University)"
summary: "Developed novel control barrier functions via simplex chains for autonomous systems under polytopic uncertainties and constraints in n-dimensional linear state-space systems."
image: "/assets/RCP/main_fig.png"
permalink: /research/rcp/
---

<img src="/assets/RCP/1D.gif" alt="1D simplex-chain trajectory generation animation">

## Objective
- Design a sequence of simplices corresponding to affine feedback controllers that guarantee safety via restricted facets under polytopic uncertainties and state/input constraints.

## Theory and Demonstration
<div class="pdf-toolbar">
  <a class="btn btn-primary" href="/assets/RCP/theory.pdf" download>Download Theory Slides (PDF)</a>
  <a class="btn btn-secondary" href="/assets/RCP/theory.pdf" target="_blank" rel="noopener noreferrer">Open in New Tab &nearr;</a>
</div>
<div class="pdf-frame-wrap">
  <iframe src="/assets/RCP/theory.pdf" title="Reach Control Problem Theory and Demonstration"></iframe>
</div>

### GitHub Repositories
- 2D Demonstration: [2D_RCP_Simplex_Gen](https://github.com/SeshaCharla/2D_RCP_Simplex_Gen)
- 3D Demonstration: [3D_RCP_Simplex_Gen](https://github.com/SeshaCharla/3D_RCP_Simplex_Gen)

## Key Learning and Tools
- Convex optimization (Disciplined Convex Programming via CVX) and Linear Matrix Inequalities (LMIs)
- Computational geometry for formulating convex optimization constraints (CDD library in Python)
- Switching systems, stability, and common Lyapunov functions
- Python
