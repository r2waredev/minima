---
permalink: /archive
layout: page
title: Blog archive
---


<ul>
{% for post in site.posts %}<li><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}</ul>
