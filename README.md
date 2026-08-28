个人页面: [https://yancai.github.io](https://yancai.github.io)  
此为 **Hugo + Blowfish** 博客源码仓库（`main` 分支），推送后由 GitHub Actions 自动构建并部署到 GitHub Pages。

> `master` / `hexo` 分支为旧 hexo 站点的静态产物与源码备份，已停止维护，仅作保留。


## 环境要求

- Hugo (extended 版)
- Go >= 1.27（Hugo 以 module 方式引入 Blowfish 主题）


## 快速开始

### 1. 克隆代码并切换分支

```bash
git clone git@github.com:yancai/yancai.github.io.git
cd yancai.github.io
git checkout main
```

### 2. 本地预览

```bash
hugo server -D   # 启动本地服务，默认 http://localhost:1313（-D 包含草稿）
```

### 3. 生成静态文件

```bash
hugo --gc --minify
```

生成的文件在 `public/` 目录（已被 `.gitignore` 忽略）。

### 4. 发布到 GitHub Pages

```bash
git push origin main
```

推送后 GitHub Actions 自动执行 `.github/workflows/deploy.yml` 完成构建与部署。
（需在仓库 Settings → Pages 中将 Source 设置为 **GitHub Actions**）


## 写文章

每篇文章是一个 Hugo leaf bundle：

```
content/posts/<文章名>/
├── index.md     # 文章正文（含 front matter）
└── *.png        # 文章图片，正文中用 ![](图片名.png) 相对引用
```

新建文章：

```bash
hugo new posts/my-new-post/index.md
```

front matter 示例：

```yaml
---
title: 文章标题
date: 2026-01-01T10:00:00+08:00
description: 文章摘要
tags:
    - 标签1
    - 标签2
---
```

`tags` 会展示在标签页并可被搜索；正文用 `<!--more-->` 控制列表页摘要截断位置。


## 常用命令

| 命令 | 说明 |
|------|------|
| `hugo new posts/<name>/index.md` | 新建文章 |
| `hugo server -D` | 本地预览（含草稿） |
| `hugo --gc --minify` | 生成静态文件 |
| `hugo mod tidy` | 整理 Go module 依赖 |


## 目录结构

```
.
├── .github/workflows/deploy.yml  # GitHub Actions 部署配置
├── archetypes/                   # 文章模板
├── config/_default/              # Hugo + Blowfish 配置
│   ├── hugo.toml                 # 站点基础配置（baseURL、taxonomies 等）
│   ├── params.toml               # Blowfish 主题参数
│   ├── markup.toml               # Markdown 渲染配置
│   ├── module.toml               # 主题 module（blowfish v3）
│   ├── languages.zh-cn.toml      # 站点标题/描述/作者信息
│   └── menus.zh-cn.toml          # 导航菜单
├── content/posts/                # 文章 (Markdown + 图片)
├── go.mod / go.sum               # Go module 依赖
└── README.md
```