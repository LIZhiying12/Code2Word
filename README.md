# Code2Word

> 将代码高亮完美导出到 Word 文档，写实验报告/技术文档的利器。

## ✨ 功能

- 🧠 **自动语言检测** — 粘贴代码，自动识别编程语言
- 🎨 **13 种高亮风格** — VS2015、Monokai、GitHub、Xcode 等暗色/亮色主题
- 📥 **一键导出 Word** — 语法高亮颜色、粗体、斜体完整保留到 `.doc`
- ⚡ **纯前端** — 无需安装、无需网络（首次加载 CDN 后浏览器有缓存）
- 🔍 **实时预览** — 左写右看，所见即所得

## 📸 截图

![screenshot](screenshot.png)

## 🚀 使用方式

1. 用浏览器打开 `index.html`
2. 粘贴代码到左侧
3. 选择语言和风格
4. 点击 **导出 Word**

或用 Python 快速启动本地服务器：

```bash
cd Code2Word
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080
```

## 🛠 技术栈

| 库 | 用途 | 版本 |
|---|---|---|
| highlight.js | 语法高亮 | 11.9.0 (CDN) |
| 原生 JS | Word 导出 | — |

## 📄 导出原理

读取 highlight.js 高亮后的 DOM 节点 → 将 CSS class 转为内联 style → 包装为 Office 兼容 HTML → Blob 下载 `.doc`。Word/WPS 均可完美打开并保留所有颜色格式。

## 📁 项目结构

```
Code2Word/
  index.html    ← 唯一文件，整个工具
  README.md
```

## 📝 License

MIT
