---
layout: archive
title: "Publications"
permalink: /publications/
description: "Publications by Mohammad Wardat on fault localization, testing and repair for deep learning software, LLM agents and cloud computing."
author_profile: true
redirect_from:
  - /publication/Deep4Deep
  - /publication/Fault-Localization-CNN
---

{% assign published = site.publications | sort: "date" | reverse %}
{% assign groups = published | group_by_exp: "p", "p.date | date: '%Y'" %}
{% for g in groups %}
<h2 class="pub__year">{{ g.name }}</h2>
<ul class="pub-list">
{% for p in g.items %}<li>{{ p.authors | join: ", " | replace: "Mohammad Wardat", "<strong>Mohammad Wardat</strong>" }}. <a href="{{ p.url }}">{{ p.title }}</a>. <i>{{ p.venue }}</i>.</li>
{% endfor %}</ul>
{% endfor %}
