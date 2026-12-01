---
# Lists published files in _posts/ automatically. Edit a post’s title and excerpt in that post file.
layout: archive
title: "Professional & Personal Development"
permalink: /Synthesis/Development/
---

{% for article in site.posts %}
### [{{ article.title }}]({{ article.url | relative_url }})

{{ article.excerpt }}
{% endfor %}

[← Back to Analytics & BI Experience]({{ '/#research--analytics-experience' | relative_url }})
