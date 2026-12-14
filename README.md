# Typora Whitey Dark Themes

两款融合 **Whitey 衬线排版** 与 **经典暗色配色** 的 [Typora](https://typora.io/) 自定义暗色主题。

> Two custom dark themes for [Typora](https://typora.io/) that pair **Whitey's classic serif typography & editorial layout** with **Night** and **GitHub Dark** color palettes.

---

## ✨ 主题一览 / Themes Included

| 主题文件 | 显示名称 | 排版风格 | 配色灵感 | 适用场景 |
| --- | --- | --- | --- | --- |
| `whitey-night.css` | **Whitey Night** | Whitey 衬线排版 | Typora Night（深灰蓝 `#363B40`） | 柔和低对比、长时间夜间写作 |
| `github-dark.css` | **Github Dark** | Whitey 衬线排版 | GitHub Dark（深邃暗黑 `#0d1117`） | 高质感深色界面、代码与文档混排 |

---

## 🎨 设计特点 / Highlights

### 1. 保留 Whitey 的经典排版与字体
- **衬线字体**：正文与标题统一采用 `"Vollkorn", Palatino, Times`，呈现纸质书刊般的阅读质感；侧边栏与界面控件保留无衬线字体，保持清爽易读。
- **居中标题体系**：`H1`–`H3` 居中对齐，`H2` 下方带有精致的 `100px` 居中装饰短线，`H3` 为优雅斜体。
- **舒适版心**：`19px` 基础字号、正文两端对齐（`text-align: justify`），编辑区宽度 `960px`（宽屏自动扩展至 `1100px`）。
- **克制细节**：方形无序列表标记、仅保留水平分割线的简洁表格、全宽 YAML 元数据块与恰当的留白。

### 2. 完整适配暗色配色与界面
- **Whitey Night**
  - 编辑区背景 `#363B40` / 侧边栏 `#2E3033` / 正文 `#b8bfc6` / 标题与加粗 `#DEDEDE` / 链接 `#6dc1e7`。
  - 复用 Typora 内置 `night/` 的暗色代码高亮、Mermaid 暗色图表与源代码模式样式。
- **GitHub Dark (Whitey Edition)**
  - 编辑区背景 `#0d1117` / 侧边栏 `#010409` / 正文 `#b8c0cc` / 标题 `#cdd4dd` / 加粗 `#f0f6fc` / 链接 `#78a7d1`。
  - 完整内置暗色 CodeMirror 语法高亮、Mermaid 暗色图表样式，以及侧边栏、右键菜单、弹窗、搜索高亮、设置页等全套暗色 UI 适配。

---

## 📦 安装方法 / Installation

1. 打开 Typora，进入 **偏好设置（Preferences） → 外观（Appearance）**，点击 **打开主题文件夹（Open Theme Folder）**。
   - **macOS** 默认路径：`~/Library/Application Support/abnerworks.Typora/themes/`
   - **Windows** 默认路径：`C:\Users\<用户名>\AppData\Roaming\Typora\themes\`
   - **Linux** 默认路径：`~/.config/Typora/themes/`
2. 将本仓库中的 `whitey-night.css` 和/或 `github-dark.css` 复制到主题文件夹中。
3. **重启 Typora**，在顶部菜单栏选择 **主题（Themes） → Whitey Night** 或 **Github Dark** 即可使用。

> **说明**：`whitey-night.css` 依赖 Typora 自带主题目录中的 `night/` 文件夹（用于暗色代码块、Mermaid 和源代码模式），默认安装 Typora 后已内置，无需额外配置。

---

## 🛠️ 自定义建议 / Customization

- **中文字体搭配**：如需为中文指定衬线字体（如思源宋体、霞鹜文楷或系统宋体），可在 CSS 文件的 `body` 和 `h1`–`h6` 的 `font-family` 中追加字体名称，例如：
  ```css
  font-family: "Vollkorn", "LXGW WenKai", "Songti SC", Palatino, Times, serif;
  ```
- **基础字号调整**：修改 `html { font-size: 19px; }` 即可等比缩放整体排版。

---

## 📄 License & Disclaimer

- 本项目中个人修改与新增的样式代码采用 [MIT License](LICENSE) 开源。
- 原内置 **Whitey** 与 **Night** 主题的原始样式版权归 [Typora](https://typora.io/) 及原作者所有，GitHub Dark 配色参考自 GitHub 暗色设计规范。
- 本项目为非官方二次修改主题，仅供 Typora 用户免费交流与个人使用；如有任何版权问题，请联系删除。

> Custom modifications and additions in this repository are licensed under the [MIT License](LICENSE). Original styling from the built-in **Whitey** and **Night** themes remains the property of [Typora](https://typora.io/) and their respective authors. This is an unofficial community modification shared freely for personal use.
