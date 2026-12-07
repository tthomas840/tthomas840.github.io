---
layout: page
title: Applied AI
description: Independent AI projects across research, technology, language, and creative media by Trisha B. Thomas.
permalink: /applied-ai/
page_class: applied-ai-page-content
---

<div class="applied-ai-page">
  <p class="applied-intro">Exploring the practical applications of artificial intelligence across research, technology, language, and creative media. My independent projects bring together behavioral science, human-centered design, and emerging AI capabilities to develop thoughtful and responsible applications.</p>

  <div class="applied-grid">
    {% for project in site.data.applied_ai %}
      {% include applied-ai-card.html project=project %}
    {% endfor %}
  </div>
</div>
