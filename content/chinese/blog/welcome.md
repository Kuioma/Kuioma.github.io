---
title: "欢迎来到我的新博客：如何使用在线写作功能"
meta_title: ""
description: "介绍本站的 Hugoplate 主题配置、中英双语结构，以及如何通过 Sveltia CMS 和 Pages CMS 在线写博客。"
date: 2026-01-16T08:00:00+08:00
image: "/images/image-placeholder.png"
categories: ["建站指南"]
author: "Kuioma"
tags: ["Hugo", "GitHub Pages", "CMS"]
draft: false
---

恭喜！你的个人博客已经基于 **Hugoplate** 搭建完成，并配置好了中英双语支持与在线写作能力。

## 两种在线写博客方式

你可以根据习惯任选其一，两者共享同一份 GitHub 仓库里的 Markdown 文章，互不冲突：

1. **站内后台（Sveltia CMS）**：直接访问 `https://kuioma.github.io/admin/`，点击 **Sign In with Token**，填入你的 GitHub Personal Access Token 即可开始写文章、传图片与管理草稿。
2. **外部托管编辑器（Pages CMS）**：访问 [app.pagescms.org](https://app.pagescms.org/) 使用 GitHub 账号一键登录，仓库根目录已经预置好 `.pages.yml`，选择仓库即可直接写作。

## 中英双语文章如何关联

- 中文文章保存在 `content/chinese/blog/`
- 英文文章保存在 `content/english/blog/`
- 如果一篇中文文章与英文文章使用**相同的文件名**（例如都叫 `welcome.md`），点击顶部的语言切换器时就会自动跳转到对应的翻译版本；如果只有单一语言版本，切换器会自动跳转到对应语言首页。

## 接下来建议修改的内容

- 修改作者简介（`content/chinese/authors/kuioma.md` 和 `content/english/authors/kuioma.md`）。
- 写下你的第一篇正式文章，然后删除或修改这篇示例文章！
