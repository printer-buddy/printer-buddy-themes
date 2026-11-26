<!--
LICENSE

Copyright (C) 2026  sterling motuz <Sterling@dexabyte.ca>

for https://github.com/printer-buddy/printer-buddy

SPDX-License-Identifier: AGPL-3.0-only

Additional term (AGPL-3.0 section 7b, keep author credit): keep this header

Additional term (AGPL-3.0 section 7c, mark changed versions): if you make any changes, you must include a CHANGELOG with all changes and their dates
-->
# Printer Buddy themes

The themes listed in Printer Buddy under Settings → Theme. Picking one applies it to the whole box, on every device.

## Layout

```
themes.json            the list
<id>/theme.json        one theme
<id>/...               its pictures, fonts and theme.css
```

`<id>` is 1 to 40 lowercase letters, numbers or `-`, starting with a letter or number. File names use letters, numbers, `.`, `_` and `-`, and may be in subfolders.

## themes.json

One entry per theme:

```json
{ "id": "my-theme", "name": "My Theme", "author": "your name", "swatch": ["#0B0B0D", "#17161B", "#FF8A1F"], "preview": "preview.png" }
```

| Field | |
|---|---|
| `id` | the theme's folder name |
| `name`, `author` | shown on its card, up to 60 characters each |
| `swatch` | up to 5 colours shown on its card |
| `preview` | optional, a picture in the theme's folder shown on its card instead of the swatch |

## theme.json

Every part is optional. `printer-buddy/theme.json` is Printer Buddy's own look with every colour set; copy it to start.

```json
{
  "mode": "dark",
  "colors": { "dark": { "bg": "#0B0B0D", "orange": "#FF8A1F" }, "light": { "bg": "#f4f4f6" } },
  "fonts": { "text": { "family": "My Font", "file": "my-font.woff2" }, "mono": { "family": "My Mono", "file": "my-mono.woff2" } },
  "images": { "background": "background.jpg", "logo": "logo.svg", "sidebar": "sidebar.png" },
  "css": "theme.css"
}
```

| Part | |
|---|---|
| `mode` | `dark` or `light`: picking the theme switches the device to it |
| `colors` | separate `dark` and `light` sets; each colour is `#rgb`, `#rrggbb`, `#rrggbbaa`, `rgb(...)` or `rgba(...)` |
| `fonts` | `text` for everything, `mono` for the dashboard's monospace text; `file` is optional (`.woff2`, `.woff`, `.ttf`, `.otf`), without it the font must be on the device |
| `images` | `background` behind the whole page, `logo` next to the printer name, `sidebar` on the dashboard's side bar (`.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`) |
| `css` | a stylesheet for Printer Buddy's own page, for anything the parts above don't cover |

Colours, by their names in Printer Buddy:

| Name | |
|---|---|
| `bg` | page background |
| `text` | text |
| `orange` | the accent colour |
| `purple`, `lilac` | used for finished prints |
| `red`, `red-text` | errors |
| `card`, `card2`, `line`, `track`, `muted` | cards, lines and quieter text; see `printer-buddy/theme.json` for Printer Buddy's values |
| `bd-panel`, `bd-head`, `bd-line`, `bd-hover`, `bd-deep` | the dashboard's panels, panel headers, lines and hover |

### theme.css

Every `url(...)` in it must point at a picture or font in the theme's own folder, relative to `theme.css`. A theme whose `theme.css` loads anything from elsewhere, or uses `@import`, `image-set()`, `expression()`, `javascript:`, bindings or backslashes, can't be picked. Each file can be up to 15 MB (`theme.json` and `theme.css` up to 200 KB), and a theme can have up to 20 files.

## Trying a theme

Push your theme to a fork of this repo, then on your Printer Buddy box add this line to `printer-buddy.env` (in the Printer Buddy folder) and restart Printer Buddy:

```
PB_THEMES_URL=https://raw.githubusercontent.com/<your name>/printer-buddy-themes/<your branch>
```

Settings → Theme now lists the themes from your fork. Remove the line and restart to go back to this list.

## Adding a theme

Open a pull request that adds your theme's folder and its entry in `themes.json`. Porting a Fluidd or Mainsail theme is welcome: its colour, logo, background and custom.css fit `colors`, `images` and `theme.css`.
