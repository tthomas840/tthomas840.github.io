---
layout: page
title: AI-Assisted Bilingual Ebooks
description: An in-development project exploring how an AI agent can support engagement with bilingual ebooks, minority-language media, and active language use.
permalink: /applied-ai/ai-assisted-bilingual-ebooks/
page_class: applied-ai-page-content
---

<article class="applied-detail applied-detail--ebooks">
  <p class="applied-card-meta">Language and educational technology <span aria-hidden="true">·</span> <span class="applied-status">In development</span></p>
  <p class="applied-detail-subtitle">Exploring AI-supported engagement with minority-language media</p>
  <div class="applied-detail-book" aria-hidden="true"><span class="applied-book"></span></div>

  <h2>Overview</h2>
  <p>This independent project explores how an AI agent might help people engage more deeply with bilingual ebooks and minority-language media. By asking engaging questions during reading, the agent could invite readers to discuss a story and actively use the languages it features.</p>
  <p>The idea was inspired by my earlier work on Spanish–English conversational-agent educational media projects with the Converse to Learn group. This project is separate from, and not affiliated with, Converse to Learn. It brings that experience together with my interest in bilingual literacy, minority-language use, and responsible human-centered AI.</p>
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
