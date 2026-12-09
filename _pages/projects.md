---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
classes: wide
---

Explore my practical projects in Data Science, Machine Learning,
Natural Language Processing, Deep Learning and Applied AI.

{% assign categories = "Machine Learning,Classical NLP,Deep Learning,Transformers,Generative AI and LLMs,Model Deployment and MLOps" | split: "," %}

{% for category in categories %}
{% assign projects = site.projects | where: "category", category %}
{% if projects.size > 0 %}

<h2>{{ category }}</h2>

<div class="project-gallery" markdown="0">
{% for project in projects %}
<div class="project-card">
<a href="{{ project.url | relative_url }}">
<img src="{{ project.header.teaser | relative_url }}" alt="{{ project.title }}">
</a>
<h3>
<a href="{{ project.url | relative_url }}">{{ project.title }}</a>
</h3>
<p>{{ project.excerpt | strip_html | strip_newlines }}</p>
</div>
{% endfor %}
</div>

{% endif %}
{% endfor %}