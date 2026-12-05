---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
<p class="publications-intro">
  For the complete and up-to-date publication list, please also visit
  <a href="{{ site.author.googlescholar }}" target="_blank" rel="noopener">
    Google Scholar
  </a>.
</p>
{% endif %}

{% assign publications = site.publications | sort: "date" | reverse %}

<div class="publications-list">
  {% for post in publications %}
    {% include archive-single.html %}
  {% endfor %}
</div>

<style>
.publications-intro {
  margin-bottom: 2rem;
  color: #555;
}

.publications-list {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.publication-item {
  width: 100%;
  margin: 0;
  padding: 0;
  border-bottom: 1px solid #e8e8e8;
}

.publication-item .archive__item {
  display: grid;
  grid-template-columns: minmax(180px, 28%) minmax(0, 1fr);
  gap: 1.5rem;
  padding: 1.25rem 0;
  align-items: start;
}

.publication-item__image {
  width: 100%;
  aspect-ratio: 16 / 10;
  overflow: hidden;
  background: #f5f6f8;
  border-radius: 7px;
}

.publication-item__image a {
  display: block;
  width: 100%;
  height: 100%;
}

.publication-item__image img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
  margin: 0;
}

.publication-item__content {
  min-width: 0;
}

.publication-item .archive__item-title {
  margin-top: 0;
  margin-bottom: 0.45rem;
  font-size: 1.05rem;
  line-height: 1.5;
}

.publication-item__meta {
  margin: 0 0 0.65rem;
  color: #777;
  font-size: 0.9rem;
}

.publication-item__excerpt {
  margin: 0.5rem 0;
  color: #444;
  font-size: 0.92rem;
  line-height: 1.65;
}

.publication-item__excerpt p {
  margin-bottom: 0.5rem;
}

.publication-item__citation {
  margin-top: 0.5rem;
  color: #666;
  font-size: 0.85rem;
  line-height: 1.5;
  overflow-wrap: anywhere;
}

.publication-item__links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1rem;
  margin-top: 0.75rem;
  font-size: 0.88rem;
}

.publication-item__links a {
  text-decoration: none;
  color: #245b87;
}

.publication-item__links a:hover {
  text-decoration: underline;
}

@media screen and (max-width: 600px) {
  .publication-item .archive__item {
    grid-template-columns: 1fr;
    gap: 0.8rem;
  }

  .publication-item__image {
    max-width: 100%;
    aspect-ratio: 16 / 9;
  }
}
</style>
