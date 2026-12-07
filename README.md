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


## 添加独立 HTML 页面（AI作品集）

独立单页 HTML（如 AI 生成的 3D 交互、可视化模拟器等）通过 **`static/ai-works/` 原样托管 + `content/ai-works/` 元数据挂载** 的方式接入：构建后不会套用主题样式或被 `--minify` 改写，同时会自动出现在**首页最近文章**、**顶栏「AI作品集」**、**时间线（`/archives/`）**、**标签页**和**站内搜索**中。

### 文件对应关系

```
static/ai-works/<slug>.html      # 原始独立 HTML 文件（访问地址：/ai-works/<slug>.html）
content/ai-works/<slug>/
├── index.md                     # 列表元数据（通过 externalUrl 跳转到上面的 HTML）
└── feature.png                  # 可选：封面图，放入即自动生效
```

> 命名规范：`<slug>` 推荐使用小写英文加连字符（如 `dougong-3d`），静态文件直接命名为 `<slug>.html`（不要建成 `<slug>/index.html`，否则会与 `content/ai-works/<slug>/index.md` 路径冲突；也不要在 `index.md` 中设置 `build.render: never`，否则标签不会生效）。

### 添加步骤

1. **放入 HTML 文件**：将单体 HTML 复制到 `static/ai-works/<slug>.html`（注意忽略 Windows 的 `:Zone.Identifier` 等附属文件）。
2. **创建元数据文件**：新建 `content/ai-works/<slug>/index.md`，模板如下：

```yaml
---
title: "作品标题"
date: 2026-12-07T12:00:00+08:00
description: "一句话简介（用于 SEO 和摘要）"
summary: "展示在首页和作品集列表中的摘要说明。"
tags: ["AI生成", "标签1", "标签2"]
externalUrl: "/ai-works/<slug>.html"
showSummary: true
showReadingTime: false
showWordCount: false
---
```

3. **本地验证**：运行 `hugo --gc --minify` 确认构建无报错，或用 `hugo server` 打开 `http://localhost:1313/ai-works/` 检查列表、标签和点击跳转效果。

### 更新已有 HTML 页面

直接覆盖 `static/ai-works/<slug>.html` 即可；若标题或简介有变化，再同步修改对应的 `content/ai-works/<slug>/index.md`。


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
├── assets/css/custom.css         # 自定义样式（正文宽度、背景渐变、时间线布局）
├── config/_default/              # Hugo + Blowfish 配置
│   ├── hugo.toml                 # 站点基础配置（baseURL、taxonomies 等）
│   ├── params.toml               # Blowfish 主题参数（mainSections 包含 posts 和 ai-works）
│   ├── markup.toml               # Markdown 渲染配置
│   ├── module.toml               # 主题 module（blowfish v3）
│   ├── languages.zh-cn.toml      # 站点标题/描述/作者信息
│   └── menus.zh-cn.toml          # 导航菜单
├── content/
│   ├── posts/                    # 个人博客文章 (Markdown + 图片)
│   ├── ai-works/                 # AI作品集元数据 (externalUrl 挂载与标签)
│   └── archives/                 # 全站时间线归档页（/archives/，自动汇总 mainSections）
├── layouts/
│   ├── _default/archives.html    # 全站时间线模板（按年/月纵向串联，动态读取栏目名）
│   └── partials/extend-head.html # 自定义模板片段（如百度统计注入）
├── static/ai-works/              # 独立托管的单体 HTML 作品
├── go.mod / go.sum               # Go module 依赖
└── README.md
```