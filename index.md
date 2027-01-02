---
layout: default
title: Computational Diversions
---
Programming puzzles for the computationally curious. Pick a problem and bring your favorite language.

***Note*:** Not all parts to all problems have solutions yet. These are marked <span style="color:#AA0000">[IN DEVELOPMENT]</span>. I like to challenge myself. The sample data has an answer, but there is a chance it might not be correct as I am still developing the problem.

{% assign problems = site.pages | where: "layout", "problem" | sort: "title" %}
{% for problem in problems %}
<article>
<h2><a href="{{ problem.url | relative_url }}">{{ problem.title | escape }}</a></h2>
{{ problem.summary | escape }}
</article>
{% endfor %}
