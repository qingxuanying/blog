# 我的博客

基于 [Hexo](https://hexo.io/) + [NexT](https://theme-next.js.org/) 的个人博客，使用 GitHub Actions 自动构建并发布到 GitHub Pages。

## 本地运行

需要 Node.js ≥ 20.19。

```bash
npm install
npx hexo server
```

浏览器打开 <http://localhost:4000>。修改文章或主题配置后刷新即可生效。

```bash
npx hexo clean && npx hexo generate   # 生成静态文件到 public/
```

## 写作

```bash
npx hexo new post "post-slug"   # 新建文章 → source/_posts/post-slug.md
```

文章 Front-matter 示例：

```yaml
---
title: 文章标题
date: 2026-12-08 10:00:00
tags:
  - 标签一
categories:
  - 分类一
---
```

图片放在 `source/images/`，引用路径为 `/images/文件名`（项目子路径部署时见下方说明）。

## 目录结构

```text
.
├── _config.yml              # 站点配置（标题、作者、URL、部署方式）
├── _config.next.yml         # NexT 主题配置（菜单、外观、搜索等）
├── scaffolds/               # 新文章模板
├── source/
│   ├── _posts/              # 文章
│   ├── about/               # 关于页
│   ├── tags/                # 标签页
│   ├── categories/          # 分类页
│   └── images/              # 头像、favicon 等
├── .github/workflows/pages.yml   # GitHub Actions 自动部署
└── package.json
```

## 部署到 GitHub Pages

### 1. 选择仓库类型并修改站点 URL

| 仓库名 | 站点地址 | `_config.yml` 配置 |
| --- | --- | --- |
| `<username>.github.io` | `https://<username>.github.io` | `url: https://<username>.github.io`<br>`root: /` |
| `blog`（任意名） | `https://<username>.github.io/blog` | `url: https://<username>.github.io/blog`<br>`root: /blog/` |

**子路径部署时 `root` 必须带仓库名，且前后都有斜杠**，否则 CSS、JS 和站内链接会全部失效。

当前项目已按 `qingxuanying/qingxuanying.github.io`（用户主页仓库）配置好。若仓库改名或改为子路径部署，记得同步修改 `url`、`root` 和 `deploy.repo`。

### 2. 推送到 GitHub

仓库 `qingxuanying/qingxuanying.github.io` 已存在，本地也已初始化并提交。添加远程后直接推送：

```bash
git remote add origin git@github.com:qingxuanying/qingxuanying.github.io.git
git push -u origin main
```

> GitHub 已不再接受账户密码做 Git 推送，需要配置 SSH key 或 Personal Access Token。首次推送时按提示完成认证即可，**不要把密码写进命令、URL 或配置文件**。

没有 SSH key 的话，先在 GitHub 添加公钥，或改用 HTTPS 地址 + Personal Access Token。

### 3. 开启 Pages

仓库 → **Settings → Pages → Build and deployment**：

- **Source** 选择 **GitHub Actions**；
- 推送后到 **Actions** 标签页确认 `Deploy Hexo site to Pages` 运行成功；
- 完成后访问 `https://<username>.github.io`（或子路径）。

> 如果第一次推送时 Pages 还没开启，`deploy` 步骤会失败。开启 Pages 后到 Actions 里点 **Re-run all jobs** 重新运行即可。

> 免费账号需要把仓库设为 **Public**，私有仓库的 Pages 发布需要付费套餐。

### 4. 之后更新

```bash
git add -A
git commit -m "post: 文章标题"
git push
```

推送即触发构建，通常 1～2 分钟后线上更新。

## 需要替换的占位符

- `_config.yml`：`title`、`subtitle`（当前为“我的博客 / 记录技术与生活”）
- `source/about/index.md`：个人介绍
- `source/images/avatar.svg`、`source/images/favicon.svg`：头像和图标
- `url`、`deploy.repo`、`social.GitHub` 已指向 `qingxuanying`，仓库改名时需同步修改

## 已启用的功能

- NexT Gemini 方案，默认跟随系统深色模式
- 本地搜索（`hexo-generator-searchdb`）
- 阅读进度条、返回顶部、文章目录
- 自定义头像与 favicon（纯 SVG，无外部依赖）
- GitHub Actions 自动部署

## 常用命令

| 命令 | 作用 |
| --- | --- |
| `npx hexo server` | 本地预览（默认 4000 端口） |
| `npx hexo new post "标题"` | 新建文章 |
| `npx hexo new page "名称"` | 新建独立页面 |
| `npx hexo clean` | 清理缓存与 public |
| `npx hexo generate` / `npm run build` | 生成静态站点 |
| `npx hexo deploy` | 使用 hexo-deployer-git 发布（备选方案） |

## 说明

`.github/workflows/pages.yml` 与 `hexo deploy` 两种发布方式二选一，不要同时启用。默认使用前者。
