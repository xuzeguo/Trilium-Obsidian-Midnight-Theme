# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.3] - 2026-12-20

### Added

- `2em` first-line indent for top-level body paragraphs, exposed as `--om-paragraph-indent` (set `0` to disable).
- Centered / right-aligned paragraphs and image-only paragraphs are excluded from the indent; lists, blockquotes, table cells, collapsible sections, and captions are unaffected.
- Preview screenshots refreshed to show the default indent.

## [1.0.2] - 2026-12-20

### Changed

- Raised the default note-tree (left navigation) font size from `14px` to `15px`.
- Replaced hard-coded tree sizes with `--om-tree-font-size`; row height, title line height, custom icons, and expander arrows now scale with it.
- Documented how to override `--om-tree-font-size` from an `#appCss` note.

## [1.0.1] - 2026-12-20

### Changed

- Raised the default reading line height from `1.72` to `1.9` for roomier Chinese/CJK prose, exposed as `--om-reading-line-height`.
- Removed `!important` from reading-surface `line-height` declarations (body, headings, lists, blockquotes, inline code, code blocks, tables) and let paragraphs inherit from `.ck-content`.
- Table cell paragraphs keep a compact `1.62` line height even when prose line height is raised.

### Fixed

- `line-height` overrides in a `#appCss` note (for example `.ck-content p { line-height: 2.5 !important; }`) were silently overridden by the theme's higher-specificity `!important` rules.

## [1.0.0] - 2026-12-20

### Added

- Initial public release of the Obsidian Midnight theme for Trilium Notes 0.107.0 (classic edition).
- Layered dark surfaces and Catppuccin Mocha-based design tokens for the main canvas, sidebar, editor, cards, menus, dialogs, and status bar.
- Reading-first typography for headings, paragraphs, lists, blockquotes, links, inline code, code blocks, and tables.
- Obsidian-style note tree and tab styling with accent indicators for active items.
- Themed quick search, search highlights, search result cards, and auto-complete results.
- Themed CKEditor toolbar, dropdown panels, list items, and form controls.
- Complete overlay styling for context menus, global menu, tooltips, modals, options dialog, toasts, and status badges.
- Syntax highlighting palette for code blocks, plus generic CodeMirror dark styling for code notes.
- Documentation, preview screenshots, and MIT license.

### Known limitations

- Attribute fields are colored by field name, not by input value.
- Embedded images, SVGs, and Mermaid diagrams keep their original backgrounds.
- Verified only against Trilium Notes 0.107.0.
