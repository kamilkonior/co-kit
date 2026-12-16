---
title: Articles
description: Short essays on working with coding agents without losing your grip on the codebase.
permalink: /articles/
---

# Articles

Short notes on working with coding agents on real software.

{% assign ordered_posts = site.posts | reverse %}
<ul class="post-list">
{% for post in ordered_posts %}
  <li>
    <a class="post-link" href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <span class="post-meta">{{ post.date | date: "%b %-d, %Y" }}</span>
    {% if post.description %}
      <p class="post-desc">{{ post.description }}</p>
    {% endif %}
  </li>
{% endfor %}
</ul>
