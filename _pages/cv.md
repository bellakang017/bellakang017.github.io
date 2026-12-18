---
layout: page
permalink: /cv/
title: cv
nav: true
nav_order: 5
description: Education, research experience, and teaching.
---

{% comment %}
  Entries live in _data/cv.yml. This page reuses al-folio's CV entry templates
  so research and teaching can be separate sections.
{% endcomment %}

<p><a class="btn btn-sm z-depth-0 cv-download" href="{{ '/assets/pdf/Bella-Kang-Academic-CV.pdf' | relative_url }}" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Download the full CV (PDF, 4 pages)</a></p>

<div class="cv">
  <a class="anchor" id="education"></a>
  <div class="card mt-3 p-3">
    <h3 class="card-title font-weight-medium">Education</h3>
    <div>
      {% assign entries = site.data.cv.education %}
      {% include cv/education.liquid %}
    </div>
  </div>

  <a class="anchor" id="research-experience"></a>
  <div class="card mt-3 p-3">
    <h3 class="card-title font-weight-medium">Research experience</h3>
    <div>
      {% assign entries = site.data.cv.research %}
      {% include cv/experience.liquid %}
    </div>
  </div>

  <a class="anchor" id="teaching"></a>
  <div class="card mt-3 p-3">
    <h3 class="card-title font-weight-medium">Teaching and professional work</h3>
    <div>
      {% assign entries = site.data.cv.teaching %}
      {% include cv/experience.liquid %}
    </div>
  </div>

  <a class="anchor" id="methods"></a>
  <div class="card mt-3 p-3">
    <h3 class="card-title font-weight-medium">Methods and training</h3>
    <p class="card-text font-weight-light">{{ site.data.cv.methods }}</p>
  </div>
</div>
