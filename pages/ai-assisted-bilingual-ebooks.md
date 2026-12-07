---
layout: page
title: AI-Assisted Bilingual Ebooks
description: An in-development creative initiative exploring AI-assisted bilingual storytelling and minority-language digital media.
permalink: /applied-ai/ai-assisted-bilingual-ebooks/
page_class: applied-ai-page-content
---

<article class="applied-detail applied-detail--ebooks">
  <p class="applied-card-meta">Language and creative media <span aria-hidden="true">·</span> <span class="applied-status">In development</span></p>
  <p class="applied-detail-subtitle">Exploring AI-assisted storytelling and minority-language digital media</p>
  <div class="applied-detail-book" aria-hidden="true"><span class="applied-book"></span></div>

  <h2>Overview</h2>
  <p>An independent creative initiative exploring how AI-assisted storytelling and digital publishing can support the development of engaging bilingual literature, with a particular interest in minority languages.</p>
  <p>The project brings together my background in language science, cognition, and human-centered AI with an interest in creative writing, bilingual literacy, and linguistic diversity. I am interested in how AI can support creative production while people remain responsible for the stories, editorial decisions, and linguistic and cultural quality.</p>
  <p>Potential language pairings include Basque–Spanish and Welsh–English. Further information, book previews, and publication details will be added as the project develops.</p>

  {% assign book_details = site.data.applied_ai_books %}
  {% if book_details.books.size > 0 %}
    <h2>Books</h2>
    <div class="applied-book-list">
      {% for book in book_details.books %}
        <section class="applied-book-item{% unless book.cover %} applied-book-item--text{% endunless %}">
          {% if book.cover %}<img src="{{ book.cover | relative_url }}" alt="{{ book.cover_alt | escape }}">{% endif %}
          <div>
            <h3>{{ book.title }}</h3>
            {% if book.description %}<p>{{ book.description }}</p>{% endif %}
            {% if book.editions %}<p><strong>Language editions:</strong> {{ book.editions | join: ', ' }}</p>{% endif %}
            {% if book.publication %}<p>{{ book.publication }}</p>{% endif %}
            <div class="applied-links">
              {% if book.sample_url %}<a href="{{ book.sample_url }}">Sample pages</a>{% endif %}
              {% if book.purchase_url %}<a href="{{ book.purchase_url }}">Purchase</a>{% endif %}
              {% if book.download_url %}<a href="{{ book.download_url }}">Download</a>{% endif %}
            </div>
          </div>
        </section>
      {% endfor %}
    </div>
  {% endif %}
  {% if book_details.editorial_process %}<h2>Creative and editorial process</h2><p>{{ book_details.editorial_process }}</p>{% endif %}
  {% if book_details.quality_assurance %}<h2>Linguistic and cultural review</h2><p>{{ book_details.quality_assurance }}</p>{% endif %}

  <p><a class="applied-back" href="{{ '/applied-ai/' | relative_url }}">Back to Applied AI</a></p>
</article>
