# logos

Public home for logos and icons used by my private projects, so they can be
referenced by URL from places like Unraid Docker templates.

## Usage

Reference a file by its raw URL, always in this form, with `main` and not
`refs/heads/main`:

```
https://raw.githubusercontent.com/some-data-guy/logos/main/<folder>/<file>
```

A file once published keeps its name and path, since other apps and
servers point at it.

### Unraid

A container's icon on Unraid's Docker page is its label
`net.unraid.docker.icon`, which names the folder's `icon_256x256.png` by
its raw URL:

- A container from an Unraid template: the template's **Icon URL**
  (advanced view; `<Icon>` in its XML). Unraid sets the label from it
  when it recreates the container.
- A Compose Manager project: the label on every service in the compose
  file:

  ```yaml
  labels:
    net.unraid.docker.icon: https://raw.githubusercontent.com/some-data-guy/logos/main/<folder>/icon_256x256.png
  ```

Unraid downloads an icon once and keeps it; after the URL changes, its
cached copy has to be dropped before the new icon shows.

### Adding a set

- One folder per project or service, named as it is, in lower case.
- Every folder holds the full set below, by exactly these names. A
  project with a logo keeps it and makes the missing files from it; one
  without draws three options that fit it, compares them light and dark
  at full size and at 16 px, and makes the set from the one picked.
- Check each file on light and dark backgrounds at 16, 32, 180 and
  512 px.
- Give the folder a section below, saying what its mark is and anything
  particular to its files, and the font any lockup's name is drawn from.
- Names in lockups are outlines, not text, from an openly licensed font
  (Inter Bold unless the project has its own face).
- Work on a branch, `logos-<folder>`, merged into `main`.
- Nothing private: this repository is public. No server or container
  names, no addresses, no personal details.

## The set

One folder per app, each holding the same thirteen files:

| File | Use |
| --- | --- |
| `logo.svg` | The master |
| `logo_light.svg`, `logo_dark.svg` | For light and for dark backgrounds |
| `mono.svg` | One colour, for pinned tabs and masks |
| `favicon.svg` | Favicon, drawn for small sizes; may switch with `prefers-color-scheme` |
| `favicon.ico` | Favicon at 16, 32 and 48 px |
| `icon_180x180.png` | Apple touch icon, opaque |
| `icon_192x192.png`, `icon_512x512.png` | Web app manifest icons |
| `icon_512x512_maskable.png` | Maskable manifest icon, the mark inside the safe zone |
| `icon_256x256.png` | Square, transparent, for Unraid's **Icon URL** |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name, for light and dark backgrounds; names are outlines, from openly licensed fonts |

PNGs are named `icon_<width>x<height>.png`. Each app's section below says
what its mark is and anything particular to its files.

## somedataguy

The sea chart's compass rose from somedataguy.com (an eight-point rose in a ring, the chart's red at its heart), on its parchment tile by day and the night chart in dark. The touch and maskable icons leave out the tile's edge and let the parchment be the tile. In `somedataguy/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the light version |
| `logo_light.svg` | Mark for light backgrounds |
| `logo_dark.svg` | Mark for dark backgrounds |
| `mono.svg` | One colour, for pinned tabs and masks |
| `favicon.svg` | Favicon, switches with `prefers-color-scheme` |
| `favicon.ico` | 16, 32 and 48 px |
| `icon_180x180.png` | Apple touch icon, opaque |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded tile |
| `icon_512x512_maskable.png` | PWA maskable icon, mark inside the safe zone |
| `icon_256x256.png` | Transparent, for Unraid's Icon URL |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name (Inter Bold, as outlines), for light and dark backgrounds |

## beacon

The central logging and monitoring system. Its mark is a lighthouse, drawn
after the one on the somedataguy sea chart: an ink tower on its rock, the
lantern lit amber and its light drawn as rays.

| File | What it is |
| --- | --- |
| `beacon/logo.svg` | The master |
| `beacon/logo_light.svg`, `beacon/logo_dark.svg` | For light and dark backgrounds |
| `beacon/mono.svg` | One colour, for pinned tabs and masks |
| `beacon/favicon.svg` | Favicon, switching with `prefers-color-scheme` |
| `beacon/favicon.ico` | Favicon at 16, 32 and 48 px |
| `beacon/icon_180x180.png` | Apple touch icon, opaque |
| `beacon/icon_192x192.png`, `beacon/icon_512x512.png` | PWA icons |
| `beacon/icon_512x512_maskable.png` | PWA maskable icon, inside its safe zone |
| `beacon/icon_256x256.png` | Transparent, with a white edge so it reads on dark too, for Unraid's Icon URL |
| `beacon/lockup_light.svg`, `beacon/lockup_dark.svg` | Mark and name; the name is outlined from Inter (SIL Open Font License) |

## beacon-home

beacon's sender at home, one of beacon's family: beacon's lantern, dome and rays set on a house, in beacon's ink, white and amber. In `beacon-home/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the light version |
| `logo_light.svg` | Mark for light backgrounds |
| `logo_dark.svg` | Mark for dark backgrounds |
| `mono.svg` | One colour, for pinned tabs and masks |
| `favicon.svg` | Favicon, switches with `prefers-color-scheme` |
| `favicon.ico` | 16, 32 and 48 px |
| `icon_180x180.png` | Apple touch icon, opaque |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded tile |
| `icon_512x512_maskable.png` | PWA maskable icon, mark inside the safe zone |
| `icon_256x256.png` | Transparent, for Unraid's Icon URL; a thin light edge keeps its outline on a dark page |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name (Inter Bold, as outlines), for light and dark backgrounds |

## blender-tests

A print nozzle laying an amber bead on two printed layers, in deep teal
(`#041312`) with an amber filament accent. In `blender-tests/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, mid teal, readable on light and dark |
| `logo_light.svg` | Mark for light backgrounds |
| `logo_dark.svg` | Mark for dark backgrounds |
| `mono.svg` | One colour, for pinned tabs and masks |
| `favicon.svg` | Favicon drawn for 16 px, switches with `prefers-color-scheme` |
| `favicon.ico` | 16, 32 and 48 px |
| `icon_180x180.png` | Apple touch icon, opaque |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded tile |
| `icon_512x512_maskable.png` | PWA maskable icon, mark inside the safe zone |
| `icon_256x256.png` | Transparent, for Unraid's Icon URL |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name, for light and dark backgrounds |

## caddy

The web server in front of the sites: a fingerpost on its mound, one arm in the sea chart's red, in its ink and parchment. In `caddy/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the light version |
| `logo_light.svg` | Mark for light backgrounds |
| `logo_dark.svg` | Mark for dark backgrounds |
| `mono.svg` | One colour, for pinned tabs and masks |
| `favicon.svg` | Favicon, switches with `prefers-color-scheme` |
| `favicon.ico` | 16, 32 and 48 px |
| `icon_180x180.png` | Apple touch icon, opaque |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded tile |
| `icon_512x512_maskable.png` | PWA maskable icon, mark inside the safe zone |
| `icon_256x256.png` | Transparent, for Unraid's Icon URL; a thin light edge keeps its outline on a dark page |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name (Inter Bold, as outlines), for light and dark backgrounds |

## courier

The courier between services: a letter under a red wax seal, carried closed end to end, in the sea chart's ink and parchment. In `courier/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the light version |
| `logo_light.svg` | Mark for light backgrounds |
| `logo_dark.svg` | Mark for dark backgrounds |
| `mono.svg` | One colour, for pinned tabs and masks |
| `favicon.svg` | Favicon, switches with `prefers-color-scheme` |
| `favicon.ico` | 16, 32 and 48 px |
| `icon_180x180.png` | Apple touch icon, opaque |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded tile |
| `icon_512x512_maskable.png` | PWA maskable icon, mark inside the safe zone |
| `icon_256x256.png` | Transparent, for Unraid's Icon URL; a thin light edge keeps its outline on a dark page |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name (Inter Bold, as outlines), for light and dark backgrounds |

## dendrite

A canvas for working out what to make: a dendrite, one stem forking twice
into four tips, the right-most decided in red, as a question grows options
and one is picked. In the canvas's own colours: the branches in its line
grey (`#c3ccca` on dark, `#3b4549` on light), the decided tip in its stamp
red (`#ff6b52` on dark, `#c4301c` on light), on a tile of its wall
(`#2a3134` to `#1d2224`, or `#f7f8f7` to `#dfe2e1`). In `dendrite/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the dark tile with its lighter edge, readable on light and dark |
| `logo_light.svg` | Pale tile, dark branches, for light backgrounds |
| `logo_dark.svg` | Dark tile with its lighter edge, for dark backgrounds |
| `mono.svg` | One colour: the tile with the dendrite cut out |
| `favicon.svg` | Drawn for 16 px, simpler than the master: three tips, the left branch forking and the red tip alone on the right, strokes of two pixels; pale or dark tile with `prefers-color-scheme` |
| `favicon.ico` | 16 and 32 px from the favicon's drawing, 48 px from the master, the dark tile |
| `icon_180x180.png` | Apple touch icon, opaque, the dark tile to its edges |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded dark tile |
| `icon_512x512_maskable.png` | PWA maskable icon, dark to the edges, the dendrite inside the safe zone |
| `icon_256x256.png` | Transparent corners, the dark tile with its lighter edge so it keeps its outline on a dark page, for Unraid's Icon URL |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name; the name is the canvas's own face, outlined from Newsreader Bold at its largest optical size (SIL Open Font License 1.1) |

## door

somedataguy's sign-in front door: an arched door on its step, its keyhole in the sea chart's red, in sepia ink on parchment (the night chart in dark). In `door/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the light version |
| `logo_light.svg` | Mark for light backgrounds |
| `logo_dark.svg` | Mark for dark backgrounds |
| `mono.svg` | One colour, for pinned tabs and masks |
| `favicon.svg` | Favicon, switches with `prefers-color-scheme` |
| `favicon.ico` | 16, 32 and 48 px |
| `icon_180x180.png` | Apple touch icon, opaque |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded tile |
| `icon_512x512_maskable.png` | PWA maskable icon, mark inside the safe zone |
| `icon_256x256.png` | Transparent, for Unraid's Icon URL; a thin light edge keeps its outline on a dark page |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name (Inter Bold, as outlines), for light and dark backgrounds |

## frame

A photo frame turned into a glanceable screen: a landscape screen in a
pale bezel showing three cards, one tall in sky blue (`#7cc4ff`), one
slate, one amber (`#f2b134`), on a dark rounded tile (`#1d2433`). Drawn
on a 16-unit grid, so every edge falls on a pixel at 16 px. In `frame/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the dark tile, readable on light and dark |
| `logo_light.svg` | Pale tile, ink bezel, for light backgrounds |
| `logo_dark.svg` | Dark tile with a lighter edge, for dark backgrounds |
| `mono.svg` | One colour: the tile with the screen cut out and the cards in it |
| `favicon.svg` | Favicon drawn for 16 px, switches with `prefers-color-scheme` |
| `favicon.ico` | 16, 32 and 48 px, the dark tile |
| `icon_180x180.png` | Apple touch icon, opaque square |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded tile |
| `icon_512x512_maskable.png` | PWA maskable icon, the screen inside the safe zone |
| `icon_256x256.png` | Rounded tile with transparent corners, for Unraid's Icon URL |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name, for light and dark backgrounds |

The name in the lockups is drawn from Inter Bold (SIL Open Font
License 1.1).

## home

A dashboard and API for a house's smart devices: a roof over a toggle
switched on, the house's controls under one roof. Teal (`#3ecf9e`, and
`#14a57a` on the light tile) and a pale ink on a dark rounded tile
(`#1f2f38` to `#121c22`), drawn on a 16-unit grid so the toggle's edges
fall on pixels at 16 px. In `home/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the dark tile, readable on light and dark |
| `logo_light.svg` | Pale tile, ink roof, for light backgrounds |
| `logo_dark.svg` | Dark tile with a lighter edge, for dark backgrounds |
| `mono.svg` | One colour: the tile with the roof and toggle cut out, the knob left in |
| `favicon.svg` | Favicon drawn for 16 px (the knob on whole pixels), switches with `prefers-color-scheme` |
| `favicon.ico` | 16, 32 and 48 px, the dark tile drawn for small sizes |
| `icon_180x180.png` | Apple touch icon, opaque, the tile to its edges |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded tile |
| `icon_512x512_maskable.png` | PWA maskable icon, the mark inside the safe zone |
| `icon_256x256.png` | Transparent corners, the dark tile with its lighter edge so it keeps its outline on a dark page, for Unraid's Icon URL |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name; the name is outlined from Inter Bold (SIL Open Font License) |

## ledger

The personal finance app. Its mark is a ruled ledger page on a green tile
(`#1d6b52`): a column of figures, the total in brass, and the double rule
under it. At 16 and 32 px it is drawn in a simpler form, with one figure,
the total and the double rule. In `ledger/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master: the page on its green tile, readable on light and dark |
| `logo_light.svg` | The tile with a darker edge, for light backgrounds |
| `logo_dark.svg` | The tile with a lighter edge, for dark backgrounds |
| `mono.svg` | One colour, the simple form's page with its lines cut out, for pinned tabs and masks |
| `favicon.svg` | Favicon in the simple form, on the tile, so the same on light and dark |
| `favicon.ico` | 16, 32 and 48 px, in the simple form |
| `icon_180x180.png` | Apple touch icon, opaque |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded tile |
| `icon_512x512_maskable.png` | PWA maskable icon, page inside the safe zone |
| `icon_256x256.png` | Rounded tile with transparent corners, for Unraid's Icon URL |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name, for light and dark backgrounds; the name is outlined from Inter (SIL Open Font License) |

## loft

A self-hosted photo and video library: a framed print of a hill and the
sun, one picture from the library on the wall. In the app's own paper,
ink and ochre: an ochre frame (`#8f5706`) round the print's mat
(`#ebe6db`), an ink hill and sun (`#171512`), on a paper tile (`#f6f3ec`)
with a ruled edge (`#d9d3c7`); on dark, a lighter ochre frame
(`#e0b25a`), a dark mat (`#26221d`) and a pale hill and sun (`#efe9dd`)
on the ink tile (`#13110f`). Drawn on a 64-unit grid, square corners on
the frame. In `loft/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the paper tile with its edge, readable on light and dark |
| `logo_light.svg` | The same, for light backgrounds |
| `logo_dark.svg` | Ink tile with a lighter edge, lighter ochre frame, pale hill and sun, for dark backgrounds |
| `mono.svg` | One colour, no tile: the frame, the hill and the sun |
| `favicon.svg` | Favicon drawn on a 16-unit grid for 16 px (a one-pixel frame, the sun a square, the hill one slope, all on whole pixels), switches with `prefers-color-scheme` |
| `favicon.ico` | 16, 32 and 48 px, the paper favicon |
| `icon_180x180.png` | Apple touch icon, opaque, the paper to its edges |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded paper tile |
| `icon_512x512_maskable.png` | PWA maskable icon, paper to the edges, the mark inside the safe zone |
| `icon_256x256.png` | Transparent corners, the paper tile with its ruled edge, for Unraid's Icon URL |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name; the name is loft's own face, outlined from Fraunces Italic at weight 500, optical size 34, WONK 0 (a plain "l", not the swash) and SOFT 50, as the app's masthead sets it (SIL Open Font License 1.1) |

## loft-sync

The Syncthing that brings loft's photos in from phones, one of loft's
family: loft's framed print, drawn smaller, with two arrows going round
it, in loft's paper, ink and ochre. The print is an ochre frame
(`#8f5706`) round the mat (`#ebe6db`) with an ink hill and sun
(`#171512`); the arrows are the frame's ochre, on the paper tile
(`#f6f3ec`) with its ruled edge (`#d9d3c7`). On dark, the lighter ochre
(`#e0b25a`), a dark mat (`#26221d`) and a pale hill and sun (`#efe9dd`) on
the ink tile (`#13110f`). Drawn on loft's 64-unit grid. In `loft-sync/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the paper tile with its edge, readable on light and dark |
| `logo_light.svg` | The same, for light backgrounds |
| `logo_dark.svg` | Ink tile with a lighter edge, lighter ochre frame and arrows, pale hill and sun, for dark backgrounds |
| `mono.svg` | One colour, no tile: the frame, the hill, the sun and the arrows |
| `favicon.svg` | Favicon drawn on a 16-unit grid for 16 px, all on whole pixels: a one-pixel frame round the mat, the sun a pixel, the hill a step, and the arrows straight, as harpoons (⇌) above and below the print; switches with `prefers-color-scheme` |
| `favicon.ico` | 16 px from the paper favicon, 32 and 48 px from the logo |
| `icon_180x180.png` | Apple touch icon, opaque, the paper to its edges |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded paper tile |
| `icon_512x512_maskable.png` | PWA maskable icon, paper to the edges, the mark at three quarters inside the safe zone |
| `icon_256x256.png` | Transparent corners, the paper tile with its ruled edge, for Unraid's Icon URL |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name; the name "loft-sync" in loft's own face, outlined from Fraunces Italic at weight 500, optical size 34, WONK 0 and SOFT 50, set as loft's lockup sets "loft" (SIL Open Font License 1.1) |

## mote

A world lit from beyond the frame: a dark disc with an amber crescent at
its limb, on a near-black rounded tile (`#0f0f12`). In `mote/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master: the mark on its tile, the source of `icon_512x512.png` |
| `logo_light.svg` | Mark without the tile, for light backgrounds |
| `logo_dark.svg` | Mark without the tile, for dark backgrounds |
| `mono.svg` | One colour, for pinned tabs and masks |
| `favicon.svg` | Favicon: a thicker crescent drawn for 32 px and under, on the tile, so it reads on light and dark |
| `favicon.ico` | 16, 32 and 48 px |
| `icon_180x180.png` | Apple touch icon, opaque |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded tile |
| `icon_512x512_maskable.png` | PWA maskable icon, mark inside the safe zone |
| `icon_256x256.png` | Transparent corners, for Unraid's Icon URL |
| `lockup_light.svg`, `lockup_dark.svg` | The mark above MOTE, the crescent as the O, for light and dark backgrounds |

## pawsy

Pawsy's paw in marigold (`#f3b84b`) on ink (`#1c2333`), as the app
installs with. In `pawsy/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master: the paw on its rounded ink square |
| `logo_light.svg` | The paw in ink, for light backgrounds |
| `logo_dark.svg` | The paw in marigold, for dark backgrounds |
| `mono.svg` | One colour, for pinned tabs and masks |
| `favicon.svg` | Favicon: the opaque square, the same on light and dark |
| `favicon.ico` | 16, 32 and 48 px |
| `icon_180x180.png` | Apple touch icon, opaque |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded square |
| `icon_512x512_maskable.png` | PWA maskable icon, paw inside the safe zone |
| `icon_256x256.png` | Rounded square with transparent corners, for Unraid's Icon URL |
| `lockup_light.svg`, `lockup_dark.svg` | Paw and name, for light and dark backgrounds |

## payback

A board game of dares for two players, each on their own phone: a black
envelope at a slant, as if just handed over, closed by a red wax seal
pressed with a lowercase p. In the game's own look: a satin black envelope
(`#1f1b26` to `#060509`) with fine light edges, the seal in its lipstick red
(`#e0144c`, lit `#ff5c86`, shaded `#7d0927`) and glowing on dark, on a smoke
tile (`#2b2535` to `#110f16`) or a pearl one (`#fbf9fd` to `#e9e4f0`). The
p is Jost Medium, as outlines. In `payback/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the smoke tile with its light edge, readable on light and dark |
| `logo_light.svg` | Pearl tile, the seal without its glow, for light backgrounds |
| `logo_dark.svg` | Smoke tile with its light edge, for dark backgrounds |
| `mono.svg` | One colour: the envelope, its flap and the seal cut apart, the p cut out |
| `favicon.svg` | Favicon drawn on a 16-unit grid (the seal a plain disc), pearl or smoke tile with `prefers-color-scheme` |
| `favicon.ico` | 16, 32 and 48 px, the smoke tile |
| `icon_180x180.png` | Apple touch icon, opaque, the smoke to its edges |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded smoke tile |
| `icon_512x512_maskable.png` | PWA maskable icon, smoke to the edges, the envelope inside the safe zone |
| `icon_256x256.png` | Transparent corners, the smoke tile with its light edge so it keeps its outline on a dark page, for Unraid's Icon URL |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name; the name is the game's own face, outlined from Jost Light in lower case, as its title is set (SIL Open Font License 1.1) |

## pwa

The offline-first base for the self-hosted web apps: a teal house with
sync arrows cut through it, on a rounded tile.

| File | Use |
| --- | --- |
| `pwa/logo.svg` | The logo, on its dark tile |
| `pwa/logo_light.svg` | Light tile, for light backgrounds |
| `pwa/logo_dark.svg` | Dark tile, for dark backgrounds |
| `pwa/mono.svg` | One colour (black), for pinned tabs and masks |
| `pwa/favicon.svg` | Favicon; light or dark tile with `prefers-color-scheme` |
| `pwa/favicon.ico` | Favicon at 16, 32 and 48 px |
| `pwa/icon_180x180.png` | Apple touch icon, opaque |
| `pwa/icon_192x192.png` | Web app manifest icon |
| `pwa/icon_512x512.png` | Web app manifest icon |
| `pwa/icon_512x512_maskable.png` | Maskable manifest icon, mark inside the safe zone |
| `pwa/icon_256x256.png` | Transparent, for Unraid's Icon URL |
| `pwa/lockup_light.svg` | Mark and name, for light backgrounds |
| `pwa/lockup_dark.svg` | Mark and name, for dark backgrounds |

The name in the lockups is drawn from Inter (SIL Open Font License).

## slate

A stack of three entries, the front one whole, on a dark rounded tile,
drawn on a 16-unit grid so every edge falls on a pixel at 16 px. Greys
only (`#22242a` to `#e6e7ea`). In `slate/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the dark tile, readable on light and dark |
| `logo_light.svg` | Pale tile, for light backgrounds |
| `logo_dark.svg` | Dark tile, for dark backgrounds |
| `mono.svg` | One colour, for pinned tabs and masks |
| `favicon.svg` | Favicon drawn for 16 px, switches with `prefers-color-scheme` |
| `favicon.ico` | 16, 32 and 48 px |
| `icon_180x180.png` | Apple touch icon (the original file, corners transparent) |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded tile |
| `icon_512x512_maskable.png` | PWA maskable icon, mark inside the safe zone |
| `icon_256x256.png` | Transparent, for Unraid's Icon URL |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name, for light and dark backgrounds |

## somedataguy-db

somedataguy.com's Postgres: the database cylinder, its top marked in the sea chart's red, in its ink and parchment. In `somedataguy-db/`:

| File | Use |
| --- | --- |
| `logo.svg` | Master mark, the light version |
| `logo_light.svg` | Mark for light backgrounds |
| `logo_dark.svg` | Mark for dark backgrounds |
| `mono.svg` | One colour, for pinned tabs and masks |
| `favicon.svg` | Favicon, switches with `prefers-color-scheme` |
| `favicon.ico` | 16, 32 and 48 px |
| `icon_180x180.png` | Apple touch icon, opaque |
| `icon_192x192.png`, `icon_512x512.png` | PWA icons, rounded tile |
| `icon_512x512_maskable.png` | PWA maskable icon, mark inside the safe zone |
| `icon_256x256.png` | Transparent, for Unraid's Icon URL; a thin light edge keeps its outline on a dark page |
| `lockup_light.svg`, `lockup_dark.svg` | Mark and name (Inter Bold, as outlines), for light and dark backgrounds |

## walter

Claude for the apps at home: a mole coming up out of the ground,
traced from its first favicon and drawn to its full-size drawing, with a
round nose and fine whiskers that contrast with what is behind them.

| File | Use |
| --- | --- |
| `walter/logo.svg` | The mole; ink on light, white on dark with `prefers-color-scheme` |
| `walter/logo_light.svg` | Ink (#1c1f24), for light backgrounds |
| `walter/logo_dark.svg` | White, for dark backgrounds |
| `walter/mono.svg` | One colour (black), for pinned tabs and masks |
| `walter/favicon.svg` | Favicon, without whiskers; ink or white with `prefers-color-scheme` |
| `walter/favicon.ico` | Favicon at 16, 32 and 48 px, on the dark tile |
| `walter/icon_180x180.png` | Apple touch icon, opaque |
| `walter/icon_192x192.png` | Web app manifest icon |
| `walter/icon_512x512.png` | Web app manifest icon |
| `walter/icon_512x512_maskable.png` | Maskable manifest icon, mark inside the safe zone |
| `walter/icon_256x256.png` | Transparent, for Unraid's Icon URL |
| `walter/lockup_light.svg` | Mark and name, for light backgrounds |
| `walter/lockup_dark.svg` | Mark and name, for dark backgrounds |

The name in the lockups is drawn from Roboto (Apache License 2.0).
