---
title: Diego Millerand
layout: default
---

<style>
body:has(.portfolio-home) .site-footer { display:none; }
.portfolio-home section + section { margin-top:2rem; }
.portfolio-hero { padding:clamp(1.25rem,5vw,3rem); border-radius:24px; background:radial-gradient(ellipse at top right,#284e83,#101e36 72%); color:#fff; }
.portfolio-hero h1 { font-size:clamp(2rem,6vw,3.8rem); line-height:1.04; letter-spacing:-.04em; margin-bottom:.65rem; }
.portfolio-hero .role { color:#bcd8ff; font-weight:600; }
.portfolio-hero p:last-child { margin-bottom:0; }
.icon-links { display:flex; flex-wrap:wrap; gap:.65rem; }
.icon-link { display:inline-flex; align-items:center; gap:.5rem; border:1px solid #c5d5ee; border-radius:12px; padding:.55rem .75rem; background:#f2f7ff; color:#164584; overflow-wrap:anywhere; }
.icon-link:hover,.icon-link:focus-visible { background:#e1edff; }
.icon-link svg { width:20px; height:20px; flex:none; fill:none; stroke:currentColor; stroke-width:1.7; stroke-linecap:round; stroke-linejoin:round; }
.project-grid { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:1rem; }
.project-grid a { display:block; text-align:center; overflow-wrap:anywhere; }
.project-grid img { display:block; width:100%; aspect-ratio:1; object-fit:cover; border-radius:12px; margin-bottom:.4rem; }
@media (max-width:600px) { .project-grid { grid-template-columns:repeat(2,minmax(0,1fr)); gap:.75rem; } }
</style>

<div class='portfolio-home'>
<section class='portfolio-hero'>
  <h1>Diego Millerand</h1>
  <p class='role'>Robotics, Mechatronics and Embedded Software Engineer</p>
  <p>I design mechanisms, program robot motion, and test prototypes.</p>
</section>
<section id='about'>
  <h2>About me</h2>
  <p>A graduate of ESIGELEC and Cranfield University, I combine mechanical design, simulation and embedded programming in my projects. I aim to develop mobile robots from modelling through functional testing, with a particular interest in navigation and perception in both research and industry.</p>
  <a class='icon-link' href='{{ "/assets/docs/Diego_Millerand_CV_EN.pdf" | relative_url }}' target='_blank' rel='noopener' aria-label='View my CV (PDF, opens in a new tab)'><svg viewBox='0 0 24 24' aria-hidden='true'><path d='M6 3h8l4 4v14H6z M14 3v5h4 M9 12h6 M9 16h6'/></svg>View my CV (PDF)</a>
</section>
<section id='projects'>
  <h2>Projects</h2>
  {% assign featured = 'BLADECRAWLER|2026-12-24-hexapod.md|hexapod.jpg,CRIMSONBOT|2026-12-24-mars-rover.md|rover.jpg,FACEBOT|2026-12-28-facebot.md|robot.jpg,HYPERCELL|2026-12-28-hypercell.md|cell.png' | split: ',' %}
  <div class='project-grid'>
  {% for entry in featured %}
  {% assign project = entry | split: '|' %}
  {% for post in site.posts %}
  {% assign filename = post.path | split: '/' | last %}
  {% if filename == project[1] %}
    <a href='{{ post.url | relative_url }}'><img src='{{ project[2] | prepend: "/assets/images/" | relative_url }}' alt=''><span>{{ project[0] }}</span></a>
  {% break %}
  {% endif %}
  {% endfor %}
  {% endfor %}
  </div>
</section>
<section id='contact'>
  <h2>Contact</h2>
  <div class='icon-links'>
    <a class='icon-link' href='mailto:diego.millerand@gmail.com'><svg viewBox='0 0 24 24' aria-hidden='true'><rect x='3' y='5' width='18' height='14' rx='2'/><path d='m3 7 9 6 9-6'/></svg>diego.millerand@gmail.com</a>
    <a class='icon-link' href='https://www.linkedin.com/in/diego-millerand-b69a3b23a'><svg viewBox='0 0 24 24' aria-hidden='true'><rect x='3' y='3' width='18' height='18' rx='3'/><path d='M8 11v6 M8 7.5h.01 M12 17v-6 M12 13a2.5 2.5 0 0 1 5 0v4'/></svg>LinkedIn</a>
    <a class='icon-link' href='tel:+33761367371'><svg viewBox='0 0 24 24' aria-hidden='true'><path d='M7 3H4a1 1 0 0 0-1 1c0 9 8 17 17 17a1 1 0 0 0 1-1v-3l-5-2-2 2c-3-1-6-4-7-7l2-2z'/></svg>+33 7 61 36 73 71</a>
  </div>
</section>
</div>
