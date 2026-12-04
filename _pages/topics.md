---
layout: archive
title: "Topics"
permalink: /topics/
author_profile: true
---

{% include base_path %}

<ul>
{% for topic in site.data.topics %}
  <li><a href="#{{ topic | slugify }}">{{ topic }}</a></li>
{% endfor %}
</ul>

{% for topic in site.data.topics %}
<h2 id="{{ topic | slugify }}">{{ topic }}</h2>

{% assign pubs = site.publications | where_exp: "item", "item.tags contains topic" | sort: "date" | reverse %}
{% if pubs.size > 0 %}
<h3>Publications</h3>
<ul>
{% for item in pubs %}
  <li><a href="{{ base_path }}{{ item.url }}">{{ item.title }}</a> ({{ item.date | date: "%Y" }})</li>
{% endfor %}
</ul>
{% endif %}

{% assign blog = site.posts | where_exp: "item", "item.tags contains topic" %}
{% if blog.size > 0 %}
<h3>Blog posts</h3>
<ul>
{% for item in blog %}
  <li><a href="{{ base_path }}{{ item.url }}">{{ item.title }}</a> ({{ item.date | date: "%-d %B %Y" }})</li>
{% endfor %}
</ul>
{% endif %}
{% endfor %}
