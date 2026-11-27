# 个人博客初始文件

这是一个无需额外插件的 Jekyll 博客，可直接通过 GitHub Pages 的分支发布方式部署。

## 上传前修改

1. 在 `_config.yml` 中修改 `title` 和 `description`。
2. 修改 `index.html` 中的首页介绍、`about.md` 中的个人介绍。
3. 修改或删除 `_posts/2026-11-28-hello-world.md` 示例文章。

## 发布到 GitHub Pages

1. 在 GitHub 新建**公开**仓库，名称为 `你的GitHub用户名.github.io`。
2. 将**本文件夹内的全部文件和文件夹**上传到仓库根目录。注意：不要只上传 `personal-blog` 这个外层文件夹。
3. 打开仓库 `Settings → Pages`，在 `Build and deployment` 下选择 `Deploy from a branch`，分支选择 `main`，文件夹选择 `/ (root)`，保存。
4. 部署完成后访问 `https://你的GitHub用户名.github.io/`。

以后在 `_posts` 中新增 `YYYY-MM-DD-英文标题.md` 文件并提交，就能发布新文章。文件顶部需要有 YAML 信息，例如：

```markdown
---
layout: post
title: "文章标题"
description: "一句话简介"
---

这里写正文。
```

本模板用于用户名站点，`_config.yml` 的 `baseurl` 留空。如果改用普通仓库（网址带仓库名），需将 `baseurl` 设为 `/仓库名`。
