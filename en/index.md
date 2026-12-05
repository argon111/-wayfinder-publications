---
layout: default
title: English
lang: en
permalink: /en/
---
<section class="page-intro"><p class="eyebrow">WAYFINDER / ENGLISH EDITION</p><h1>Research &amp; essays</h1><p class="lead">Selected investigations into how the world works: evidence first, assumptions made visible, and conclusions kept proportionate to what is known.</p></section>
<section class="article-list"><div class="section-heading"><h2>Latest publications</h2><span>EN</span></div>
{% assign articles = site.pages | where: "lang", "en" | where: "layout", "article" | sort: "date" | reverse %}
{% if articles.size > 0 %}
{% for article in articles %}
<article class="article-card"><p class="article-meta">{{ article.date | date: "%B %-d, %Y" }}</p><h3><a href="{{ article.url | relative_url }}">{{ article.title | escape }}</a></h3>{% if article.description %}<p>{{ article.description | escape }}</p>{% endif %}<a class="text-link" href="{{ article.url | relative_url }}">Read article →</a></article>
{% endfor %}
{% else %}
<p class="empty-state">The first English edition is being prepared. Publications will appear here after editorial review.</p>
{% endif %}
</section>