---
layout: page
permalink: /experiences/
title: experiences
description: research and industry experiences
nav: true
nav_order: 3
---

{% comment %}
  Each group shows one logo beside its roles. Roles come from _data/cv.yml.
  Logos live in assets/img/logos/. To drop a group, delete its <div class="exp-group"> block.
{% endcomment %}

{% assign ut_roles = site.data.cv.research | sort: 'start_date' | reverse %}
{% assign industry = site.data.cv.teaching | where: 'company', 'Dasique' %}

<div class="exp-group">
  <div class="exp-logo">
    <img src="{{ '/assets/img/logos/ut-austin.png' | relative_url }}" alt="The University of Texas at Austin seal">
  </div>
  <div class="exp-body">
    <h2 class="exp-org">The University of Texas at Austin</h2>
    <ul class="exp-roles">
      {% for role in ut_roles %}
        <li>
          <span class="exp-title">
            {% if role.link %}<a href="{{ role.link | relative_url }}">{{ role.position }}</a>{% else %}{{ role.position }}{% endif %}{% if role.unit %}, {{ role.unit }}{% endif %}
          </span>
          <span class="exp-role">{{ role.company }}</span>
          <em class="exp-period">{{ role.period }}</em>
        </li>
      {% endfor %}
    </ul>
  </div>
</div>

<div class="exp-group">
  <div class="exp-logo">
    <img src="{{ '/assets/img/logos/dasique.png' | relative_url }}" alt="Dasique logo">
  </div>
  <div class="exp-body">
    <h2 class="exp-org">Dasique</h2>
    <ul class="exp-roles">
      {% for role in industry %}
        <li>
          <span class="exp-title">{{ role.position }}</span>
          <span class="exp-role">{{ role.location }}</span>
          <em class="exp-period">{{ role.period }}</em>
        </li>
      {% endfor %}
    </ul>
  </div>
</div>

<p class="exp-more"><a href="{{ '/cv/' | relative_url }}">Details of each role on the CV page →</a></p>
