# Changelog

## [Unreleased]

## [1.0.1](https://github.com/genskyff/typora-arkfield/releases/tag/1.0.1) - 2027-01-01

### 变更

- 标题字体 Space Grotesk 从 TTF 换成 WOFF2，体积由 134 KB 降到 49 KB，显示效果不变。升级时请用 zip 里的全部文件覆盖主题文件夹，只替换 `arkfield.css` 会让标题退回系统字体；旧的 `arkfield/SpaceGrotesk-VF.ttf` 不再使用，可以删除（[5a66c96](https://github.com/genskyff/typora-arkfield/commit/5a66c96)）。

### 修复

- 专注模式下，正在编辑的列表项不再跟着变淡，嵌套列表和图片不再淡到几乎看不见，链接定义和脚注定义也会正常变淡（[1f23f5b](https://github.com/genskyff/typora-arkfield/commit/1f23f5b)）。
- 引用和提示框（Alerts）以代码块或分隔线结尾时，底部不再多出一段空白；引用以它们开头时，顶部也不再多出空白（[1f23f5b](https://github.com/genskyff/typora-arkfield/commit/1f23f5b)）。
- 在 Windows 和 Linux 上导出 PDF 或打印时，过宽的表格不再缩得太小，A4 纸上的表格文字比之前大两成左右，正文大小不变。在比 A4 窄的纸上，带这类表格的文档会整体缩得比之前更小（[1f23f5b](https://github.com/genskyff/typora-arkfield/commit/1f23f5b)）。
- 过宽的表格在 PDF 里缩小后，表头上方的黑线不再消失（[1f23f5b](https://github.com/genskyff/typora-arkfield/commit/1f23f5b)）。

## [1.0.0](https://github.com/genskyff/typora-arkfield/releases/tag/v1.0.0) - 2026-10-09

### 新增

- Arkfield，以《明日方舟：终末地》视觉语言为参考的 Typora 浅色主题：浅色纸面、炭黑文字、信号黄强调、方角、细规则线和淡淡的工程网格（[b6587ea](https://github.com/genskyff/typora-arkfield/commit/b6587ea)）。
- 文档样式覆盖 1~6 级标题、正文、链接、列表和任务列表、引用、提示框（Alerts）、表格、代码、YAML、原始 HTML、目录、脚注、图片和媒体、MathJax 4 与 Mermaid。
- 编辑样式覆盖 Markdown 元字符、搜索和选区、源码模式，代码、数学、表格、目录、原始块的编辑面板，以及 Typora 1.14+ 的编辑工具栏。
- 应用界面样式覆盖侧边栏、文件树和文件列表、大纲、全局搜索、快速打开、通知、菜单、对话框、状态栏、偏好设置、主题选择，以及 Typora 1.14+ 的预览模式。
- 导出 HTML、图片和 PDF 时沿用主题样式。打印和导出 PDF 时，标题不会单独留在页尾，长表格每页重复表头，代码自动换行，背景色照常保留。
- `<div style="page-break-after: always;"></div>` 在编辑时显示为 `PAGE BREAK` 标记，不会打印出来。
- 自带三份可变字体：正文的拉丁字母用 Inter，标题和技术标签用 Space Grotesk，代码用 Fira Code，中日韩文字使用系统字体（[f6bddde](https://github.com/genskyff/typora-arkfield/commit/f6bddde)）。
