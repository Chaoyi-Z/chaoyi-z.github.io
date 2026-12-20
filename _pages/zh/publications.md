---
layout: page
permalink: /zh/publications/
title: 论文
description:
years: [2023, 2022, 2021]
nav: true
nav_order: 1
---
<!-- _pages/zh/publications.md -->
<div class="publications">

{%- for y in page.years %}
  <h2 class="year">{{y}}</h2>
  {% bibliography -f {{ site.scholar.bibliography }} -q @*[year={{y}}]* %}
{% endfor %}

</div>
