---
layout: single
title: Explore My Expertise
permalink: /Expertise/
author_profile: false
external_articles:
  - title: "LLM-based AI for IR: Approaches and Strategies"
    date: "2025-06-06"
    expertise_topic: "eAIR Featured Article"
    external_url: "https://www.airweb.org/article/2025/06/06/llm-based-ai-for-ir--approaches-and-strategies"
---

I share how I collect and analyze data, build tools, and communicate findings through articles, code samples, and presentations.

## Articles

{% assign research_articles = site.pages | where_exp: 'article', 'article.article_section != nil' %}
{% assign articles = site.posts | concat: research_articles | concat: page.external_articles %}
{% comment %}Article entries expose different date types. Sort their ISO dates as text.{% endcomment %}
{%- capture article_order -%}
  {%- for article in articles -%}
    {{- article.date | date: '%Y-%m-%dT%H:%M:%S' -}}:{{- forloop.index0 -}}|
  {%- endfor -%}
{%- endcapture -%}
{% assign sorted_articles = article_order | split: '|' | sort | reverse %}
{% for entry in sorted_articles %}
{% assign article_index = entry | split: ':' | last | plus: 0 %}
{% assign article = articles[article_index] %}
<details class="expertise-article">
<summary>
  <span class="expertise-article__title">{{ article.title | escape }}</span>
  {% if article.expertise_topic %}<span class="expertise-topic expertise-topic--{{ article.expertise_topic | slugify }}">{{ article.expertise_topic | escape }}</span>{% endif %}
</summary>
<div class="expertise-article__body" markdown="1">

{% if article.external_url %}
[Read on AIR]({{ article.external_url }}){: aria-label="Read {{ article.title | escape }} on AIR"}
{% else %}
{{ article.excerpt | strip_html }}

[Read the article]({{ article.url | relative_url }}){: aria-label="Read {{ article.title | escape }}"}
{% endif %}

</div>
</details>

{% endfor %}

---

## Code & Presentations

### Data Projects

Browse sample code and project examples from my institutional research work, including data reporting, survey analysis, and program evaluation.

[Explore code samples on GitHub](https://github.com/ZhouLinli/RCodes4DataAnalytics)

### Linli Shares Research

Watch presentations, methods explainers, and project walkthroughs on how I work with data and communicate findings to colleagues.

[Watch on YouTube](https://www.youtube.com/@LinliSharesResearch)

---

[← Back to Home]({{ '/' | relative_url }}){: .expertise-home-link}
