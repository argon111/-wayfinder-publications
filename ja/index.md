---
layout: default
title: 日本語
lang: ja
permalink: /ja/
---
<section class="page-intro"><p class="eyebrow">WAYFINDER / 日本語版</p><h1>研究とエッセイ</h1><p class="lead">世界の仕組みを、証拠から考える。前提を明らかにし、分かっていることの範囲を超えずに結論を導くための調査と記録です。</p></section>
<section class="article-list"><div class="section-heading"><h2>新着記事</h2><span>JA</span></div>
{% assign articles = site.pages | where: "lang", "ja" | where: "layout", "article" | sort: "date" | reverse %}
{% if articles.size > 0 %}
{% for article in articles %}
<article class="article-card"><p class="article-meta">{{ article.date | date: "%Y年%-m月%-d日" }}</p><h3><a href="{{ article.url | relative_url }}">{{ article.title | escape }}</a></h3>{% if article.description %}<p>{{ article.description | escape }}</p>{% endif %}<a class="text-link" href="{{ article.url | relative_url }}">記事を読む →</a></article>
{% endfor %}
{% else %}
<p class="empty-state">最初の日本語版を準備中です。編集・確認を経た記事は、こちらに掲載されます。</p>
{% endif %}
</section>