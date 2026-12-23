---
title: Data Libraries
grand_parent: About
parent: Capabilities
layout: default_with_title
nav_order: 14
permalink: /capabilities/datalib
---

GAP contains several data libraries. Some of these are part of the core GAP
system, while others are accessible through GAP packages.

This list may be incomplete, for instance because a new data library was
added and we forgot to list it here. If you find an error or omission, please
[file an issue](https://github.com/gap-system/GapWWW/issues).

## Data libraries in core GAP

- {% include ref.html label="Irreducible Maximal Finite Integral Matrix Groups" text="Integral Matrix Groups" %}
  by W. Plesken, B. Souvignier, G. Nebe, and V. Felsch.<br>
  Representatives of irreducible maximal finite integral matrix groups through
  dimension 31.

## Data libraries provided by GAP packages

{% for key in site.data.data_libs -%}
{% assign pkg = site.data.package-infos[key] -%}
{% if pkg -%}
{% assign authors = pkg.Persons | where: "IsAuthor", true -%}
- [{{ pkg.PackageName }}]({{ pkg.PackageWWWHome }}) {{ pkg.Version }} ({{ pkg.Date | date: "%Y-%m-%d" }})
  {%- if authors.size > 0 %} by
    {%- for author in authors %} {{ author.FirstNames | escape }} {{ author.LastName | escape }}{% unless forloop.last %},{% endunless %}
    {%- endfor %}.
  {%- endif %}<br>
  {{ pkg.Subtitle | escape }}

{% endif -%}
{% endfor -%}
