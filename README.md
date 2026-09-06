# 墨渊 · 个人作品集

静态单文件作品集页面，通过 GitHub Pages 部署。

## 结构

```
index.html   站点主体（HTML/CSS/JS 全部内联，零外部依赖）
.nojekyll    禁用 Jekyll，避免 GitHub 对静态文件做过处理
```

## 本地预览

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

或者直接双击 `index.html`。

## 更新

编辑 `index.html` 后提交推送，GitHub Pages 会在 1-2 分钟内自动重新部署。

```bash
git add index.html
git commit -m "更新内容"
git push
```

## 说明

- 源文件为单文件形态，可直接拷贝分发，不依赖任何 CDN 或构建工具
- 页面内置深浅色切换与打印样式，Ctrl+P 可导出 PDF 版简历
