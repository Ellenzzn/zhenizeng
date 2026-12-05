---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

<div class="pub-intro">
  <p>
    A selection of my research publications in AI for Science,
    scientific language models, molecular intelligence, and knowledge-enhanced AI.
  </p>
  <p>
    <a href="https://scholar.google.com/citations?user=CM3VSeQAAAAJ&hl=en" target="_blank" rel="noopener">
      Google Scholar
    </a>
  </p>
</div>

{% assign pubs = site.data.publications %}

<div class="publication-list">
{% for pub in pubs %}
  <article class="publication-card">

    {% if pub.image %}
    <div class="publication-image">
      <img
        src="{{ pub.image | relative_url }}"
        alt="{{ pub.title | escape }}"
        loading="lazy"
        onerror="this.parentElement.style.display='none';"
      >
    </div>
    {% endif %}

    <div class="publication-content">

      <div class="publication-meta">
        <span class="publication-year">{{ pub.year }}</span>
        {% if pub.venue %}
          <span class="publication-venue">{{ pub.venue }}</span>
        {% endif %}
      </div>

      <h3 class="publication-title">
        {% if pub.url %}
          <a href="{{ pub.url }}" target="_blank" rel="noopener">
            {{ pub.title }}
          </a>
        {% else %}
          {{ pub.title }}
        {% endif %}
      </h3>

      {% if pub.authors %}
        <p class="publication-authors">{{ pub.authors }}</p>
      {% endif %}

      {% if pub.description %}
        <p class="publication-description">{{ pub.description }}</p>
      {% endif %}

      <div class="publication-links">
        {% if pub.url %}
          <a href="{{ pub.url }}" target="_blank" rel="noopener">Paper ↗</a>
        {% endif %}
        {% if pub.pdf %}
          <a href="{{ pub.pdf | relative_url }}" target="_blank" rel="noopener">PDF ↗</a>
        {% endif %}
        {% if pub.code %}
          <a href="{{ pub.code }}" target="_blank" rel="noopener">Code ↗</a>
        {% endif %}
      </div>

    </div>
  </article>
{% endfor %}
</div>
