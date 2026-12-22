# Huhu994's Blog

基于 [Astro](https://astro.build/) 的个人静态博客，通过 GitHub Actions 自动部署至 https://huhu994.github.io/ 。

## 日常写文章流程

1. 在 `src/content/blog/` 下新建一个 Markdown 文件，例如 `2026-12-22-my-post.md`：

   ```markdown
   ---
   title: "文章标题"
   description: "一句话简介（显示在首页卡片和 RSS 里）"
   pubDate: 2026-12-22
   tags: ["技术", "随笔"]
   ---

   正文内容……
   ```

   - 本地插图放进 `public/images/`，正文里用 `![说明](/images/xxx.png)` 引用（发图前注意清除照片 GPS 定位信息）。
   - 如果文章还没写完，可在 frontmatter 里加 `draft: true`，构建时不会发布。

2. 本地预览：

   ```bash
   npm run dev
   ```

   浏览器打开 http://localhost:4321 查看效果。

3. 检查并发布上线：

   ```bash
   npm run build
   git add src/content/blog/ public/images/
   git commit -m "post: add my post"
   git push origin main
   ```

   推送到 `main` 后，GitHub Actions 会自动构建并更新 https://huhu994.github.io/ 。
