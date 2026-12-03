# document · 文档交付质检

在 Codex 调用 `/document`，即可检查当前对话中最近一份可访问的 Word、PDF 或 PowerPoint。当前消息附了文档时，优先检查附件。同批交付的文件会一起检查。

## 安装到 Codex

### Windows PowerShell

```powershell
$skillPath = Join-Path ([Environment]::GetFolderPath('UserProfile')) '.agents/skills/document'
git clone --depth 1 https://github.com/Quick-hash/document.git $skillPath
```

### macOS / Linux

```bash
git clone --depth 1 https://github.com/Quick-hash/document.git "$HOME/.agents/skills/document"
```

也可以下载 ZIP，把包含 `SKILL.md` 的目录命名为 `document`，放到用户目录下的 `.agents/skills/`。之前已经装过 `document-qa` 的用户，可以安装到新的 `document` 目录，再移走旧技能目录。

## 直接调用

1. 在 Codex 输入框键入 `/document`，从斜杠菜单选中 `document`，然后发送。也可以单独发送 `$document`。
2. 技能会自行定位当前对话的文档并开始检查。当前没有可检查的文件时，会在这场对话后续制作文件并交付前执行质检。

一次调用就能让质检覆盖当前对话的后续交付。仅想检查一次，可发送 `$document 只检查这一次`。要关闭后续质检，可发送 `$document 停止质检`。

## 检查内容

- **图片**：检查文字清晰度、裁切、拉伸、鼠标指针遮挡和占位虚线框。有源图时核对原始像素和比例。
- **格式**：检查 Word 正文首行缩进、一级到三级标题和同级字体。优先按用户要求或模板验收。
- **版面**：逐页检查对齐、留白、重叠和分页，按页码或幻灯片编号报告问题。

技能需要当前对话能访问文件，也需要可用的查看或渲染工具才能完成逐页检查。仅有 PDF 时可检查可见的版面。Word 段落和样式设置需要相应的源文件。

欢迎下载、安装并使用本技能。
