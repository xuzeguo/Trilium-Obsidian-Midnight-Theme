# Obsidian Midnight for Trilium

> 一款克制、耐看的 Trilium Notes 暗色主题：Obsidian 式的阅读层级，Catppuccin Mocha 的配色体系，以及 GitHub Dark 风格的代码对比度。

[English](README_EN.md) · [安装](#安装) · [配色系统](#配色系统) · [已知限制](#已知限制) · [许可证](#许可证)

![Obsidian Midnight 主题主界面](docs/screenshots/hero.jpg)

## 这是什么

**Obsidian Midnight** 是为 [Trilium Notes](https://github.com/zadam/trilium) 打造的单文件 CSS 主题，当前基于 **Trilium Notes 0.107.0（经典版，非 TriliumNext）** 的实际界面结构与 CSS 变量编写。

它的目标不是把 Trilium 变成另一个软件，而是在不改变任何功能、数据与工作流的前提下，把默认界面整理成一套安静、层次清晰的暗色阅读环境：

- **一个代码笔记即可加载**：纯 CSS，无构建步骤、无第三方依赖、无插件。
- **不改数据**：不修改应用源码、数据库结构、笔记正文或业务属性。
- **可随时退出**：切回 Trilium 传统主题即可完全恢复，不需要还原数据库。

配色上采用三层暗色背景：侧栏最深、编辑区居中、浮层略亮；文字对比度经过控制，长时间阅读不刺眼；代码块、行内代码、表格、搜索高亮与各类菜单都有独立而统一的视觉规则。

## 特性

- **分层暗色背景**：侧栏 / 顶栏 / 状态栏 `#181825`，主编辑区 `#1E1E2E`，菜单 / 弹窗 / 浮层 `#242436`，卡片 / 代码块 / 激活标签 `#313244`，边框 `#45475A`。
- **阅读优先的正文排版**：`1.1em` 正文、`1.9` 行高（`--om-reading-line-height` 可调）、`2em` 首行缩进（`--om-paragraph-indent` 可调，仅顶层段落，列表 / 引用 / 表格内不缩进）、清晰的 `h1–h6` 层级、柔和的引用块与列表标记、低调的链接下划线。
- **Obsidian 风格的笔记树**：`15px` 导航字号（`--om-tree-font-size` 可调）、圆角悬停项、激活项使用蓝色弱底与 `3px` 内嵌指示条，图标与展开箭头随字号自动缩放。
- **标签页与工具栏**：激活标签带蓝色底部指示条；顶栏按钮、快速搜索框、全局菜单均有完整 hover / focus / active 状态。
- **编辑器与代码**：CKEditor 工具栏、下拉面板、列表项统一暗色；行内代码为深色卡片配青色文字；代码块使用 JetBrains Mono 与 Catppuccin Mocha 语法高亮。
- **表格与引用**：深色表头、细分隔线、斑马纹与行悬停；引用块左侧蓝色强调线。
- **搜索与高亮**：快速搜索面板暗色化，命中词柔黄底黄字，模糊匹配为橙色点状下划线，搜索结果卡片选中时带蓝色指示条。
- **完整的浮层体系**：右键菜单、全局菜单、下拉面板、Tooltip、弹窗、选项页、状态徽章、滚动条与文本选区均有对应样式。
- **可调设计令牌**：核心颜色、字体与状态色集中在文件顶部的 `:root:root` 变量区，改一处即可换肤。

## 预览

### 修改前后对比

![修改前（传统暗色）与修改后（Obsidian Midnight）对比](docs/screenshots/before-after.jpg)

### 代码块与表格

![代码块、行内代码与表格](docs/screenshots/code-and-tables.jpg)

### 快速搜索与高亮

![快速搜索面板与搜索高亮](docs/screenshots/search-highlight.jpg)

| 笔记树右键菜单 | 全局菜单 |
|---|---|
| [![右键菜单](docs/screenshots/context-menu.jpg)](docs/screenshots/context-menu.jpg) | [![全局菜单](docs/screenshots/global-menu.jpg)](docs/screenshots/global-menu.jpg) |

### 选项弹窗

[![选项弹窗](docs/screenshots/options.jpg)](docs/screenshots/options.jpg)

> 预览截图按 Obsidian Midnight 的配色与布局用虚构演示内容制作，仅用于展示主题效果，不代表任何真实笔记或业务数据。点击图片可查看原图。

## 兼容性

| 项目 | 状态 |
|---|---|
| Trilium Notes（经典版）**0.107.0** | 已实测 |
| TriliumNext / 其他 Trilium 版本 | 未测试，不保证兼容 |
| 操作系统 | CSS 不依赖平台；目前仅在 macOS 上实测 |
| 依赖 | 无（单个 CSS 文件） |

主题深度依赖 Trilium 0.107.0 的 DOM 结构与内置 CSS 变量。如果未来版本调整了结构，部分样式可能需要适配；出现异常时按下方步骤切回传统主题即可，不会影响数据。

## 安装

### 手动安装（推荐）

1. 下载本仓库中的 [`Obsidian-Midnight.css`](Obsidian-Midnight.css) 并复制全文。
2. 在 Trilium 中新建一个**代码笔记（Code note）**，语言选择 **CSS**（MIME 类型为 `text/css`），标题可设为 `Obsidian Midnight 主题`。
3. 将 CSS 全文粘贴到该笔记中并保存。
4. 打开该笔记的**笔记属性（Owned attributes）**，添加两个**标签（Label）**：

   | 标签名 | 标签值 |
   |---|---|
   | `appTheme` | `obsidian-midnight` |
   | `appThemeBase` | `dark` |

   注意：`appTheme` 和 `appThemeBase` 是标签名，`obsidian-midnight` 和 `dark` 是各自的值，不要写进同一个字段。

5. 打开右上角全局菜单 → **选项** → **外观** → **应用主题**，选择 `Obsidian Midnight 主题`（列表中显示的是主题笔记标题）。
6. 如果界面没有立即变化，刷新界面（`Cmd/Ctrl + R`）或重启 Trilium。

> 建议把主题笔记放在一个固定目录（例如 `工具 / Obsidian Midnight 主题`）并保留，不要删除。

### 更新主题

用新版本 `Obsidian-Midnight.css` 的内容覆盖主题笔记正文并保存，然后刷新或重启 Trilium。

> 保存主题笔记**不会**让已经打开的窗口自动换样式，当前窗口仍会沿用启动时加载的旧 CSS。如果 `Cmd/Ctrl + R` 刷新后外观没有变化，请完全退出并重新打开 Trilium。

### 恢复 / 卸载

1. 打开全局菜单 → **选项** → **外观**。
2. 将**应用主题**切换为 **传统 / Traditional**。
3. 将**配色方案**切换为 **跟随系统 / Follow system**（即你原先使用的方案）。
4. 刷新或重启 Trilium，确认已恢复默认界面后，可按需删除主题代码笔记。

不需要还原数据库；恢复原主题也不会删除任何笔记内容。

## 配色系统

主题主色板取自 **Catppuccin Mocha**，并针对 Trilium 的界面层级重新分配了角色。

| 用途 | 变量 | 色值 |
|---|---|---:|
| 主编辑区背景 | `--om-bg` | `#1E1E2E` |
| 侧边栏 / 工具栏 / 状态栏 | `--om-sidebar` | `#181825` |
| 浮层 / 菜单 / 弹窗 | `--om-overlay` | `#242436` |
| 卡片 / 代码块 / 激活标签 | `--om-card` | `#313244` |
| 边框 | `--om-border` | `#45475A` |
| 正文文字 | `--om-text` | `#CDD6F4` |
| 次级文字 | `--om-text-secondary` | `#A6ADC8` |
| 弱化文字 | `--om-muted` | `#7F849C` |
| 笔记树普通文字 | `--om-tree-text` | `#BAC2DE` |
| 主强调蓝 | `--om-blue` | `#89B4FA` |
| 青色关键词 | `--om-cyan` | `#89DCEB` |
| 成功状态 | `--om-green` | `#A6E3A1` |
| 警告状态 | `--om-yellow` | `#F9E2AF` |
| 错误状态 | `--om-red` | `#F38BA8` |
| 特殊强调 | `--om-purple` | `#CBA6F7` |
| 橙色强调 | `--om-orange` | `#FAB387` |

字体栈：

- 中文：`PingFang SC` / `Hiragino Sans GB` / `Noto Sans CJK SC` / `Microsoft YaHei`
- 英文与数字：`Inter` / `SF Pro Text` / 系统字体回退
- 代码：`JetBrains Mono` / `SF Mono` / `ui-monospace` / `Menlo` / `Consolas`

## 自定义

所有设计令牌都集中在 `Obsidian-Midnight.css` 文件顶部的 `:root:root { ... }` 区块，修改后保存并刷新界面即可。

- **更换强调色**：修改 `--om-blue`，并同步调整依赖它的半透明变量（`--om-blue-soft`、`--om-blue-soft-hover`、`--om-blue-ring` 等）以及文件中对应的 `rgba(137, 180, 250, ...)` 值。
- **调整正文行高**：修改 `--om-reading-line-height`（默认 `1.9`）。可以在 `#appCss` 笔记里写 `.ck-content { --om-reading-line-height: 2.0; }`；正文、列表、引用、标题、表格与代码块的 `line-height` 均未使用 `!important`，直接写 `line-height` 也能生效（表格单元格会保留较紧凑的 `1.62` 行高，不受正文行高影响）。
- **调整左侧导航（笔记树）字号**：修改 `--om-tree-font-size`（默认 `15px`）。行高、行距、图标和展开箭头都会按它联动，不用逐条改选择器。也可以直接在 `#appCss` 笔记里覆盖：
  ```css
  body#trilium-app {
      --om-tree-font-size: 16px;
  }
  ```
- **调整段落首行缩进**：修改 `--om-paragraph-indent`（默认 `2em`，即两个汉字宽度；设为 `0` 可关闭）。缩进只作用于顶层正文段落，列表项、引用块、表格单元格、折叠块和图注内的段落都不缩进；居中 / 右对齐段落和只含图片的段落也会自动跳缩进。也可以在 `#appCss` 里写 `.ck-content { --om-paragraph-indent: 2.5em; }`。
- **更换字体**：修改 `--om-font-sans`（界面与正文）或 `--om-font-mono`（代码）。
- **调整代码配色**：搜索 `Syntax highlighting` 段落，修改各 token 对应的 `--om-*` 变量。
- **建议**：优先修改变量，而不是改选择器。文件中的 `body#trilium-app ...` 高特异性选择器与 `!important` 是为了覆盖 Trilium 默认样式，属于有意设计；但正文行高特意留出了可覆盖空间，方便 `#appCss` 按个人习惯微调。

> 文件顶部的 `@font-face` 引用了 Trilium 0.107.0 内置的 JetBrains Mono 资源路径；在其他版本上如果该地址不存在，字体会自动回退到 `SF Mono` / `Menlo` / `Consolas`，不影响使用。

## 已知限制

1. **属性状态不按值着色**：升级属性输入框的当前 DOM 只暴露字段名（`domain`、`type`、`status`、`source`），不暴露输入值的可选中状态。因此主题按字段名做语义配色：领域青、类型紫、状态黄、来源橙。纯 CSS 无法按 `Published` / `Draft` 等文本逐值着色，也没有修改任何属性值。
2. **嵌入素材保留自身背景**：图片、SVG、Mermaid 等素材内部的背景（例如白底图表）无法由 CSS 重绘，主题只会调整其外围界面。
3. **仅针对 0.107.0 验证**：不会主动破坏应用，但升级到其他 Trilium 版本后可能需要适配；JetBrains Mono 的 `@font-face` 路径同样绑定 0.107.0。
4. **代码笔记查看器为通用样式**：已为 CodeMirror 编辑器设置深色背景、行号槽、选中行与选区，但未逐一验证所有代码笔记类型与第三方插件。
5. **既有的全局 CSS 仍会生效**：主题不会删除或改写你已有的全局 CSS 笔记；若你的全局样式带有很高的优先级，可能需要自行调整顺序或选择器。
6. **隐藏离屏分栏**：Trilium 原有隐藏分栏会保留在左侧离屏区域，未检查到由此产生的横向溢出。
7. **配色方案按钮不适用自定义主题**：这是 Trilium 0.107 的既有行为；自定义主题由 `appTheme` 标签加载，应用主题下拉框中选中即可。
8. **非通用组件库**：主题通过高特异性选择器覆盖默认界面，适用于 Trilium 0.107.0，不对其他 Electron / Web 应用做兼容承诺。

## 目录结构

```text
.
├── Obsidian-Midnight.css      # 完整主题（单文件 CSS）
├── README.md                  # 中文说明
├── README_EN.md               # English README
├── CHANGELOG.md               # 版本记录
├── LICENSE                    # MIT
└── docs/
    └── screenshots/           # 预览截图
```

## 参与贡献

欢迎提交 Issue 或 Pull Request。反馈样式问题时，建议附上：

- Trilium 版本与操作系统；
- 出现问题的界面截图；
- 复现步骤（例如打开某类笔记、某个菜单或某个弹窗）。

如果提交新功能或颜色调整，请尽量保持：单文件、无外部依赖、优先使用现有 `--om-*` 设计令牌、不修改笔记数据与业务逻辑。

## 致谢

- 配色灵感来自 [Catppuccin](https://github.com/catppuccin/catppuccin) 的 **Mocha** 调色板（MIT）。
- 阅读层级与笔记树交互灵感来自 [Obsidian](https://obsidian.md/)。
- 代码与表格对比度参考了 GitHub Dark 的视觉习惯。
- 感谢 [Trilium Notes](https://github.com/zadam/trilium) 提供强大的自定义主题能力。

本项目与 Trilium Notes、Obsidian、Catppuccin、GitHub 的维护者无关联。

## 许可证

[MIT](LICENSE) © 2026 xuzeguo
