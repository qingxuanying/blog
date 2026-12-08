---
title: 使用 GitHub 和 Hexo 搭建博客
date: 2026-12-08 10:00:00
tags:
  - Hexo
  - GitHub Pages
  - 教程
categories:
  - 教程
---

用 GitHub Pages 托管、Hexo 生成静态博客，是一套免费、稳定、完全可控的方案：文章是本地 Markdown 文件，构建结果是纯静态 HTML，不需要服务器，也不需要数据库。

这篇文章记录从零搭建的完整过程，也顺便当作这个站点的“建站说明”。

<!-- more -->

## 方案概览

整体链路很短：

```text
本地 Markdown 文章
      │  git push
      ▼
GitHub 仓库（源码）
      │  GitHub Actions：npm ci → hexo generate
      ▼
GitHub Pages（public/ 静态文件）
      │
      ▼
https://<username>.github.io
```

需要的只有三样东西：Node.js、Git、一个 GitHub 账号。

## 一、准备环境

- **Node.js ≥ 20.19**（Hexo 8 的要求），推荐用 [nvm](https://github.com/nvm-sh/nvm) 或 [fnm](https://github.com/Schniz/fnm) 管理版本；
- **Git**；
- **GitHub 账号**。

检查版本：

```bash
node -v   # v20.19.0 或更高
npm -v
git --version
```

国内网络如果安装依赖很慢，可以临时切换镜像：

```bash
npm config set registry https://registry.npmmirror.com
```

## 二、创建 Hexo 项目

不用全局安装，直接用 `npx`：

```bash
npx hexo-cli init blog
cd blog
npm install
```

`hexo init` 会克隆官方脚手架并安装依赖，得到的目录结构大致如下：

```text
blog/
├── _config.yml          # 站点配置
├── _config.next.yml     # 主题配置（安装 NexT 后才有）
├── package.json
├── scaffolds/           # 新建文章的模板
├── source/
│   ├── _posts/          # 文章 Markdown
│   └── images/          # 图片等静态资源
└── themes/              # 主题（用 npm 安装时可忽略）
```

启动本地预览：

```bash
npx hexo server
```

打开 <http://localhost:4000>，能看到默认页面就说明环境没问题。修改文章或配置后刷新即可，不用重启。

## 三、修改站点配置

编辑根目录的 `_config.yml`，最少改这几项：

```yaml
title: 我的博客
subtitle: '记录技术与生活'
description: '基于 Hexo 与 GitHub Pages 搭建的个人博客'
author: 博主
language: zh-CN
timezone: Asia/Shanghai

# 用户主页仓库：https://<username>.github.io
url: https://yourname.github.io
root: /

# 项目仓库：https://<username>.github.io/blog
# url: https://yourname.github.io/blog
# root: /blog/
```

`url` 和 `root` 是最容易出错的两个配置，后面“常见问题”里还会提到。

## 四、安装 NexT 主题

NexT 支持用 npm 安装，升级方便，也不需要 git submodule：

```bash
npm install hexo-theme-next --save
```

然后在 `_config.yml` 中指定主题：

```yaml
theme: next
```

NexT 的推荐做法是把主题默认配置复制出来单独修改，这样升级主题不会覆盖你的设置：

```bash
cp node_modules/hexo-theme-next/_config.yml _config.next.yml
```

在 `_config.next.yml` 里常改的几项：

```yaml
scheme: Gemini        # Muse / Mist / Pisces / Gemini
darkmode: true

menu:
  home: / || fa fa-home
  about: /about/ || fa fa-user
  tags: /tags/ || fa fa-tags
  categories: /categories/ || fa fa-layer-group
  archives: /archives/ || fa fa-archive

avatar:
  url: /images/avatar.svg
  rounded: true

social:
  GitHub: https://github.com/yourname || fab fa-github

local_search:
  enable: true
```

菜单里的 `about`、`tags`、`categories` 需要先创建对应页面，否则点进去是 404：

```bash
npx hexo new page about
npx hexo new page tags
npx hexo new page categories
```

创建后分别编辑 `source/about/index.md`、`source/tags/index.md`、`source/categories/index.md`，把 Front-matter 改成对应类型：

```yaml
# source/tags/index.md
---
title: 标签
type: tags
---
```

```yaml
# source/categories/index.md
---
title: 分类
type: categories
---
```

本地搜索需要安装生成索引的插件：

```bash
npm install hexo-generator-searchdb --save
```

并在 `_config.yml` 中加入：

```yaml
search:
  path: search.xml
  field: post
  format: html
  limit: 10000
```

## 五、写第一篇文章

```bash
npx hexo new post "hello-world"
```

会生成 `source/_posts/hello-world.md`，Front-matter 如下：

```yaml
---
title: hello-world
date: 2026-12-08 10:00:00
tags:
  - 随笔
categories:
  - 生活
---
```

正文用 Markdown 写即可。几个实用约定：

- 文件名建议用英文或拼音，避免中文 URL 被百分号编码后变得很长；
- 同一篇文章只用一个 `categories` 值，`tags` 可以有多个；
- 图片放到 `source/images/`，根路径部署时用 `/images/foo.png` 引用；
- 想固定链接，可在 `_config.yml` 里调整 `permalink`。

保存后本地刷新页面就能看到效果。

## 六、推送到 GitHub

先在 GitHub 上新建仓库，有两种选择：

| 仓库名 | 站点地址 | 说明 |
| --- | --- | --- |
| `<username>.github.io` | `https://<username>.github.io` | 用户主页，根路径 |
| `blog`（任意名字） | `https://<username>.github.io/blog` | 项目主页，子路径 |

选择项目主页时，务必把 `_config.yml` 的 `url` 改成 `https://<username>.github.io/blog`，`root` 改成 `/blog/`，否则样式和链接会全部失效。

初始化仓库并推送（推荐 SSH，一次配置长期可用）：

```bash
git init -b main
git add .
git commit -m "chore: init Hexo blog"
git remote add origin git@github.com:<username>/<repo>.git
git push -u origin main
```

如果还没配置 SSH key：

```bash
ssh-keygen -t ed25519 -C "your@email.com"
cat ~/.ssh/id_ed25519.pub
```

把公钥内容粘贴到 GitHub 的 **Settings → SSH and GPG keys → New SSH key**。

## 七、用 GitHub Actions 自动部署

Hexo 的源码和构建产物是分开的。最省心的做法是：仓库里只放源码，每次推送后由 GitHub Actions 构建并发布到 Pages。

在仓库里新建 `.github/workflows/pages.yml`：

```yaml
name: Deploy Hexo site to Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Pages
        uses: actions/configure-pages@v5

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npx hexo generate

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./public

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

然后到仓库的 **Settings → Pages**，把 **Build and deployment → Source** 设为 **GitHub Actions**。

推送代码后，Actions 会自动运行。第一次运行完成后，站点就发布在 `https://<username>.github.io`（或对应子路径）。

> 注意：GitHub Pages 对私有仓库的支持取决于账号套餐。免费账号请把仓库设为 Public，否则 Pages 无法发布。

### 备选：hexo deploy

如果不想用 Actions，也可以本地构建后推送到 `gh-pages` 分支：

```bash
npm install hexo-deployer-git --save
```

在 `_config.yml` 中配置：

```yaml
deploy:
  type: git
  repo: git@github.com:<username>/<repo>.git
  branch: gh-pages
  message: 'Site updated: {{ now("YYYY-MM-DD HH:mm:ss") }}'
```

执行：

```bash
npx hexo clean && npx hexo generate && npx hexo deploy
```

再到 **Settings → Pages** 把来源设为 `gh-pages` 分支。

两种方式二选一即可，不要同时启用，避免互相覆盖。

## 八、绑定自定义域名（可选）

1. 在 `source/` 下新建文件 `CNAME`，内容为你的域名，例如 `blog.example.com`；
2. 在域名服务商处添加一条 CNAME 记录，指向 `<username>.github.io`；
3. 在 **Settings → Pages → Custom domain** 填入域名并保存，等待 DNS 检查通过；
4. 勾选 **Enforce HTTPS**。

使用 Actions 部署时，`source/CNAME` 会被一起打进 `public/`，不需要额外操作。

## 九、常见问题

**打开是 404**

- 检查 Pages 的 Source 是否设为 GitHub Actions（或 `gh-pages` 分支）；
- 看 Actions 页面最近一次运行是否失败；
- 仓库是私有仓库时，免费账号无法发布 Pages。

**页面能打开但没样式**

几乎都是 `url` / `root` 配置与仓库类型不匹配。项目仓库必须设置 `root: /<repo>/`。改完执行 `hexo clean` 再重新构建。

**Actions 报 `npm ci` 失败**

通常是 `package-lock.json` 没有提交，或者与 `package.json` 不一致。本地执行一次 `npm install`，把更新后的 lock 文件一起提交。

**文章链接里的中文变成百分号编码**

这是正常现象。想避免的话，新建文章时文件名用英文，标题仍可以写中文。

**国内访问慢或偶尔打不开**

GitHub Pages 的线路在国内并不稳定。可以考虑绑定自定义域名 + Cloudflare 代理，或者把构建产物同步部署到 Vercel、Netlify 等平台。

## 十、日常写作流程

```bash
npx hexo new post "post-slug"   # 新建
# 编辑 source/_posts/post-slug.md
npx hexo server                 # 本地预览
git add -A
git commit -m "post: 文章标题"
git push                        # Actions 自动构建发布
```

推送之后大约一到两分钟，线上就会更新。整套流程不需要登录服务器，也不用手动上传文件。

---

至此，一个可以长期使用的博客就搭好了。接下来最重要的不是继续折腾主题，而是开始写。
