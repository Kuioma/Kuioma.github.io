---
# Banner
banner:
  title: "你好，欢迎来到我的个人博客"
  content: "记录技术实践、读书思考与生活随笔。基于 Hugo 与 Hugoplate 构建，支持中英双语、暗色模式与在线写作。"
  image: "/images/banner.png"
  image_alt: "个人博客主页插画"
  button:
    enable: true
    label: "浏览博客文章"
    link: "/blog/"

# Features
features:
  - title: "专注内容与极速阅读体验"
    image: "/images/service-1.png"
    image_alt: "博客特性展示插画"
    content: "通过静态站点生成与现代前端样式，让每一篇文章都清晰、轻量、随时可访问。"
    bulletpoints:
      - "支持**简体中文 / English** 双语内容无缝切换"
      - "内置全站即时搜索、目录导航、代码高亮与暗色主题"
      - "基于 GitHub Actions 自动构建并发布到 GitHub Pages"
      - "完全拥有自己的 Markdown 文章与图片资产"
    button:
      enable: true
      label: "查看全部文章"
      link: "/blog/"

  - title: "随时随地在线写博客"
    image: "/images/service-2.png"
    image_alt: "在线编辑工作流插画"
    content: "除了本地编辑 Markdown，还可以直接在浏览器中可视化撰写、管理草稿与上传配图，保存即自动触发部署。"
    bulletpoints:
      - "站内 `/admin/` 集成 **Sveltia CMS**，支持 GitHub Token 零后端直接登录"
      - "同步预置 **Pages CMS**（`.pages.yml`），可在 `app.pagescms.org` 一键登录写作"
      - "所有修改均自动提交到 Git 仓库，保留完整版本历史"
    button:
      enable: true
      label: "打开站内写作后台"
      link: "/admin/"
---
