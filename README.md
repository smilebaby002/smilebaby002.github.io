# 静态站

纯 HTML / CSS / JavaScript 静态网站，部署于 GitHub Pages。

## 本地预览

直接双击 `index.html`，或在当前目录运行：

```bash
python -m http.server 8000
```

然后访问 http://localhost:8000

## 修改内容

- `index.html`：页面文字、作品卡片、链接
- `styles.css`：配色与样式（改文件顶部 `:root` 变量即可换主题）
- `script.js`：年份、移动端菜单、滚动淡入
- 图片放到 `assets/` 目录，用 `assets/文件名` 引用

## 更新上线

```bash
git add .
git commit -m "update site"
git push
```

push 后约 1 分钟 GitHub Pages 自动重新发布。
