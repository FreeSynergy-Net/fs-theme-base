# CLAUDE.md – fs-themes

## What is this?

Data repo: CSS themes (one folder per theme, `<id>.css` + `.light.css` + `.dark.css` + `theme.toml`). No code.

## Rules

- Language in files: **English**; chat: **German**.
- Only CSS and TOML. No fonts, icons, logos, images; a theme sets no `--fs-font-family` and no `--fs-icon-*` (font name only as `font-hint` in `theme.toml`).
- Token names must be the ones the theme reader knows (`fs-components-styles/src/theme_tokens.rs`).
- Values are facts from named sources; record origin and licence in `theme.toml`. `status = "ungeprüft"` stays until a reviewer decides.
- No CHANGELOG.md. Commit identity: FreeSynergy <support@freesynergy.net>.
