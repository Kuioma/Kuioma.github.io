---
title: "Welcome to My New Blog: How Online Writing Works"
meta_title: ""
description: "Overview of this Hugoplate bilingual blog setup and how to write posts online with Sveltia CMS and Pages CMS."
date: 2026-01-16T08:00:00+08:00
image: "/images/image-placeholder.png"
categories: ["Guide"]
author: "Kuioma"
tags: ["Hugo", "GitHub Pages", "CMS"]
draft: false
---

Welcome! This personal blog is powered by **Hugoplate** on GitHub Pages with bilingual support and two ready-to-use online writing options.

## Two Ways to Write Online

Both options edit the same Markdown files in your GitHub repository and work side by side:

1. **Built-in Admin (Sveltia CMS)**: Open `https://kuioma.github.io/admin/`, choose **Sign In with Token**, and paste a GitHub Personal Access Token to create posts, upload images, and manage drafts with no extra backend.
2. **Hosted Editor (Pages CMS)**: Visit [app.pagescms.org](https://app.pagescms.org/), sign in with GitHub, and select your repository. Everything is pre-configured in `.pages.yml`.

## How Bilingual Translations Work

- Chinese posts live in `content/chinese/blog/`
- English posts live in `content/english/blog/`
- When two posts share the **same filename** (e.g., `welcome.md`), the language switcher links directly between them. Standalone posts in one language work too!

## First Steps to Personalize

- Update your author profile in `content/chinese/authors/kuioma.md` and `content/english/authors/kuioma.md`.
- Publish your first real post and edit or delete this starter post!
