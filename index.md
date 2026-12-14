---
layout: default
title: Artigos
---

<section class="hero">
  <p class="kicker">Backend na prática</p>
  <h1>Java, Spring Boot<br>e sistemas que<br>funcionam de verdade.</h1>
  <p>Sou Alan Aristides, desenvolvedor backend. Aqui registro, em artigos curtos e práticos, o que aprendo construindo microsserviços, APIs REST e mensageria — sem teoria vazia.</p>
  <div class="stack">
    <span>Java</span><span>Spring Boot</span><span>Kafka</span><span>Microsserviços</span><span>APIs REST</span><span>Azure</span>
  </div>
</section>

<h2 class="section-title">Artigos recentes</h2>

<div class="post-grid">
{% for post in site.posts %}
  <a class="post-card" href="{{ post.url | relative_url }}">
    <p class="post-meta">{{ post.date | date: "%d/%m/%Y" }}</p>
    <h2>{{ post.title }}</h2>
    <p>{{ post.excerpt | strip_html | truncate: 170 }}</p>
    {% if post.tags %}
    <div class="tags">{% for tag in post.tags %}<span>{{ tag }}</span>{% endfor %}</div>
    {% endif %}
  </a>
{% endfor %}
</div>
