---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
<p>
  You can also find my articles on
  <a href="{{ site.author.googlescholar }}" target="_blank" rel="noopener">
    Google Scholar
  </a>.
</p>
{% endif %}

{% assign papers = site.publications | sort: "date" | reverse %}

<div class="publication-list">
  {% for post in papers %}
    {% include publication-card.html post=post %}
  {% endfor %}
</div>

<p class="publication-note">
  * Equal contribution. † Corresponding author.
</p>
