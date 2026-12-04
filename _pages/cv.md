---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
{% assign education_items = site.education | sort: "date" | reverse %}
<ul>
{% for item in education_items %}
    <li>
      <a href="{{ item.url | relative_url }}">{{ item.title }}</a>, {{ item.venue }}
      {% if item.dates %}<br>{{ item.dates }}{% endif %}
    </li>
{% endfor %}
</ul>

Work experience
======
<ul>
{% assign jobs = site.experience | sort: "date" | reverse %}
{% for job in jobs %}
  <li><strong>{{ job.title }}</strong>
  {%- case job.type -%}
    {%- when "research" -%}
      , {{ job.project }}, {{ job.institution }}
    {%- when "teaching" -%}
      , {{ job.department }}, {{ job.institution }}
    {%- when "industry" or "general" -%}
      , {{ job.organization }}, {{ job.location }}
    {%- when "administrative" -%}
      , {{ job.department }}, {{ job.organization }}
  {%- endcase %} ({{ job.period }})
  {% if job.type == "research" and job.supervisor %}
    <br>Supervisor: {{ job.supervisor }}
  {% endif %}
  {% if job.duties %}
    <br>Duties included:
    <ul>
    {% for duty in job.duties %}
      <li>{{ duty }}</li>
    {% endfor %}
    </ul>
  {% endif %}
  </li>
{% endfor %}
</ul>
  
Skills
======
* Skill 1
* Skill 2
  * Sub-skill 2.1
  * Sub-skill 2.2
  * Sub-skill 2.3
* Skill 3

Professional Memberships
======
<ul>
{% assign memberships = site.memberships | sort: "date" | reverse %}
{% for membership in memberships %}
    <li><strong>{{ membership.title }}</strong>{% if membership.postnominal %}, {{ membership.postnominal }}{% endif %}, {{ membership.organization }} ({{ membership.period }})
  {% if membership.number and membership.number != "" %}
    <br>Membership/registration number: {{ membership.number }}
  {% endif %}
  </li>
{% endfor %}
</ul>

Service and :eadership
======
<ul>
{% assign entries = site.service | sort: "date" | reverse %}
{% for entry in entries %}
  <li><strong>{{ entry.title }}</strong>
  {%- case entry.type -%}
    {%- when "review" or "society" -%}
      , {{ entry.organization }}
    {%- when "organiser" -%}
      , {{ entry.event }}, {{ entry.institution }}
    {%- when "committee" -%}
      , {{ entry.organization }}, {{ entry.department }}, {{ entry.institution }}
    {%- when "outreach" -%}
      , {{ entry.event }}
  {%- endcase %} ({{ entry.period }})</li>
{% endfor %}
</ul>

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
  
Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
