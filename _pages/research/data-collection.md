---
# Lists research articles with article_section: data-collection. Edit each article’s title and excerpt in _pages/research/articles/.
layout: archive
title: Data Collection
permalink: /Research/Data-Collection/
---

{% assign articles = site.pages | where: 'article_section', 'data-collection' | sort: 'date' | reverse %}
{% for article in articles %}
### [{{ article.title }}]({{ article.url | relative_url }})

{{ article.excerpt }}
{% endfor %}

[← Back to Analytics & BI Experience]({{ '/#research--analytics-experience' | relative_url }})
