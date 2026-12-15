---
layout: default
title: experience
permalink: /experience/
nav: true
nav_order: 4
---
 
<div class="post">
  <header class="post-header">
    <h1 class="post-title">experience</h1>
  </header>
  <article>
{% assign sections = "university,earlier" | split: "," %}
{% for section in sections %}
<h2>{{ section }}</h2>
{% assign items = site.data.positions | where: "section", section %}
{% for p in items %}
<div style="margin:1.75rem 0;border-bottom:1px solid #eee;padding-bottom:1.5rem;">
  <div style="display:flex;justify-content:space-between;flex-wrap:wrap;gap:0.5rem;">
    <strong>{{ p.title }}</strong>
    <span style="color:gray;font-size:0.9rem;">{{ p.dates }}</span>
  </div>
  <div style="color:var(--global-theme-color);font-size:0.95rem;">{{ p.org }}</div>
  {% if p.people %}<div style="color:gray;font-size:0.85rem;font-style:italic;">{{ p.people }}</div>{% endif %}
  <p style="margin-top:0.5rem;">{{ p.desc }}</p>
  {% if p.details %}
    {% for group in p.details %}
    <div style="margin-top:0.75rem;font-weight:600;font-size:0.95rem;">{{ group.heading }}</div>
    <ul style="margin-top:0.25rem;">
      {% for item in group.items %}<li>{{ item }}</li>{% endfor %}
    </ul>
    {% endfor %}
  {% endif %}
</div>
{% endfor %}
{% endfor %}
  </article>
</div>
 
