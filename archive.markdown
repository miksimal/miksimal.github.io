---
layout: page
title: Archive
permalink: /archive/
---

Posts from 2020, when I was teaching myself software engineering and learning serverless cloud in public.

<ul class="post-list">
{%- for post in site.posts -%}
  <li>
    <span class="post-meta">{{ post.date | date: "%b %Y" }}</span>
    <h3><a class="post-link" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
  </li>
{%- endfor -%}
</ul>
