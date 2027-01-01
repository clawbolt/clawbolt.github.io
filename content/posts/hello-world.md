---
title: "你好，世界：这个博客上线了"
date: 2027-01-01T10:00:00+08:00
draft: true
description: "为什么搭这个博客，它写什么，以及它是如何用 Hugo 和 GitHub Pages 搭起来的。"
tags: ["随笔", "GitHub Pages", "Hugo"]
---

这个博客今天正式上线了，地址是 [clawbolt.github.io](https://clawbolt.github.io/)。

## 为什么要写博客

工程里最有价值的，往往不是最后那份图纸或者那份报告，而是过程中的判断：为什么这样定方向、为什么这个参数不能动、为什么一个看起来不起眼的阻断项必须停下来处理。这些判断不写下来就会流失，写下来才能复盘、被讨论、被复用。

所以这里会持续记录三类内容：

- **汽车冲压工程**：工艺性审查、工序规划、冲压方向、压料面与工艺补充面、拉延筋、CAE 验证、试模与量产。
- **Rust 工程实践**：把行业经验写成可测试、可复用的代码。
- **AI 与工具**：怎么让工具承担重复劳动，把人的时间留给判断。

## 怎么搭的

整个博客是纯静态的：

| 部分 | 方案 |
| ---- | ---- |
| 站点生成 | [Hugo](https://gohugo.io/) |
| 主题 | 自建，无外部依赖、无外部字体 |
| 托管 | [GitHub Pages](https://pages.github.com/) |
| 部署 | GitHub Actions，推送 `main` 后自动构建发布 |

没有服务器，没有数据库，也没有第三方追踪脚本。写下一篇文章的流程只有三步：

```bash
hugo new content posts/my-new-post.md
# 写完 Markdown 之后
git add . && git commit -m "post: my new post" && git push
```

## 接下来

后面会陆续把汽车冲压工艺里的评审逻辑、Rust 实现和一些踩过的坑整理成文章。欢迎通过 RSS 订阅本站。

> 保持好奇，持续记录。
