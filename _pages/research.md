---
layout: page
title: research
permalink: /research/
description: Research notes on human–AI interaction and virtual environments.
nav: true
nav_order: 2
---

<!-- Cards are generated from the files in _projects/, ordered by "importance" -->
<div class="projects">
  {% assign sorted_projects = site.projects | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>

## collaborative research

As co-principal investigator on a funded health communication study, I work with colleagues in sociology and nursing to examine role strain, self-silencing, and help-seeking among Korean American midlife women. I helped refine bilingual survey measures and conduct and code interviews. On the HERO project, I help facilitate conversations about what students would welcome from robots in residence halls and where they would draw a boundary.

[Read about my roles and contributions →]({{ '/cv/#research-experience' | relative_url }})
