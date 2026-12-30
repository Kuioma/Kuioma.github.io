---
title: "Markdown Formatting Showcase"
meta_title: ""
description: "A quick reference of headings, syntax highlighting, blockquotes, lists, and tables in Hugoplate."
date: 2026-01-15T08:00:00+08:00
image: "/images/service-1.png"
categories: ["Writing"]
author: "Kuioma"
tags: ["Markdown", "Hugoplate"]
draft: false
---

Use this post as a quick formatting reference while writing in Markdown or the online editor.

## Syntax Highlighting

```python
def greet(name: str) -> str:
    return f"Hello, {name}! Welcome to Hugoplate."

print(greet("World"))
```

## Blockquotes

> Good tools stay out of the way so you can focus on ideas and writing.

## Lists and Tables

- Headings (`##`, `###`) automatically populate the Table of Contents.
- Set `draft: true` to keep an article hidden until it is ready to publish.
- Uploaded images are stored in `assets/images/` and referenced as `/images/...`.

| Feature | Details | Status |
| :--- | :--- | :--- |
| Bilingual | Chinese default + `/en/` English | Enabled |
| Dark Mode | System default + manual toggle | Enabled |
| Online CMS | Sveltia CMS + Pages CMS | Ready |
