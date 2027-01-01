# clawbolt.github.io

个人博客 · [https://clawbolt.github.io/](https://clawbolt.github.io/)

基于 [Hugo](https://gohugo.io/) 构建，自建主题（无外部依赖、无外部字体），由 GitHub Actions 自动发布到 GitHub Pages。

## 本地写作

```bash
# 启动本地预览（含草稿）
hugo server -D

# 新建一篇文章
hugo new content posts/my-new-post.md

# 构建静态站点到 public/
hugo --gc --minify
```

## 草稿与下线

- 在文章 front matter 里加 `draft: true`，该文章就不会出现在构建结果和线上站点（本地可用 `hugo server -D` 预览草稿）。
- 发布工作流会先清掉根目录里上一次的构建产物再同步，所以文章转为草稿或删除后，线上对应页面会被移除。
- 注意：仓库的提交历史是公开的，设为草稿不会抹掉历史里的文章全文。

## 目录结构

```
content/
  posts/         文章（Markdown）
  about.md       关于页
layouts/         页面模板
  _partials/     页头、页脚、文章摘要卡片
assets/css/      样式（设计变量、明暗两套配色）
assets/js/       主题切换
static/          favicon 等静态资源
.github/workflows/pages.yml   GitHub Pages 自动部署
```

## 发布

推送到 `main` 分支即自动触发构建与发布，无需手动操作。

仓库名是 `clawbolt.github.io`（用户站点），GitHub 自动把 Pages 的来源设为 **分支 `main` / 根目录（legacy 构建）**，而当前访问令牌没有修改 Pages 配置的权限，所以工作流采用「构建后把产物提交回根目录」的方式：

1. 在 Actions 里用 Hugo 构建到 `public/`；
2. 把 `public/` 的内容同步到 `main` 根目录，并带上 `.nojekyll` 让 Pages 原样发布；
3. 以 `chore(publish): rebuild site [skip ci]` 提交并推送（`[skip ci]` 与 `paths-ignore` 避免循环触发）。

因此仓库根目录里看到的 `index.html`、`posts/`、`tags/`、`css/`、`js/` 等都是构建产物，**只需要编辑源目录**（`content/`、`layouts/`、`assets/`、`hugo.toml`）。

> 如果以后想改用标准的 GitHub Actions 部署：在仓库页 **Settings → Pages → Source** 选择 **GitHub Actions**，然后把 `.github/workflows/pages.yml` 换回 `actions/configure-pages` + `actions/deploy-pages` 的写法即可（根目录里已提交的构建产物随之可以移除）。

## 内容规范（发布前脱敏）

这个仓库和站点是公开的，写文章时不要在正文、图片或代码片段里出现：

- 私有仓库名、项目代号、内部文件路径或内部工具名称；
- 内部模块名、函数名、规则编号、评分公式、示例输入与预期输出等实现细节；
- 客户、车型、供应商、工厂等可识别信息，以及真实项目数据；
- 凭据、令牌、内网地址、个人联系方式等。

可以写的是：公开的行业知识、方法论层面的思考、脱敏后的通用示例与个人观点。

> 注意：仓库历史也是公开的。如果不小心提交过敏感内容，只改当前文件不够，需要重写历史并强制推送（或删除仓库重建）。

## 主题说明

- 浅色 / 深色两套配色，跟随系统并支持手动切换（保存在 `localStorage`）。
- 响应式布局；文章支持目录、代码高亮、上一篇 / 下一篇、标签归档与 RSS。
- 所有静态资源均自托管，不依赖任何外部 CDN。

> 新文章发布前，先通读一遍上面的内容规范。
