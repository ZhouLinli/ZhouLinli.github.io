---
# The visitor sitemap is generated from titled pages and published posts. Set sitemap_list: false on a page to omit it from this list.
layout: archive
title: Sitemap
permalink: /sitemap/
sitemap_list: false
---

<ul>
{% for item in site.pages %}
{% if item.title and item.sitemap_list != false %}
  <li><a href="{{ item.url | relative_url }}">{{ item.title | escape }}</a></li>
{% endif %}
{% endfor %}
{% for post in site.posts %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></li>
{% endfor %}
</ul>
