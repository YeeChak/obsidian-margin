# Margin

[English](#english) · [简体中文](#简体中文) · Obsidian 1.13.0+ · [Releases](https://github.com/YeeChak/obsidian-margin/releases) · [Issues](https://github.com/YeeChak/obsidian-margin/issues) · [MIT](LICENSE)

![Margin workspace and reading layout](screenshots/screenshot.png)

## English

A warm, restrained Obsidian theme inspired by Claude, made for long reading sessions, study notes, and everyday writing. Soft paper backgrounds in light mode and charcoal surfaces in dark mode keep headings, text, and controls distinct without heavy decoration—using local fonts only with no runtime downloads.

### Highlights

- **Light and dark appearances:** Separate palettes for surfaces, text, callouts, and code syntax, with accent colors that follow Obsidian’s Appearance settings.
- **Chinese and English typography:** Tuned font fallbacks for mixed-language notes, adjustable line height and reading width, and consistent rhythm across Live Preview and Reading View.
- **Structured notes:** Clean styling for Properties, headings, lists, links, quotes, callouts, tasks, tables, math, and code blocks.
- **Quiet interface details:** Subtle borders and hover states, adjustable sidebar density, visible keyboard focus, and reduced motion when requested by your system.

### Installation

Requires Obsidian **1.13.0 or later**.

1. Download `manifest.json` and `theme.css` from the same version on the [Releases page](https://github.com/YeeChak/obsidian-margin/releases).
2. Open **Settings → Appearance → Themes** and click the folder icon to open `.obsidian/themes/` (which may be hidden in your file manager by default), then create a `Margin` folder and place both files inside.
3. Select **Margin** in **Settings → Appearance**.

```text
your-vault/.obsidian/themes/Margin/
├─ manifest.json
└─ theme.css
```

To update manually, replace both files with those from a newer release.

### Customization

Set the **accent color**, **font size**, and your preferred **interface, text, and monospace fonts** in Obsidian’s **Settings → Appearance**. Fonts chosen there take priority over both the theme defaults and Style Settings font options.

For additional controls, install the optional [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin and open its **Margin** section (note: Style Settings group and option labels are currently in Chinese). The theme also works without plugins.

| Section | Available controls |
| --- | --- |
| Colors (`颜色`) | Primary background color for light and dark modes (secondary and hover surfaces adapt automatically) |
| Typography (`排版`) | Line height, reading width (when “Readable line length” is enabled), and default interface, text, and code font stacks |
| Appearance (`外观与密度`) | Global and code-block corner radii, comfortable or compact sidebars, table stripes, and optional H2 accent bar |
| Chat panel (`Claudian`) | Dedicated font size for Claudian, or an option to follow the editor’s current font size |

#### Fonts

The default interface and text font stacks prefer locally installed **Inter Variable / Inter**, followed by **Noto Sans SC** and platform Chinese fonts. Code uses **Cascadia Code**, **Cascadia Mono**, **JetBrains Mono**, or a system monospace fallback, depending on what is installed.

No font installation is required. The theme uses local fonts only and never downloads fonts or other resources at runtime.

### Plugin styling

Margin includes targeted color, typography, and layout adjustments for these plugins:

- **Claudian:** conversation spacing, message typography, input areas, history menus, and chat font controls in the “Claudian” section of Style Settings.
- **Notebook Navigator:** navigation and file lists, selection states, buttons, and calendar colors.
- **Codeblock Customizer:** inline code padding and spacing compatibility.
- **Dataview, Tasks, Calendar, and Kanban:** tables, task details, calendars, and board surfaces.
- **Excalidraw, Image Converter, Obsidian Git, Editing Toolbar, Outliner, and Advanced Tables:** selected interface colors, controls, and borders.

Styling only—install each plugin separately to use its features.

---

![Margin math, code, tables, tasks, and callouts](screenshots/showcase-details.png)

## 简体中文

[↑ 返回顶部](#margin) · [English](#english)

Margin 是一套受 Claude 启发的 Obsidian 主题，适合长篇阅读、学习笔记和日常写作。浅色模式采用温和的纸面背景，深色模式采用炭黑色背景，通过留白、细边框与柔和配色区分正文、标题和界面控件；仅使用本地字体，不在运行时联网加载任何资源。

### 特性

- **浅色与深色外观**：分别为背景、文字、Callout 和代码语法配色，强调色跟随 Obsidian 外观设置。
- **中英文排版**：为混排笔记提供字体回退，可调整行高和阅读宽度，保持实时预览与阅读视图的视觉一致性。
- **结构化笔记**：完整适配笔记属性（Properties）、标题、列表、链接、引用、Callout、任务、表格、数学公式与代码块。
- **克制的界面细节**：轻量边框与悬停反馈、可调侧边栏密度、清晰的键盘焦点，并遵循系统的减少动态效果偏好。

### 安装

需要 **Obsidian 1.13.0 及以上版本**。

1. 从 [Releases 页面](https://github.com/YeeChak/obsidian-margin/releases) 下载同一版本的 `manifest.json` 和 `theme.css`。
2. 打开 Obsidian 的 **设置 → 外观 → 主题**，点击右侧的文件夹图标直接打开 `.obsidian/themes/` 目录（默认在系统中为隐藏文件夹），在其中新建 `Margin` 文件夹并放入这两个文件。
3. 在 **设置 → 外观** 中选择 **Margin**。

```text
你的库/.obsidian/themes/Margin/
├─ manifest.json
└─ theme.css
```

手动更新时，用新版本的这两个文件替换旧文件即可。

### 自定义

可在 Obsidian 的 **设置 → 外观** 中调整**强调色**、**字体大小**，以及**界面字体、正文字体和等宽字体**。这里选择的字体同时优先于主题默认字体与 Style Settings 中的字体选项。

需要更多细节控制时，可安装可选插件 [Style Settings](https://github.com/mgmeyers/obsidian-style-settings)，打开其中的 **Margin** 分组。主题本身不依赖任何插件。

| 分组 | 可调整内容 |
| --- | --- |
| 颜色 | 当前外观模式的主背景颜色（侧边栏与悬停表面自动联动） |
| 排版 | 正文行高、阅读宽度（需开启“缩减栏宽”），以及默认界面、正文和代码字体列表 |
| 外观与密度 | 全局与代码块圆角、舒适或紧凑侧边栏、表格隔行背景、H2 左侧装饰线 |
| Claudian | 聊天面板独立字号，或跟随编辑器当前字号 |

#### 字体

默认界面与正文字体优先使用本机已安装的 **Inter Variable / Inter**，随后回退到 **Noto Sans SC** 和系统中文字体。代码字体按本机安装情况依次使用 **Cascadia Code**、**Cascadia Mono**、**JetBrains Mono** 或系统等宽字体。

无需额外安装字体。主题仅使用本地字体，不会在运行时联网下载字体或其他资源。

### 插件适配

Margin 为以下插件提供了针对性的配色、排版或布局调整：

- **Claudian**：对话间距、消息排版、输入区域、历史菜单和聊天字号设置，可在 Style Settings 的“Claudian”分组中调整。
- **Notebook Navigator**：导航与文件列表、选中状态、按钮和日历配色。
- **Codeblock Customizer**：行内代码的内边距与间距兼容。
- **Dataview、Tasks、Calendar 与 Kanban**：表格、任务细节、日历和看板表面配色。
- **Excalidraw、Image Converter、Obsidian Git、Editing Toolbar、Outliner 与 Advanced Tables**：部分界面配色、控件与边框。

仅提供样式适配，不包含插件功能；需要时请单独安装对应插件。

---

## Acknowledgements & License / 致谢与许可证

Some component designs were inspired by [Cupertino](https://github.com/aaaaalexis/obsidian-cupertino) — thanks to aaaaalexis for sharing that work.  
部分组件设计灵感来自 [Cupertino](https://github.com/aaaaalexis/obsidian-cupertino)，感谢 aaaaalexis 的开源分享。

- Releases & changelog: [GitHub Releases](https://github.com/YeeChak/obsidian-margin/releases)
- Bug reports & suggestions: [GitHub Issues](https://github.com/YeeChak/obsidian-margin/issues)
- License: [MIT](LICENSE)
