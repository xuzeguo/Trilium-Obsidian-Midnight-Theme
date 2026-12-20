# Obsidian Midnight for Trilium

> A restrained, comfortable dark theme for Trilium Notes — Obsidian-style reading hierarchy, a Catppuccin Mocha palette, and GitHub Dark-like code contrast.

[中文](README.md) · [Install](#installation) · [Palette](#palette) · [Known Limitations](#known-limitations) · [License](#license)

![Obsidian Midnight — main interface](docs/screenshots/hero.jpg)

## Overview

**Obsidian Midnight** is a single-file CSS theme for [Trilium Notes](https://github.com/zadam/trilium), built against the actual DOM and CSS variables of **Trilium Notes 0.107.0 (classic edition, not TriliumNext)**.

It does not turn Trilium into a different application. Instead, it gives the default interface a quiet, well-structured dark reading environment without touching any functionality, data, or workflow:

- **One code note to install** — pure CSS, no build step, no dependencies, no plugins.
- **No data changes** — does not modify application source, database schema, note content, or business attributes.
- **Easy to revert** — switch back to the traditional Trilium theme at any time; no database restore needed.

Three dark background layers do the heavy lifting: the deepest tone for sidebars, a mid tone for the editor surface, and a lighter tone for menus and overlays. Text contrast is tuned for long reading sessions, while code blocks, inline code, tables, search highlights, menus, and dialogs each follow consistent rules.

## Features

- **Layered dark surfaces**: sidebar / toolbar / status bar `#181825`, editor `#1E1E2E`, menus / dialogs / popovers `#242436`, cards / code blocks / active tabs `#313244`, borders `#45475A`.
- **Reading-first typography**: `1.1em` body text, `1.9` line height (tunable via `--om-reading-line-height`), a `2em` first-line indent (tunable via `--om-paragraph-indent`, top-level paragraphs only — no indent inside lists, blockquotes, or tables), clear `h1–h6` hierarchy, calm blockquotes and list markers, subtle link underlines.
- **Obsidian-style note tree**: `15px` tree text (tunable via `--om-tree-font-size`), rounded hover states, active items with a soft blue fill and a `3px` inset accent bar; icons and expander arrows scale with the font size.
- **Tabs and toolbar**: active tabs get a blue bottom indicator; toolbar buttons, quick search, and the global menu have complete hover / focus / active states.
- **Editor and code**: themed CKEditor toolbar, dropdown panels, and list items; inline code as a dark chip with cyan text; code blocks in JetBrains Mono with Catppuccin Mocha syntax colors.
- **Tables and quotes**: dark table headers, subtle dividers, zebra rows, row hover, and blockquotes with a blue accent border.
- **Search and highlights**: dark quick-search panel, soft yellow matches, orange dotted fuzzy matches, and search result cards with a blue selection bar.
- **Complete overlay styling**: context menus, global menu, dropdown panels, tooltips, modals, options dialog, status badges, scrollbars, and text selection.
- **Tunable design tokens**: core colors, fonts, and semantic colors live in the `:root:root` block at the top of the stylesheet.

## Preview

### Before / after

![Before (traditional dark) and after (Obsidian Midnight)](docs/screenshots/before-after.jpg)

### Code blocks and tables

![Code blocks, inline code, and tables](docs/screenshots/code-and-tables.jpg)

### Quick search and highlights

![Quick search panel and highlights](docs/screenshots/search-highlight.jpg)

| Note tree context menu | Global menu |
|---|---|
| [![Context menu](docs/screenshots/context-menu.jpg)](docs/screenshots/context-menu.jpg) | [![Global menu](docs/screenshots/global-menu.jpg)](docs/screenshots/global-menu.jpg) |

### Options dialog

[![Options dialog](docs/screenshots/options.jpg)](docs/screenshots/options.jpg)

> Preview screenshots are rendered from fictional demo content using the Obsidian Midnight palette and layout, solely to showcase the theme; they do not represent any real notes or business data. Click an image to open the full-size version.

## Compatibility

| Item | Status |
|---|---|
| Trilium Notes (classic) **0.107.0** | Tested |
| TriliumNext / other Trilium versions | Untested, not guaranteed |
| Operating system | CSS is platform independent; tested on macOS only |
| Dependencies | None (a single CSS file) |

The theme relies tightly on the DOM structure and built-in CSS variables of Trilium 0.107.0. Future versions may require adjustments. If something looks wrong, switch back to the traditional theme — your data stays untouched.

## Installation

### Manual installation (recommended)

1. Download [`Obsidian-Midnight.css`](Obsidian-Midnight.css) from this repository and copy its full contents.
2. In Trilium, create a new **Code note**, choose **CSS** as the language (MIME type `text/css`), and optionally title it `Obsidian Midnight`.
3. Paste the full CSS into the note and save it.
4. Open the note's **Owned attributes** and add two **Labels**:

   | Label name | Label value |
   |---|---|
   | `appTheme` | `obsidian-midnight` |
   | `appThemeBase` | `dark` |

   `appTheme` and `appThemeBase` are the label names; `obsidian-midnight` and `dark` are their respective values. Do not put both into a single field.

5. Open the top-right global menu → **Options** → **Appearance** → **Application theme**, and select your theme note title (`Obsidian Midnight` or whatever you named it).
6. If the UI does not update immediately, reload (`Cmd/Ctrl + R`) or restart Trilium.

> Keep the theme code note in a stable location (for example `Tools / Obsidian Midnight`) and do not delete it while the theme is active.

### Updating

Replace the content of the theme note with the new `Obsidian-Midnight.css`, save, and reload or restart Trilium.

> Saving the theme note does **not** hot-swap the stylesheet in an already-open window; the window keeps the CSS loaded at startup. If `Cmd/Ctrl + R` does not change the appearance, fully quit and reopen Trilium.

### Reverting / uninstalling

1. Open the global menu → **Options** → **Appearance**.
2. Set **Application theme** to **Traditional**.
3. Set **Color scheme** to **Follow system** (or your previous choice).
4. Reload or restart Trilium. Once the default UI is back, you may delete the theme code note if desired.

No database restore is required, and reverting does not delete any notes.

## Palette

The core palette comes from **Catppuccin Mocha**, with roles remapped for Trilium's interface layers.

| Role | Token | Value |
|---|---|---:|
| Main editor background | `--om-bg` | `#1E1E2E` |
| Sidebar / toolbar / status bar | `--om-sidebar` | `#181825` |
| Menus / dialogs / popovers | `--om-overlay` | `#242436` |
| Cards / code blocks / active tabs | `--om-card` | `#313244` |
| Borders | `--om-border` | `#45475A` |
| Body text | `--om-text` | `#CDD6F4` |
| Secondary text | `--om-text-secondary` | `#A6ADC8` |
| Muted text | `--om-muted` | `#7F849C` |
| Regular tree text | `--om-tree-text` | `#BAC2DE` |
| Accent blue | `--om-blue` | `#89B4FA` |
| Cyan keywords | `--om-cyan` | `#89DCEB` |
| Success | `--om-green` | `#A6E3A1` |
| Warning | `--om-yellow` | `#F9E2AF` |
| Error | `--om-red` | `#F38BA8` |
| Special accent | `--om-purple` | `#CBA6F7` |
| Orange accent | `--om-orange` | `#FAB387` |

Font stacks:

- Chinese: `PingFang SC` / `Hiragino Sans GB` / `Noto Sans CJK SC` / `Microsoft YaHei`
- Latin and numerals: `Inter` / `SF Pro Text` / system fallback
- Code: `JetBrains Mono` / `SF Mono` / `ui-monospace` / `Menlo` / `Consolas`

## Customization

All design tokens are grouped in the `:root:root { ... }` block at the top of `Obsidian-Midnight.css`. Edit, save, and reload the interface.

- **Change the accent color**: edit `--om-blue` and also its derived translucent tokens (`--om-blue-soft`, `--om-blue-soft-hover`, `--om-blue-ring`, etc.) plus the matching `rgba(137, 180, 250, ...)` literals in the file.
- **Tune body line height**: edit `--om-reading-line-height` (default `1.9`). From an `#appCss` note, use `.ck-content { --om-reading-line-height: 2.0; }`. Prose, lists, blockquotes, headings, tables, and code blocks no longer lock `line-height` with `!important`, so a plain `line-height` rule works too (table cells keep their compact `1.62` line height regardless of the prose setting).
- **Change the left-pane note tree size**: edit `--om-tree-font-size` (default `15px`). Row height, line height, icons, and expander arrows scale with it automatically. From an `#appCss` note, override it with:
  ```css
  body#trilium-app {
      --om-tree-font-size: 16px;
  }
  ```
- **Tune paragraph first-line indent**: edit `--om-paragraph-indent` (default `2em`, i.e. two CJK characters wide; set to `0` to disable). The indent applies only to top-level body paragraphs — paragraphs inside list items, blockquotes, table cells, collapsible sections, and captions stay flush left. Centered / right-aligned paragraphs and image-only paragraphs are skipped automatically. From an `#appCss` note, use `.ck-content { --om-paragraph-indent: 2.5em; }`.
- **Change fonts**: edit `--om-font-sans` (UI and body) or `--om-font-mono` (code).
- **Change syntax colors**: find the `Syntax highlighting` section and adjust the referenced `--om-*` tokens.
- **Tip**: prefer editing tokens over selectors. The high-specificity `body#trilium-app ...` selectors and `!important` declarations are intentional, to override Trilium's default styles; body line height is deliberately left overridable so an `#appCss` note can fine-tune it.

> The `@font-face` rule at the top points to the JetBrains Mono asset bundled with Trilium 0.107.0. On other versions where that path is missing, text falls back to `SF Mono` / `Menlo` / `Consolas`.

## Known Limitations

1. **Attribute values are not colored by state**: the current DOM only exposes field names (`domain`, `type`, `status`, `source`), not the input values, as selectable states. The theme therefore colors by field name — domain cyan, type purple, status yellow, source orange. Pure CSS cannot color arbitrary text values such as `Published` / `Draft`; no attribute values are changed.
2. **Embedded assets keep their own backgrounds**: backgrounds inside images, SVGs, and Mermaid diagrams (such as white-background charts) cannot be repainted by CSS; the theme only styles the surrounding interface.
3. **Verified on 0.107.0 only**: other Trilium versions may need adaptation, including the `@font-face` path for JetBrains Mono.
4. **Code-note viewer uses generic fallback styling**: CodeMirror surfaces (background, gutter, active line, selection) are themed, but not every code note type or third-party plugin has been individually verified.
5. **Existing global CSS still applies**: the theme does not delete or rewrite your existing global CSS notes. If your global rules are very aggressive, you may need to adjust specificity or order.
6. **Hidden off-screen panes**: Trilium's hidden split panes remain off-screen to the left; no horizontal overflow was observed in the visible area.
7. **Color scheme buttons do not apply to custom themes**: this is existing Trilium 0.107 behavior. Custom themes are loaded through the `appTheme` label and selected in the application theme dropdown.
8. **Not a general-purpose component library**: the theme overrides Trilium 0.107.0 with high-specificity selectors and makes no compatibility promise for other Electron or web apps.

## Repository Layout

```text
.
├── Obsidian-Midnight.css      # Complete theme (single CSS file)
├── README.md                  # Chinese documentation
├── README_EN.md               # English documentation
├── CHANGELOG.md               # Release history
├── LICENSE                    # MIT
└── docs/
    └── screenshots/           # Preview screenshots
```

## Contributing

Issues and pull requests are welcome. When reporting a visual issue, please include:

- Trilium version and operating system;
- A screenshot of the affected area;
- Steps to reproduce (e.g. note type, menu, or dialog).

For new features or palette tweaks, please keep the theme single-file, dependency-free, token-first (`--om-*`), and free of changes to note data or business logic.

## Acknowledgements

- Palette inspired by [Catppuccin](https://github.com/catppuccin/catppuccin) **Mocha** (MIT).
- Reading hierarchy and note tree interaction inspired by [Obsidian](https://obsidian.md/).
- Code and table contrast informed by GitHub Dark conventions.
- Thanks to [Trilium Notes](https://github.com/zadam/trilium) for its strong theming support.

This project is not affiliated with Trilium Notes, Obsidian, Catppuccin, or GitHub.

## License

[MIT](LICENSE) © 2026 xuzeguo
