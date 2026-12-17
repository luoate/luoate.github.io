# Luo 的个人主页

一个无需构建步骤的 GitHub Pages 项目索引，展示桌面工具与系统实践。

## 本地预览

在本目录运行以下命令，然后访问 `http://localhost:8000`。

```sh
python -m http.server 8000
```

## 文件

- `index.html` 包含首页内容和项目链接。
- `style.css` 包含响应式布局和视觉样式。
- `site.js` 提供项目分类筛选。关闭 JavaScript 时仍可浏览全部项目。
- `favicon.svg` 是站点图标。

编辑 `index.html` 中的项目卡片即可更新项目。卡片的 `data-category` 与筛选按钮的 `data-filter` 应保持一致。

## 发布

GitHub Pages 使用 `main` 分支的根目录作为发布源。合并到 `main` 后，GitHub 会自动构建并发布站点。
