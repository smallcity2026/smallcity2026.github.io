# 观澜 · 个人博客主页（GitHub Pages 静态站点）

一个零依赖的单页博客主页，内容分为**财经 / 法律 / 其他**三类，可直接上传 GitHub 仓库作为 Pages 站点发布。

## 目录内容

- `index.html` — 博客主页（内联 CSS 与 JavaScript，无外部字体、图标库或 CDN 依赖）
- `posts/` — 文章页目录，`_template.html` 是新文章的模板
- `.nojekyll` — 禁用 Jekyll 处理
- `README.md` — 本说明

## 发布步骤

1. 在 GitHub 新建仓库（建议命名 `<你的用户名>.github.io`，这样可用根域名访问）。
2. 把本目录中的 `index.html`、`.nojekyll` 上传到仓库**根目录**，`posts/` 目录整个上传（保留目录结构）。
3. 仓库 `Settings` → `Pages` → `Build and deployment`：
   - Source 选择 `Deploy from a branch`
   - Branch 选择 `main` 和 `/ (root)`，点击 `Save`
4. 几分钟后访问 `https://<你的用户名>.github.io/`（若仓库名不是用户名格式，则为 `https://<用户名>.github.io/<仓库名>/`）。

## 如何修改内容

用文本编辑器打开 `index.html`：

1. **改博客名与简介**：搜索 `<div class="brand">` 和 `<p class="sub">`，替换文字。
2. **改文章列表**：找到脚本中的 `var articles = [...]`，每篇文章是一个对象：
   ```js
   { cat: 'finance', title: '标题', desc: '摘要', date: '2026-12-07', href: 'posts/2026-12-07-demo.html' }
   ```
   - `cat`：`finance`（财经）/ `law`（法律）/ `other`（其他）
   - `href`：文章页相对路径；不写或写 `'#'` 则卡片不跳转
   - 增删条目即可，页面自动渲染并支持分类筛选
3. **改配色**：文件顶部 `:root` 中集中定义了颜色变量，`--finance`、`--law`、`--other` 对应三类主题色。

## 发布一篇新文章（每次照这 4 步）

1. **写文章页**：复制 `posts/_template.html`，重命名为 `posts/YYYY-MM-DD-关键词.html`（如 `posts/2026-12-08-理财收益.html`），用编辑器打开，替换标题、分类、日期和正文。
2. **登记到首页**：在 `index.html` 的 `articles` 数组最前面加一条，如上例，`href` 填刚建的文件名。
3. **本地检查（可选）**：在站点目录运行 `python3 -m http.server 8000`，浏览器打开 `http://localhost:8000/` 看首页卡片和文章跳转是否正常。
4. **推到 GitHub 生效**：
   - 网页上传：GitHub 仓库页 → `Add file` → `Upload files` → 上传改好的 `index.html` 和新文章 → `Commit changes`
   - 命令行：`git add index.html posts/你的文章.html && git commit -m "新增文章：标题" && git push`
   - 等 1—2 分钟，刷新线上地址（强制刷新 `Ctrl+F5`）即可看到。

> 当前文章均为模板示例内容，正式发布前请替换为你的原创文字。页面中的法律与财经内容仅为个人记录，不构成投资建议或法律意见。
