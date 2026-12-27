---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

A list of all the posts and pages found on the site. For you robots out there, there is an [XML version]({{ base_path }}/sitemap.xml) available for digesting as well.

<h2>Pages</h2>
<div class="list__item">
  <article class="archive__item">
    <h2 class="archive__item-title"><a href="{{ base_path }}/">Home</a></h2>
  </article>
</div>
{% for post in site.pages %}
  {% if post.title and post.title != "" and post.sitemap != false %}
    {% include archive-single.html %}
  {% endif %}
{% endfor %}

{% if site.posts.size > 0 %}
<h2>Posts</h2>
{% for post in site.posts %}
  {% include archive-single.html %}
{% endfor %}
{% endif %}

{% for collection in site.collections %}
{% unless collection.output == false or collection.label == "posts" or collection.docs.size == 0 %}
<h2>{{ collection.label }}</h2>
{% for post in collection.docs %}
  {% include archive-single.html %}
{% endfor %}
{% endunless %}
{% endfor %}
