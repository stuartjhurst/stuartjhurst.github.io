---
layout: archive
title: "Topics"
permalink: /topics/
author_profile: true
---

{% include base_path %}

<ul>
{% for topic in site.data.topics %}
  {% assign pubs = site.publications | where_exp: "item", "item.tags contains topic" %}
  {% assign blog = site.posts | where_exp: "item", "item.tags contains topic" %}
  {% assign total = pubs.size | plus: blog.size %}
  {% if total > 0 %}
  <li><a href="#{{ topic | slugify }}">{{ topic }}</a> ({{ total }})</li>
  {% endif %}
{% endfor %}
</ul>

{% for topic in site.data.topics %}
{% assign pubs = site.publications | where_exp: "item", "item.tags contains topic" | sort: "date" | reverse %}
{% assign blog = site.posts | where_exp: "item", "item.tags contains topic" %}
{% assign total = pubs.size | plus: blog.size %}
{% if total > 0 %}
<h2 id="{{ topic | slugify }}">{{ topic }}</h2>

{% if pubs.size > 0 %}
<h3>Publications</h3>
<ul>
{% for item in pubs %}
  <li><a href="{{ base_path }}{{ item.url }}">{{ item.title }}</a> ({{ item.date | date: "%Y" }})</li>
{% endfor %}
</ul>
{% endif %}

{% if blog.size > 0 %}
<h3>Blog posts</h3>
<ul>
{% for item in blog %}
  <li><a href="{{ base_path }}{{ item.url }}">{{ item.title }}</a> ({{ item.date | date: "%-d %B %Y" }})</li>
{% endfor %}
</ul>
{% endif %}
{% endif %}
{% endfor %}
