# zengguoshun.github.io（占位版）

基于 HTML5 UP 的 Strata 模板搭建的个人作品集网站（本地占位版，尚未部署）。

## 当前状态

- ✅ 侧栏简介 + 作品网格 + 联系方式，占位内容已就位（文中以【…待填写 / 待替换】标记）
- ✅ 文章区（方案 A · 纯静态）：首页「文章」分区 + 文章列表页 `blog.html` + 示例文章详情页
- ⏸ GitHub 仓库与 Pages 部署：等 GitHub 授权后进行

## 页面结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 首页：侧栏简介、作品案例、文章、联系方式 |
| `blog.html` | 文章列表页（全部文章） |
| `post-YYYY-MM-DD-*.html` | 文章详情页，一篇文章一个文件（现有 2 篇示例） |
| `images/` | 图片：`avatar.jpg` 头像、`bg.jpg` 背景、`thumbs/` 作品缩略图、`fulls/` 作品大图 |
| `assets/` | 模板样式与脚本（一般不需要动） |

## 本地预览

```
cd "D:\AI Projects\zengguoshun.github.io"
python -m http.server 8080
```

浏览器打开 http://localhost:8080 即可预览。

## 如何发文章（方案 A · 纯静态）

每篇文章是独立 HTML 文件，共 3 步：

1. **复制模板**：复制任意一篇示例文章（如 `post-2026-12-13-example.html`），重命名为 `post-YYYY-MM-DD-主题.html`（日期 + 英文短横线命名，便于排序）。
2. **改内容**：在新文件里替换——`<title>`、`<h2>` 标题、日期行、正文段落；示例里的小标题 / 引用 / 列表 / 配图写法可以直接照用。配图放进 `images/`，用 `<span class="image fit"><img src="images/..." /></span>` 自适应宽度。
3. **加列表条目**：在 `blog.html` 的文章条目区顶部（最新在上）复制一个 `<div class="box">…</div>` 块，改标题、日期、摘要和链接；再在 `index.html` 的 `<!-- Articles -->` 分区加一行标题 + 摘要（首页只展示最新的几条）。

写完本地预览确认无误后推送上线。

## 如何新增作品

1. **准备图片**：缩略图放 `images/thumbs/`（建议 600×400 左右），点开查看的大图放 `images/fulls/`（建议 1600px 宽以上），两者文件名保持一致（如 `07.jpg`）。
2. **加作品卡片**：在 `index.html` 的 `<!-- Two -->` 分区复制一个 `<article class="col-6 col-12-xsmall work-item">…</article>` 块，改图片路径、项目名称（`<h3>`）和简述（`<p>`）。
3. 作品多了想单独做列表页时，可仿照 `blog.html` 加一个作品列表页（当前首页网格即可容纳约 6–12 个）。

## 如何替换占位内容

- 侧栏姓名 / 简介：`index.html` 中 `<!-- Header -->` 与 `#one` 区块（各文章页侧栏同样位置）
- 联系方式：`#three` 区块右侧 `labeled-icons` 列表
- 社交链接：页脚 `#footer` 的 `ul.icons`
- 头像：替换 `images/avatar.jpg`（建议正方形）

## 版权说明

- 模板：Strata by HTML5 UP，CC BY 3.0 —— 页脚保留了作者署名链接（Design: HTML5 UP）
- 示例图片：Unsplash（CC0），正式上线请替换为自己的作品图
- 许可证全文见 `LICENSE.txt`
