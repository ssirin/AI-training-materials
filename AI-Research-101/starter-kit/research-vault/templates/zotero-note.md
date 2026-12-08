---
citekey: "{{ citekey }}"
title: {{ title | dump }}
year:{% if date %} {{ date | format("YYYY") }}{% endif %}
status: unread
tags:
  - literature
---
{# Edit this file as plain text: a pasted preview breaks it. #}
{{ bibliography }}

## Synthesis
{% persist "synthesis" %}{% if isFirstImport %}
**Contribution:**
**Related:** {% for r in (relations or [])
   | selectattr("citekey") %}@{{ r.citekey }} {% endfor %}
{% endif %}{% endpersist %}

## Metadata
Item Type: {{ itemType }}
DOI: {{ DOI }}
{% for f in (attachments or [])
   | filterby("path", "endswith", ".pdf") %}
- [Open the PDF in Zotero]({{ f.pdfURI }})
{%- endfor %}

## Abstract
{{ abstractNote }}

## Notes
{{ markdownNotes }}

## Annotations
{% persist "annotations" %}
{%- set newAnnotations = (annotations or [])
   | filterby("date", "dateafter", lastImportDate) %}
{%- for a in newAnnotations %}

> [!quote] {{ a.colorCategory }} — Page {{ a.pageLabel }}
> {{ a.annotatedText }}
{%- if a.comment %}
> **Comment:** {{ a.comment }}
{%- endif %}
> [Open in Zotero]({{ a.desktopURI }})
{%- endfor %}

{% endpersist %}
