---
layout: page
title: Academic Experience
nav_title: Research
subtitle: "Doctoral, master's, and laboratory research in nonlinear control, system identification, fault diagnostics, and embedded hardware."
permalink: /research/
wide: true
---

<div class="list-intro">
  <span>Selected research projects from Purdue University and industry collaborations.</span>
  {%- if site.scholar_url -%}
  <a class="btn btn-secondary" href="{{ site.scholar_url }}" target="_blank" rel="noopener noreferrer">
    <span>Google Scholar Profile &nearr;</span>
  </a>
  {%- endif -%}
</div>

<div class="cards-grid">
  {%- for project in site.research -%}
  <article class="card">
    {%- if project.image -%}
    <a class="card-media" href="{{ project.url | relative_url }}">
      <img src="{{ project.image | relative_url }}" alt="{{ project.title | escape }}" loading="lazy">
    </a>
    {%- endif -%}
    <div class="card-body">
      <h2 class="card-title">
        <a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a>
      </h2>
      {%- if project.summary -%}
      <p class="card-summary">{{ project.summary | escape }}</p>
      {%- endif -%}
      <a class="card-cta" href="{{ project.url | relative_url }}">Explore research &rarr;</a>
    </div>
  </article>
  {%- endfor -%}
</div>
