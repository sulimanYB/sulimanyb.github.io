---
layout: archive
title: "Research Projects"
permalink: /research-projects/
author_profile: true
classes: wide
---

Selected research projects undertaken during my doctoral and
postdoctoral research, focusing on applied AI, machine learning
and scientific data analysis.

<div class="project-gallery" markdown="0">
{% for project in site.research_projects %}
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