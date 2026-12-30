# Kuioma 的个人博客（Hugoplate + GitHub Pages + 在线写作）

基于 [Hugo](https://gohugo.io/) 与 [Hugoplate](https://github.com/zeon-studio/hugoplate) 搭建的中英双语个人博客，托管于 GitHub Pages（`https://kuioma.github.io/`）。

- **GitHub Pages 自动部署**：通过 `.github/workflows/main.yml` 自动构建并发布。
- **中英双语**：默认简体中文（`/`），英文版本位于 `/en/`，顶部导航内置语言切换器。
- **双在线写博客方案（互不冲突，任选其一）**：
  - **Sveltia CMS**（站内 `/admin/`）：直接访问 `https://kuioma.github.io/admin/`，支持 GitHub Token 零后端登录写作、上传图片、管理草稿。
  - **Pages CMS**（`.pages.yml`）：访问 [app.pagescms.org](https://app.pagescms.org/)，用 GitHub 账号一键 OAuth 登录即可写作。
- **现代博客体验**：暗色模式、全站即时搜索、文章目录（TOC）、代码高亮、分类与标签归档。

---

## 一、推送上线步骤

仓库地址已绑定为：`https://github.com/Kuioma/Kuioma.github.io.git`。

### 1. 推送代码到 GitHub

```bash
git push -u origin main
```

### 2. 开启 GitHub Pages（GitHub Actions）

1. 打开仓库的 **Settings** → **Pages**（`https://github.com/Kuioma/Kuioma.github.io/settings/pages`）。
2. 在 **Build and deployment** → **Source** 下拉菜单中，选择 **GitHub Actions**。

### 3. 等待自动构建完成

打开仓库的 **Actions** 标签页，等待 **Deploy Hugo site to Pages** 运行变绿后，即可访问：

- 中文主站：`https://kuioma.github.io/`
- 英文站点：`https://kuioma.github.io/en/`
- 站内写作后台：`https://kuioma.github.io/admin/`

---

## 二、如何在线写博客

每次在任意一个在线编辑器中保存/发布文章，都会自动向 `Kuioma/Kuioma.github.io` 提交一次 commit，并自动触发 GitHub Actions 重新部署（通常 1~2 分钟生效）。

### 方式 A：站内后台 Sveltia CMS（推荐，零第三方依赖）

1. 访问 `https://kuioma.github.io/admin/`。
2. 点击 **Sign In with Token**（使用 Token 登录）。
3. 前往 GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**：
   - **Repository access**：仅选择 `Kuioma/Kuioma.github.io`
   - **Permissions → Repository permissions → Contents**：设置为 **Read and write**
4. 复制生成的 Token 粘贴到登录框中，即可进入可视化编辑器写文章、上传图片、设置分类/标签/草稿。

> 可选进阶：如果以后希望在 `/admin/` 使用「一键 GitHub OAuth 登录」而不手动粘贴 Token，可免费部署一个 [sveltia-cms-auth](https://github.com/sveltia/sveltia-cms-auth) Cloudflare Worker，并将 Worker 地址填到 `static/admin/config.yml` 的 `backend.base_url` 中。

### 方式 B：Pages CMS（一键 GitHub 登录）

1. 打开 [https://app.pagescms.org/](https://app.pagescms.org/)。
2. 使用 GitHub 账号 OAuth 登录并授权 `Kuioma/Kuioma.github.io`。
3. Pages CMS 会自动读取根目录下的 `.pages.yml`，直接即可撰写中文文章、英文文章、编辑作者资料和关于页面。

---

## 三、中英双语写作说明

- 中文文章目录：`content/chinese/blog/`
- 英文文章目录：`content/english/blog/`
- 上传图片目录：`assets/images/uploads/`（在文章中写作 `/images/uploads/文件名`，Hugoplate 构建时会自动优化为 WebP，同时也可直接用于 Markdown 正文）
- **双语对应规则**：如果中英文两篇文章使用**相同的文件名**（如 `welcome.md`），切换语言时会直接跳转到对应译文；只写单语文章也完全没问题。

---

## 四、本地开发与预览

环境要求：Node.js `22+`、Hugo Extended `0.165.0`、Go `1.25+`。

```bash
# 安装前端依赖
npm install

# 启动本地实时预览（默认 http://localhost:1313）
npm run dev

# 执行生产环境构建（输出到 public/）
npm run build
```

---

## 五、常用自定义文件索引

| 想要修改的内容 | 对应文件 |
| --- | --- |
| 站点域名、时区、默认语言 | `hugo.toml` |
| 语言列表与站点标题 | `config/_default/languages.toml` |
| 导航栏与页脚菜单 | `config/_default/menus.zh.toml`、`config/_default/menus.en.toml` |
| Logo、版权、搜索、评论、SEO | `config/_default/params.toml` |
| 配色方案与字体 | `data/theme.json` |
| 页脚社交图标 | `data/social.json` |
| 首页横幅与介绍 | `content/chinese/_index.md`、`content/english/_index.md` |
| 作者资料 | `content/chinese/authors/kuioma.md`、`content/english/authors/kuioma.md` |
| 站内 CMS 配置 | `static/admin/config.yml` |
| Pages CMS 配置 | `.pages.yml` |
