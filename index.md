---
title: Diego Millerand
layout: default
---

<style>
  body:has(.portfolio-home) .site-header, body:has(.portfolio-home) .site-footer { display: none; }
  .portfolio-nav { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: .75rem; margin-bottom: 2rem; }
  .portfolio-nav a { display: block; padding: .5rem .25rem; text-align: center; border: 1px solid currentColor; border-radius: 999px; }
  .portfolio-home section + section { margin-top: 2rem; }
  .project-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 1rem; }
  .project-grid a { display: block; text-align: center; overflow-wrap: anywhere; }
  .project-grid img { display: block; width: 100%; aspect-ratio: 1; object-fit: cover; border-radius: 12px; margin-bottom: .4rem; }\n  @media (max-width: 600px) { .project-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: .75rem; } }
</style>

<div class="portfolio-home">
<nav class="portfolio-nav" aria-label="Portfolio sections">
  <a href="#about">About me</a>
  <a href="#projects">Projects</a>
  <a href="#contact">Contact</a>
</nav>
<section>
  <h1>Diego Millerand</h1>
  <p>Robotics, Mechatronics and Embedded Software Engineer</p>
  <p>I design mechanisms, program robot motion, and test prototypes.</p>
</section>
<section id="about">
  <h2>About me</h2>
  <p>A graduate of ESIGELEC and Cranfield University, I combine mechanical design, simulation and embedded programming in my projects. I aim to develop mobile robots from modelling through functional testing, with a particular interest in navigation and perception in both research and industry.</p>
  <p><a href="{{ '/assets/docs/Diego_Millerand_CV_EN.pdf' | relative_url }}" target="_blank" rel="noopener">View my CV (PDF, opens in a new tab)</a></p>
</section>
<section id="projects">
  <h2>Projects</h2>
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
</section>
<section id="contact">
  <h2>Contact</h2>
  <ul>
    <li><a href="mailto:diego.millerand@gmail.com">diego.millerand@gmail.com</a></li>
    <li><a href="https://www.linkedin.com/in/diego-millerand-b69a3b23a">LinkedIn</a></li>
    <li><a href="tel:+33761367371">+33 7 61 36 73 71</a></li>
  </ul>
</section>
</div>
