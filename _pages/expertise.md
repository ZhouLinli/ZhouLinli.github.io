---
layout: single
title: Explore My Expertise
permalink: /Expertise/
---

I share how I collect and analyze data, build tools, and communicate findings through articles, code samples, and presentations.

## Articles

{% assign research_articles = site.pages | where_exp: 'article', 'article.article_section != nil' %}
{% assign articles = site.posts | concat: research_articles %}
{% comment %}Posts and standalone pages expose different date types. Sort their ISO dates as text.{% endcomment %}
{%- capture article_order -%}
  {%- for article in articles -%}
    {{- article.date | date: '%Y-%m-%dT%H:%M:%S' -}}:{{- forloop.index0 -}}|
  {%- endfor -%}
{%- endcapture -%}
{% assign sorted_articles = article_order | split: '|' | sort | reverse %}
{% for entry in sorted_articles %}
{% assign article_index = entry | split: ':' | last | plus: 0 %}
{% assign article = articles[article_index] %}
### {{ article.title }}

{% if article.expertise_topic %}**{{ article.expertise_topic }}**{% endif %}

{{ article.excerpt | strip_html }}

[Read the article]({{ article.url | relative_url }}){: aria-label="Read {{ article.title | escape }}"}
{% endfor %}

---

## Code & Presentations

### Data Projects

Browse sample code and project examples from my institutional research work, including data reporting, survey analysis, and program evaluation.

[Explore code samples on GitHub](https://github.com/ZhouLinli/RCodes4DataAnalystics)

### Linli Shares Research

Watch presentations, methods explainers, and project walkthroughs on how I work with data and communicate findings to colleagues.

[Watch on YouTube](https://www.youtube.com/@LinliSharesResearch)

---

[← Back to Home]({{ '/' | relative_url }})
