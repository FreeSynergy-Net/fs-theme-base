# FreeSynergy · Themes

**CSS themes (colour, measure, effect values) for the FreeSynergy programs.**

One folder per theme: `<id>/<id>.css` (measures, shared), `<id>.light.css` and `<id>.dark.css` (colours per appearance), and `<id>/theme.toml` (series, origin, licence of the source, kind, base, status).
A theme is only CSS: it carries no font, no icons, no logos, no images. A font family name appears only as a hint in `theme.toml` (`font-hint`).

## Honest notes

- AI (Claude, Sonnet) took part in preparing these files; the values were extracted from public sources by AI helpers and are **not yet reviewed by a human**. A human look is still open before any release.
- The numbers are facts (single colour/size values) read from the named sources. No files, fonts, logos or icons of the originals are included.
- The theme IDs are our own, brand-free names. "Based on" is only a statement of origin, meant for comparing our look with the model.
- Themes whose values come only or mainly from GPL, AGPL or proprietary sources (leaf, tide, crisp) are not included for now; they need a human check first. Some included themes still touch such sources in part: `soft` (GPL sources: GNOME Software, Calendar), `flat` (Discover, mixed LGPL/GPL) and `gauge` (sizes from an AGPL source, colours our own); see the tables below.
- The themes taken from a model are overlays on a base style (`base` in `theme.toml` is our own default setting, `admin`, not a statement of the source). `paper`, `night`, `contrast` and `candy` are complete: they set every token of the reader. Per-component blocks are missing in all themes.
- The installed window host draws only its built-in style names: no theme of this repository can be chosen in a running program yet.
- The current reader of these files silently ignores tokens it does not know (for example `--fs-glass-*`, `--fs-focus-inner`, `--radius-sm`). Those values do not take effect yet; the glass effect of `glass` therefore does not work until the reader is extended.
- The licence assessment is not legal advice.

## Register

| ID | Series | Origin of the values | Licence of the source (our assessment, unchecked) | Status |
|---|---|---|---|---|
| `soft` | GNOME series (libadwaita) | libadwaita, GNOME Software | LGPL-2.1 / GPL; single numbers only | unchecked |
| `flat` | KDE series (Breeze) | KDE Breeze, Discover | LGPL-2.0+ / mixed; single numbers only | unchecked |
| `frost` | Windows WinUI series | UniGetUI | MIT | unchecked |
| `bar` | Gantt series (partial theme) | Frappe Gantt | MIT | unchecked |
| `glass` | own series, no model | own draft (all values set by us) | ours (MIT) | unchecked; contrast not measured |
| `gauge` | measure set (partial theme) | Nextcloud grid sizes only; colours our own | AGPL-3.0 for the sizes (everyday numbers, no colours) | unchecked |
| `ridge` | SAP Fiori Horizon series | OpenUI5, theming-base-content | Apache-2.0 | unchecked |
| `pane` | Windows Fluent 2 series | microsoft/fluentui | MIT | unchecked |
| `paper` | own series, no model: warm and calm | own draft (all values set by us) | ours (MIT) | unchecked by a human; contrast computed |
| `night` | own series, no model: deep dark blue | own draft | ours (MIT) | unchecked by a human; contrast computed |
| `contrast` | own series, no model: high contrast | own draft | ours (MIT) | unchecked by a human; contrast computed (text 7:1 or more, edges 4.5:1 or more) |
| `candy` | own series, no model: playful | own draft | ours (MIT) | unchecked by a human; contrast computed |

## Third-party sources

| Theme | Project | URL | Licence |
|---|---|---|---|
| `soft` | libadwaita | https://github.com/GNOME/libadwaita | LGPL-2.1 |
| `flat` | KDE Breeze | https://github.com/KDE/breeze | LGPL-2.0-or-later (not yet verified by us) |
| `frost` | UniGetUI | https://github.com/Devolutions/UniGetUI | MIT |
| `bar` | Frappe Gantt | https://github.com/frappe/gantt | MIT |
| `gauge` | Nextcloud server (sizes only) | https://github.com/nextcloud/server | AGPL-3.0 |
| `ridge` | OpenUI5, theming-base-content | https://github.com/SAP/openui5, https://github.com/SAP/theming-base-content | Apache-2.0 |
| `pane` | Fluent UI | https://github.com/microsoft/fluentui | MIT |

## Licence

Our own content: MIT (see `LICENSE`). Single values from third-party sources are facts and keep the status given in the tables until the review is done.

## Contrast of the complete themes

Computed (WCAG 2.1) on the token values with the reader of `fs-components-styles`, light and dark, not on drawn pictures: text, weak text and links at least 4.5:1, borders, focus and accent at least 3:1 against ground, panel and field; `contrast` uses 7:1 and 4.5:1.
