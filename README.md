# 折光 REFRACT — 个人博客

一个科技风 / 简约风 / 艺术风结合的个人博客网站，纯静态 HTML/CSS/JS，可直接部署到 GitHub Pages。

## 本地预览

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

## 自定义内容

- `index.html`：首页、文章卡片、关于、联系方式
- `posts/detail.html`：文章详情页模板（可复制改名创建新文章）
- `assets/css/style.css`：全站样式与主题色变量（文件顶部 `:root` 与 `[data-theme="dark"]`）
- `assets/js/main.js`：主题切换、滚动动画、移动端菜单等交互

需要修改的占位内容：
- 站点名称「折光 / REFRACT」与 Logo（SVG）
- 邮箱 `hello@example.com`
- 社交链接（GitHub / 微博 / 即刻）
- 文章标题、摘要与日期

## 部署

推送到 GitHub 仓库后，在 **Settings → Pages** 中选择 `main` 分支作为来源即可。
