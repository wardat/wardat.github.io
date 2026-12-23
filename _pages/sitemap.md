---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

## Pages

* [About Me](/)
{% for l in site.data.navigation.main %}* [{{ l.title }}]({{ l.url }})
{% endfor %}
{% for c in site.collections %}{% if c.label != "posts" %}
## {{ c.label | capitalize }}

{% for d in c.docs %}* [{{ d.title }}]({{ d.url }})
{% endfor %}{% endif %}{% endfor %}
