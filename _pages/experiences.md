---
layout: page
permalink: /experiences/
title: experiences
description: education, research, and teaching
nav: true
nav_order: 3
---

{% comment %}
  Everything here comes from _data/cv.yml. Logos live in assets/img/logos/.
  The full CV is the PDF at assets/pdf/Bella-Kang-Academic-CV.pdf.
{% endcomment %}

{% assign education = site.data.cv.education %}
{% assign research = site.data.cv.research | sort: 'start_date' | reverse %}
{% assign ut_teaching = site.data.cv.teaching | where_exp: 'r', "r.company != 'Dasique'" %}
{% assign industry = site.data.cv.teaching | where: 'company', 'Dasique' %}

<p class="exp-pdf">
  <a class="btn btn-sm z-depth-0 cv-download" href="{{ '/assets/pdf/Bella-Kang-Academic-CV.pdf' | relative_url }}" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Download full CV (PDF)</a>
</p>

<div class="exp-group">
  <div class="exp-logo">
    <img src="{{ '/assets/img/logos/ut-austin.png' | relative_url }}" alt="The University of Texas at Austin seal">
  </div>
  <div class="exp-body">
    <h2 class="exp-org">The University of Texas at Austin</h2>

    <h3 class="exp-section" id="education">Education</h3>
    <ul class="exp-roles">
      {% for e in education %}
        <li>
          <span class="exp-title">{{ e.studyType }}</span>
          <span class="exp-role">{{ e.line }}</span>
          <em class="exp-period">{{ e.period }}</em>
        </li>
      {% endfor %}
    </ul>

    <h3 class="exp-section" id="research">Research</h3>
    <ul class="exp-roles">
      {% for role in research %}
        <li>
          <span class="exp-title">
            {% if role.link %}<a href="{{ role.link | relative_url }}">{{ role.position }}</a>{% else %}{{ role.position }}{% endif %}{% if role.unit %}, {{ role.unit }}{% endif %}
          </span>
          <span class="exp-role">{{ role.company }}</span>
          <em class="exp-period">{{ role.period }}</em>
        </li>
      {% endfor %}
    </ul>

    <h3 class="exp-section" id="teaching">Teaching and professional work</h3>
    <ul class="exp-roles">
      {% for role in ut_teaching %}
        <li>
          <span class="exp-title">{{ role.position }}</span>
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

<div class="exp-methods" id="methods">
  <h2>Methods and training</h2>
  <p>{{ site.data.cv.methods }}</p>
</div>
