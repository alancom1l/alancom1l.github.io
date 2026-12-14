---
layout: default
title: Artigos
---

# Backend na prática

Notas sobre Java, Spring Boot, microsserviços, Kafka e APIs REST — o que aprendo construindo sistemas de verdade, sem teoria vazia.

<ul class="post-list">
{% for post in site.posts %}
  <li>
    <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
    <p class="post-meta">{{ post.date | date: "%d/%m/%Y" }}</p>
    <p>{{ post.excerpt | strip_html | truncate: 180 }}</p>
  </li>
{% endfor %}
</ul>
