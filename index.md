---
title: Diego Millerand
layout: default
---

<p>Mechatronics Engineer · Design, Integration &amp; Testing</p>

<p>
  <a href="{{ '/assets/docs/Diego_Millerand_CV_EN.pdf' | relative_url }}"
     target="_blank" rel="noopener">
    View my CV (PDF, opens in a new tab)
  </a>
</p>

<h2>Projects</h2>

<style>
  .project-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 1rem; }
  .project-grid a { display: block; text-align: center; overflow-wrap: anywhere; }
  .project-grid img { display: block; width: 100%; aspect-ratio: 1; object-fit: cover; border-radius: 12px; margin-bottom: .4rem; }
  @media (max-width: 600px) { .project-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: .75rem; } }
</style>

{% assign featured = 'BLADECRAWLER|2026-12-24-hexapod.md|hexapod.jpg,CRIMSONBOT|2026-12-24-mars-rover.md|rover.jpg,FACEBOT|2026-12-28-facebot.md|robot.jpg,HYPERCELL|2026-12-28-hypercell.md|cell.png' | split: ',' %}
<div class="project-grid">
{% for entry in featured %}
{% assign project = entry | split: '|' %}
{% for post in site.posts %}
{% assign filename = post.path | split: '/' | last %}
{% if filename == project[1] %}
  <a href="{{ post.url | relative_url }}">
    <img src="{{ project[2] | prepend: '/assets/images/' | relative_url }}" alt="">
    <span>{{ project[0] }}</span>
  </a>
{% break %}
{% endif %}
{% endfor %}
{% endfor %}
</div>
