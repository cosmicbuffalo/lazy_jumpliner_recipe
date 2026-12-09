# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-12-09

First tagged release.

### Added
- **lazy.nvim recipe**: `lazy.lua` adds two plugin specs to your config, both loaded on the first `f`/`F`/`t`/`T` press
  - [cosmicbuffalo/eyeliner.nvim](https://github.com/cosmicbuffalo/eyeliner.nvim) highlights the characters you can jump to on the current line
  - [echasnovski/mini.jump](https://github.com/echasnovski/mini.jump) (optional) makes `f`/`F`/`t`/`T` repeatable and multi-line
- **Options** (passed as the recipe's `opts`, both off unless set to `true`):
  - `enable_eyeliner_by_default`: start with eyeliner highlighting on. When off, eyeliner is set up and then disabled
  - `enable_mini_jump`: set up mini.jump and have it drive the highlighting. When off, eyeliner maps `f`/`F`/`t`/`T` itself
- **`:ToggleFTHighlighting`** and **`<leader>uf`**: turn eyeliner highlighting on or off, with a notification
- **Highlighting**: targets are shown only after pressing `f`/`F`/`t`/`T` (no dimming); characters reachable with one press are white, bold and underlined (`EyelinerPrimary`), those needing a second press are red and underlined (`EyelinerSecondary`)
- **Disabled in** `nofile` buffers and the `NerdTree`, `NvimTree`, `NeoTree` and `neo-tree` filetypes
- **With mini.jump enabled**:
  - eyeliner highlights the targets when mini.jump asks for a target, in mini.jump's direction
  - `<Esc>` stops jumping
  - each jump is recorded in the jumplist (`<C-o>`/`<C-i>`)

### Behavior worth knowing
- **mini.jump is installed even when `enable_mini_jump` is off**: its spec is always added and loads on `f`/`F`/`t`/`T`, but its setup is skipped
- **With mini.jump enabled, highlighting is always on**: `enable_eyeliner_by_default = false` does not stop the highlights shown on each mini.jump target
- **Case sensitivity follows `smartcase`** when mini.jump is enabled: target matching is case-sensitive when `smartcase` is set and case-insensitive otherwise
- **Highlight colors are set once, at load**: changing colorscheme afterwards clears them, and eyeliner falls back to the theme's `Constant`/`Define` colors
