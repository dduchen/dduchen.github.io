---
layout: single
title: "Projects & Apps"
permalink: /projects/
author_profile: true
---

{% assign featured = site.data.apps | where: "embed", true | first %}

## Interactive apps

Interactive R/Shiny tools from my research and consulting work, hosted on [shinyapps.io](https://dduchen.shinyapps.io/). Apps can take a few seconds to wake up.

{% if featured %}
<div class="dd-embed"><iframe src="{{ featured.url }}" title="{{ featured.title }}" loading="lazy"></iframe></div>
{% endif %}

<div class="dd-cards">
{% for app in site.data.apps %}{% include dd-card.html item=app %}{% endfor %}
</div>

## Research projects

<div class="dd-cards">
{% for p in site.data.projects %}{% include dd-card.html item=p %}{% endfor %}
</div>
