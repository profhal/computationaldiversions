---
layout: default
title: Computational Diversions
---
Programming puzzles for the computationally curious. Pick a problem and bring your favorite language.

***Author note*:** Not all parts to all problems have solutions yet. Sometimes I like to challenge myself. If an answer is *TBD*, the data has not been verified. I expect the problem has an answer (*i.e.*, a solution is possible), I just haven't found/posted the answer.

{% assign problems = site.pages | where: "layout", "problem" | sort: "title" %}
{% for problem in problems %}
<article>
<h2><a href="{{ problem.url | relative_url }}">{{ problem.title | escape }}</a></h2>
{{ problem.summary | escape }}
</article>
{% endfor %}
