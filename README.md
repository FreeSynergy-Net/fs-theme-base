# FreeSynergy · Themes

**CSS themes (colour, measure, effect values) for the FreeSynergy programs.**

One folder per theme: `<id>/<id>.css` (measures, shared), `<id>.light.css` and `<id>.dark.css` (colours per appearance), and `<id>/theme.toml` (series, origin, licence of the source, kind, status).
A theme is only CSS: it carries no font, no icons, no logos, no images. A font family name appears only as a hint in `theme.toml` (`font-hint`).

## Honest notes

- AI (Claude, Sonnet) took part in preparing these files; the values were extracted from public sources by AI helpers and are **not yet reviewed by a human**.
- The numbers are facts (single colour/size values) read from the named sources. No files, fonts, logos or icons of the originals are included.
- The theme IDs are our own, brand-free names. "Based on" is only a statement of origin, meant for comparing our look with the model.
- Themes with a foreign source under AGPL, GPL or a proprietary guideline are marked `status = "prüfen"` (to be checked): whether and how their values may be used is decided by the reviewer, not here.
- Every theme is an overlay on a base theme; per-component blocks are missing.

## Register

| ID | Series | Origin of the values | Licence of the source (our assessment, unchecked) | Status |
|---|---|---|---|---|
| `soft` | GNOME series (libadwaita) | libadwaita, GNOME Software | LGPL-2.1 / GPL; numbers only | unchecked |
| `flat` | KDE series (Breeze) | KDE Breeze, Discover | LGPL-2.0+ / mixed; numbers only | unchecked |
| `frost` | Windows WinUI series | UniGetUI | MIT | unchecked |
| `leaf` | Android Material series | F-Droid client | GPL-3.0 | **to check** |
| `bar` | Gantt series (partial theme) | Frappe Gantt | MIT | unchecked |
| `glass` | own series, no model | own draft (all values set by us) | ours (MIT OR Apache-2.0) | unchecked; contrast not measured |
| `tide` | Vikunja series (partial theme) | Vikunja | AGPL-3.0 | **to check** |
| `gauge` | measure set (partial theme) | Nextcloud grid sizes only; colours our own | AGPL-3.0 for the sizes | **to check** |
| `ridge` | SAP Fiori Horizon series | OpenUI5, theming-base-content | Apache-2.0 | unchecked |
| `pane` | Windows Fluent 2 series | microsoft/fluentui | MIT | unchecked |
| `crisp` | Apple HIG series | public numbers of the guidelines | proprietary guidelines; single documented numbers only; very thin (5 of 16 colour fields) | **to check** |

## Licence

Our own content: MIT (see `LICENSE`). Values from third-party sources keep the status given in the table until the review is done.
