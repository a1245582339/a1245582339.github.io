---
title: 你好，世界！欢迎来到我的 Hexo + Meow 博客
date: 2027-01-01 20:53:00
categories:
  - 随笔
tags:
  - Hexo
  - Meow
  - GitHub Pages
---

欢迎来到我的个人博客！本站基于 **Hexo** 静态博客框架，采用简洁可爱的 **[Meow](https://github.com/chanwj/hexo-theme-meow)** 主题，并通过 **GitHub Actions** 自动构建并部署到 **GitHub Pages**。

<!-- more -->

## 博客常用命令

在本地博客目录下，可以使用以下命令进行日常写作与预览：

### 1. 新建文章

```bash
npx hexo new "我的新文章标题"
```

新建的 Markdown 文件会生成在 `source/_posts/` 目录下。

### 2. 本地预览

```bash
npx hexo server
```

启动后即可在浏览器访问 `http://localhost:4000` 实时预览排版效果。

### 3. 发布更新

本项目已配置 GitHub Actions 自动部署流程，只需要提交并推送至 `main` 分支，GitHub Pages 就会自动重新构建并上线：

```bash
git add .
git commit -m "post: publish new article"
git push
```

## 主题配置说明

- 站点基础配置位于根目录的 `_config.yml`
- Meow 主题配置位于根目录的 `_config.meow.yml`（可自由调整配色、横幅图、菜单、侧边栏、评论系统等）
- 更多 Meow 主题用法（如小说模块、相册、动态页、标签插件）可参考 [Meow 主题官方文档](https://meow.jumaoo.top/posts/38ece08b/)

祝写作愉快！
