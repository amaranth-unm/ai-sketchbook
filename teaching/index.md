---
layout: sketchbook
title: Sketches
date: 2026-04-01
wide: true
body-class: teaching-cards-page
---

{% assign section_pages = site.pages
  | where_exp: "item", "item.dir == page.dir"
  | where_exp: "item", "item.name != 'index.md'"
  | where_exp: "item", "item.listed != false"
  | sort: "card_order" %}

<div class="section-intro" markdown="1">

# Sketches

Pick a question you'd like to try in your course. Some sketches take a few minutes with a syllabus or a rubric. Others ask students to spend a class meeting, or a semester, on a problem. Each sketch tells you what to bring and how much its author has tried.
{: .lede}

</div>

{% include nav/sketchbook-card-list.html pages=section_pages %}

[Browse all sketchbook tags →]({{ '/tags/' | relative_url }}){: .tag-browse-button}
{: .tag-browse-cta}
