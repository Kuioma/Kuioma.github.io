---
title: "Markdown 写作排版示例"
meta_title: ""
description: "展示 Hugoplate 支持的标题目录、代码块高亮、引用块、列表与表格排版效果。"
date: 2026-01-15T08:00:00+08:00
image: "/images/service-1.png"
categories: ["写作示例"]
author: "Kuioma"
tags: ["Markdown", "Hugoplate"]
draft: false
---

这篇文章用于演示常见的 Markdown 排版效果，方便写作时参考。

## 代码高亮示例

支持多种编程语言的语法高亮：

```python
def greet(name: str) -> str:
    return f"Hello, {name}! Welcome to Hugoplate."

print(greet("World"))
```

## 引用与重点提示

> 好的工具应当退居幕后，让注意力回到文字与思考本身。

## 列表与表格

常用快捷键与结构：

- 使用 `##` 和 `###` 组织章节，文章顶部会自动生成目录（TOC）。
- 将 `draft` 设为 `true` 可保存为草稿，不会出现在正式发布的站点中。
- 图片上传后会自动存放在 `assets/images/` 并以 `/images/...` 引用。

| 功能 | 说明 | 状态 |
| :--- | :--- | :--- |
| 中英双语 | 支持中文主站与 `/en/` 英文站 | 已启用 |
| 暗色模式 | 支持跟随系统与手动切换 | 已启用 |
| 在线写作 | Sveltia CMS + Pages CMS | 已配置 |
