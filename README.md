# 文档交付质检 · Document QA

用 `$document-qa` 检查 Word、PDF 和 PowerPoint 的图片、格式和版面，也可以在当前 Codex 对话中启用交付前复检。

## 安装到 Codex

### Windows PowerShell

```powershell
$skillPath = Join-Path ([Environment]::GetFolderPath('UserProfile')) '.agents/skills/document-qa'
git clone --depth 1 https://github.com/Quick-hash/document-qa.git $skillPath
```

### macOS / Linux

```bash
git clone --depth 1 https://github.com/Quick-hash/document-qa.git "$HOME/.agents/skills/document-qa"
```

也可以从 GitHub 下载 ZIP。解压后将包含 `SKILL.md` 的目录命名为 `document-qa`，放到用户目录下的 `.agents/skills/`。在 Codex 输入 `$document-qa` 选中技能。若列表还没刷新，重新打开 Codex。

## 用法

**只检查这一次，保留原件**

> $document-qa 按我提供的模板检查这份报告的格式和图片。只检查这一次，列出问题。

**在这场对话中启用交付前质检**

> $document-qa 这场对话后续交付 Word、PDF 或 PPT 前都做质检。明确的排版问题修正后再复检。

在同一场对话中发送 `$document-qa 停止质检` 即可关闭后续检查。

## 检查内容

- **图片**：检查文字清晰度、裁切、拉伸、鼠标指针遮挡和占位虚线框。有源图时核对原始像素和比例。
- **格式**：检查 Word 正文首行缩进、一级到三级标题和同级字体。优先按用户要求或模板验收。
- **版面**：逐页检查对齐、留白、重叠和分页，按页码或幻灯片编号报告问题。

技能需要当前对话能访问文件，也需要可用的文档查看或渲染工具才能完成逐页检查。仅有 PDF 时，可检查页面上的视觉效果。Word 段落和样式设置需要相应的源文件。

欢迎下载、安装并使用本技能。
