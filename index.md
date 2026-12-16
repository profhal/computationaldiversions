---
layout: default
title: Computational Diversions
---
Programming puzzles for the computationally curious. Pick a problem and bring your favorite language.

{% assign problems = site.pages | where: "layout", "problem" | sort: "date" | reverse %}
{% for problem in problems %}
<article>
<small>{{ problem.date | date: "%B %-d, %Y" }}</small>
<h2><a href="{{ problem.url | relative_url }}">{{ problem.title | escape }}</a></h2>
{{ problem.summary | escape }}
</article>
{% endfor %}
