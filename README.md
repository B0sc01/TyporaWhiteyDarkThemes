# Whitey Night for Typora

一款融合 **Whitey 衬线排版** 与 **Night 暗色配色** 的 [Typora](https://typora.io/) 自定义暗色主题。

> A custom dark theme for [Typora](https://typora.io/) that pairs **Whitey's classic serif typography & editorial layout** with **Night's comfortable dark color palette**.

---

## 预览 / Screenshots

![Whitey Night Preview 1](screenshots/whitey-night-1.png)

![Whitey Night Preview 2](screenshots/whitey-night-2.png)

---

## 设计特点 / Highlights

- **保留 Whitey 经典排版**：正文与标题统一采用 `"Vollkorn", Palatino, Times` 衬线字体；`H1`–`H3` 居中对齐，`H2` 下方带有 `100px` 居中装饰短线，`H3` 为斜体；`19px` 基础字号、正文两端对齐、仅保留水平分割线的简洁表格与方形无序列表。
- **柔和护眼的暗色配色**：编辑区背景 `#363B40`、侧边栏 `#2E3033`、正文 `#b8bfc6`、标题与加粗 `#DEDEDE`、链接 `#6dc1e7`，低对比度适合长时间夜间写作。
- **复用暗色组件样式**：自动复用 Typora 内置 `night/` 的暗色代码高亮、Mermaid 暗色图表与源代码模式样式。
- **细节优化**：
  - 将偏大的一级标题字号由 `3em` 调整为 `2.5em`。
  - 修复暗色模式下高亮（`==...==` / `<mark>`）内行内公式与加粗文字对比度不足的问题，统一呈现清晰的黄底深色字。

---

## 安装方法 / Installation

1. 打开 Typora，进入 **偏好设置（Preferences） → 外观（Appearance）**，点击 **打开主题文件夹（Open Theme Folder）**。
   - **macOS**：`~/Library/Application Support/abnerworks.Typora/themes/`
   - **Windows**：`C:\Users\<用户名>\AppData\Roaming\Typora\themes\`
   - **Linux**：`~/.config/Typora/themes/`
2. 下载本仓库中的 `whitey-night.css` 并复制到上述主题文件夹中。
3. **重启 Typora**，在顶部菜单栏选择 **主题（Themes） → Whitey Night** 即可使用。

> **说明**：`whitey-night.css` 依赖 Typora 自带主题目录中的 `night/` 文件夹（用于暗色代码块、Mermaid 和源代码模式），默认安装 Typora 后已内置，无需额外配置。

---

## 自定义建议 / Customization

- **中文字体搭配**：如需为中文指定衬线字体（如思源宋体、霞鹜文楷或系统宋体），可在 `whitey-night.css` 的 `body` 和 `h1`–`h6` 的 `font-family` 中追加字体名称：
  ```css
  font-family: "Vollkorn", "LXGW WenKai", "Songti SC", Palatino, Times, serif;
  ```
- **基础字号调整**：修改 `html { font-size: 19px; }` 即可等比缩放整体排版。

---

## License & Disclaimer

- 本项目中个人修改与新增的样式代码采用 [MIT License](LICENSE) 开源。
- 原内置 **Whitey** 与 **Night** 主题的原始样式版权归 [Typora](https://typora.io/) 及原作者所有。
- 本项目为非官方二次修改主题，仅供 Typora 用户免费交流与个人使用；如有任何版权问题，请联系删除。

> Custom modifications and additions in this repository are licensed under the [MIT License](LICENSE). Original styling from the built-in **Whitey** and **Night** themes remains the property of [Typora](https://typora.io/) and their respective authors. This is an unofficial community modification shared freely for personal use.
