# 观澜 · 个人博客主页（GitHub Pages 静态站点）

一个零依赖的单页博客主页，内容分为**财经 / 法律 / 其他**三类，可直接上传 GitHub 仓库作为 Pages 站点发布。

## 目录内容

- `index.html` — 博客主页（内联 CSS 与 JavaScript，无外部字体、图标库或 CDN 依赖）
- `.nojekyll` — 禁用 Jekyll 处理
- `README.md` — 本说明

## 发布步骤

1. 在 GitHub 新建仓库（建议命名 `<你的用户名>.github.io`，这样可用根域名访问）。
2. 把本目录中的 `index.html` 与 `.nojekyll` 上传到仓库**根目录**。
3. 仓库 `Settings` → `Pages` → `Build and deployment`：
   - Source 选择 `Deploy from a branch`
   - Branch 选择 `main` 和 `/ (root)`，点击 `Save`
4. 几分钟后访问 `https://<你的用户名>.github.io/`（若仓库名不是用户名格式，则为 `https://<用户名>.github.io/<仓库名>/`）。

## 如何修改内容

用文本编辑器打开 `index.html`：

1. **改博客名与简介**：搜索 `<div class="brand">` 和 `<p class="sub">`，替换文字。
2. **改文章**：找到脚本中的 `var articles = [...]`，每篇文章是一个对象：
   ```js
   { cat: 'finance', title: '标题', desc: '摘要', date: '2026-12-07' }
   ```
   - `cat` 取值为 `finance`（财经）、`law`（法律）、`other`（其他）
   - 增删条目即可，页面会自动渲染并支持分类筛选
3. **改配色**：文件顶部 `:root` 中集中定义了颜色变量，`--finance`、`--law`、`--other` 对应三类主题色。
4. **加真实文章链接**：当前示例文章点击无跳转（`href="#"`）。写好文章页后，把 `href="#"` 改成实际文章文件路径，例如 `href="posts/2026-12-07-r2.html"`。

> 当前文章均为模板示例内容，正式发布前请替换为你的原创文字。页面中的法律与财经内容仅为个人记录，不构成投资建议或法律意见。
