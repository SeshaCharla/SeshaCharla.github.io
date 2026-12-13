---
layout: page
title: Professional Experience
nav_title: Experience
subtitle: "Industry roles across medical robotics, vision-based estimation, electromagnetic levitation, and spacecraft thermal systems."
permalink: /projects/
wide: true
---

<div class="cards-grid">
  {%- assign sorted_projects = site.projects | sort: "order" -%}
  {%- for project in sorted_projects -%}
  <article class="card">
    {%- if project.image -%}
    <a class="card-media" href="{{ project.url | relative_url }}">
      <img src="{{ project.image | relative_url }}" alt="{{ project.title | escape }}" loading="lazy">
    </a>
    {%- endif -%}
    <div class="card-body">
      {%- if project.date_range or project.start_date or project.location -%}
      <div class="card-meta">
        {%- if project.date_range -%}
        <span>{{ project.date_range | escape }}</span>
        {%- elsif project.start_date -%}
        <span>{{ project.start_date | date: "%B %Y" }}{% if project.end_date %} &ndash; {{ project.end_date | date: "%B %Y" }}{% endif %}</span>
        {%- endif -%}
        {%- if project.location -%}
        <span>&middot; {{ project.location | escape }}</span>
        {%- endif -%}
      </div>
      {%- endif -%}
      <h2 class="card-title">
        <a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a>
      </h2>
      {%- if project.summary -%}
      <p class="card-summary">{{ project.summary | escape }}</p>
      {%- endif -%}
      <a class="card-cta" href="{{ project.url | relative_url }}">Read case study &rarr;</a>
    </div>
  </article>
  {%- endfor -%}
</div>
