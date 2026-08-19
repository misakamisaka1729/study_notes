# 我的学习笔记主页

这是一个静态个人主页，用来记录学习笔记、文献阅读和主题索引。

## 添加一篇新笔记

1. 复制 `notes/template.html`。
2. 重命名为英文文件名，例如 `notes/ai-reading-2026-08-19.html`。
3. 修改新文件里的标题、日期、标签和正文。
4. 打开 `index.html`，在 `最近笔记` 区域复制一段 `<article class="note-item">...</article>`。
5. 修改日期、标题、摘要，并把链接改成新文件路径。

示例链接：

```html
<a href="notes/ai-reading-2026-08-19.html">阅读</a>
```

## 更新 GitHub Pages

每次改完本地文件后，把修改过的文件重新上传到 GitHub 仓库，然后点 `Commit changes`。GitHub Pages 会自动更新网站。
