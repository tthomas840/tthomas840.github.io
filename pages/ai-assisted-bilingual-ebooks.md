---
layout: page
title: AI-Assisted Bilingual Ebooks
description: An in-development project exploring AI-supported bilingual reading and minority-language use through engaging questions from a conversational agent.
permalink: /applied-ai/ai-assisted-bilingual-ebooks/
page_class: applied-ai-page-content
---

<article class="applied-detail applied-detail--ebooks">
  <p class="applied-card-meta">Language and educational technology <span aria-hidden="true">·</span> <span class="applied-status">In development</span></p>
  <p class="applied-detail-subtitle">Interactive bilingual reading with an AI conversation partner</p>
  <div class="applied-detail-book" aria-hidden="true"><span class="applied-book"></span></div>

  <h2>Overview</h2>
  <p>This independent project explores bilingual ebooks that readers can engage with alongside an AI agent. The agent would ask engaging questions during reading, creating opportunities to use both languages and discuss the story rather than simply read it from start to finish.</p>
  <p>The aim is to support bilingual literacy and meaningful use of minority languages through interactive reading. My approach draws on language science, cognition, and human-centered AI, with attention to the quality of the questions and the linguistic and cultural integrity of each book.</p>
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
