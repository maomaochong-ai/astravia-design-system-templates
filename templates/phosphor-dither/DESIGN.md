# Phosphor Dither

A worked example ships as `demo.html`: the release card for Vetta 0.6.47, the version that made the Vetta Design canvas fast. The first screen is the card itself. Below it, the same language states the rules, shows an off-style counter-example, and puts the card on a phone.

## Atmosphere

A CRT at rest next to a printed sheet. The loud half is near-black with a faint canvas dot grid, and green light rises from its bottom edge as ordered-dither cells: a 4×4 Bayer matrix of square cells, each either lit or dark. The version number and the headline figures are made of the same cells. The quiet half is paper, where the changes are read in plain sentences. A coarse band of cells dissolves ground into green into paper between them.

The system is about before and after. Old values are dead grey and struck through. New values are phosphor green, large, with a short green bloom. Multipliers (`149×`, `43×`) are the loudest thing on any screen.

One illustration carries the headline change: in the demo the Vetta blob bursts out of its old grey shell and rides a big dithered UP arrow, leaving chaotic grey stutter spikes behind for a flat, clean green line.

Fits release cards and changelogs, performance and benchmark reports, build and CI summaries, metric and status pages, launch posts for developer tools, and anything whose news is a number that got better. A poor fit for photography, long reading, warm consumer brands, and screens that need soft depth or rounded chrome.

## Color roles

Frames take colour from the tokens in `theme.css`. Green is the only colour of light.

- `surface` is the CRT ground of the loud half. `surface-raised` is one tone step up, for a tile or a panel that sits on the ground, never a card with a border.
- `surface-foreground` is light text on the ground. `muted` is secondary text there: mastheads, build lines, captions.
- `primary` and `phosphor` are the lit cell: headline figures, the version's top rows, the clean line, the arrow's edge. `primary-foreground` is the ground, for type on a lit fill.
- `accent` and `go` are the cell fill one step down: dither washes, the arrow body, the PERF tag on the dark. `go-deep` is the shadow cell under numerals and the far end of a wash.
- `was` paints the past: stutter spikes, the old shell, a dissolving bar. `was-text` is the struck old value. Neither is ever used for something current.
- `paper` is the reading sheet. `ink` is its text, `ink-soft` its subtitles and labels.
- `ink-go` is the new value and the PERF tag on paper. `ink-new` and `ink-fix` are the NEW and FIX tags on paper. `tag-new` and `tag-fix` are the same tags on the dark. Tag colours mark a word or a chip; they never fill a block.
- `select` is the canvas selection box and its handles. `blob`, `blob-light` and `blob-deep` are the mascot's three dither levels and nothing else.
- `danger` is a real regression or an error, written in words. A regression that is honest data stays in the report; it is not hidden by colour.

No violet, no cyan neon, no second accent hue. A page that needs more distinction uses tone steps of green and grey.

## Typography

- Display: `font-display`, Archivo Variable (`@fontsource-variable/archivo`, import `wdth.css`), weight 800–900, `font-stretch` 108–118%, tabular figures, tracking −0.02em. Headline sentence and every figure. Figures carry `shadow-glow`.
- Text: `font-sans`, the same Archivo at 400–700, normal width. Every sentence, the theme titles and the change lines. 17–22px on a wide card, 15–16px in lists, ink on paper or `surface-foreground` on the dark.
- Instrument: `font-mono`, Departure Mono (`@fontsource/departure-mono`), 12–16px, uppercase and tracked about 0.06em. Mastheads, build lines (`FROM 0.6.46 → 52 COMMITS`), tag words, units on readouts, captions on the scene. Never a sentence.
- Cell type: the version number is not set in a font at all. It is rasterised from the display face into `cell` squares, lit phosphor at the top and green lower down, with a dithered `go-deep` shadow offset by one cell diagonally.

Scale on a 1920 card: version about 200px tall in cells, headline 96–100px, figures in the band 58–66px, theme titles 27–30px, change lines 17–19px, mono 14–16px. On a 1280 screen take about two thirds of each. Nothing under 13px on a page, 11px in an app.

## Spacing & layout

- Two halves. The loud half takes 40–45% of the width on the left; the paper half takes the rest. The seam sits on the boundary, `cell-seam` (8px) cells over 80–136px, three colours, no straight edge.
- Loud half, top to bottom: masthead row (build id left, a canvas zoom readout right), the version in cells, the build line, the PERF / NEW / FIX counts with dithered chips, and the illustration anchored to the bottom edge, which also carries the bottom wash.
- Paper half, top to bottom: masthead row, one headline sentence ending in a full stop, one subtitle line, the metric band, the grouped changes in a 2×2 grid, and the tag legend on the bottom edge.
- Grouping is space and tone. The metric band is the only dark block on paper. No rules between themes, no boxes around changes.
- Padding 56–80px on a 1920 card, 36–56px at 1280, 20px on a phone. All cells are whole CSS pixels: an image of cells is drawn at its cell size and shown at 100%, never scaled by a fraction.

## Components

- **Dither wash:** a ramp of Bayer cells in `go`, solid at the bottom edge and dissolving upward to the ground. Lit cells carry most of the light, unlit cells a faint tint. Used at the bottom of the loud half, under the metric band and under tiles. Cell size `cell-wash`.
- **Version in cells:** see Typography. Optionally shown as a selected canvas element: a 2px `select` box with eight square white handles, a frame name above it, and a pointer at the bottom right corner. One selection per screen.
- **Build line:** mono, `FROM <previous> → <n> COMMITS`, the arrow in `go`, the count in `phosphor`.
- **Counts:** a 20–24px dithered square chip in the tag colour, the count in display figures in the same colour, the tag word in mono `muted`.
- **Metric band:** a `surface` block on paper with a wash rising inside it, four (or two) figures in `phosphor` with `shadow-glow`, a label in text weight 600, and a mono detail line giving before → after.
- **Before → now row:** label, the old value struck in `was-text`, a grey dither bar dissolving to nothing, the new value in `phosphor`, the multiplier in display figures aligned right.
- **Change line:** a mono tag (`PERF`, `NEW`, `FIX`) in its tag colour in a fixed 46–58px column, then a plain sentence. The new value inside it is display weight 800 in `ink-go`.
- **The blob:** a round blue body shaded with three dither levels (`blob-deep`, `blob`, `blob-light`), a white specular cell cluster upper left, two tall oval eyes with tall pupils glancing toward the headline, pink blush cells. It always acts out the headline change; it never just stands there.
- **Stutter spikes and the clean line:** grey dithered bars of uneven height for the old behaviour, ending in a flat two-cell `phosphor` line with a green glow under it for the new.
- **Tags on the dark vs. on paper:** `go` / `tag-new` / `tag-fix` on the ground, `ink-go` / `ink-new` / `ink-fix` on paper. Chip plus word, never a filled badge.
- **Focus:** `shadow-focus`, a 2px ground gap and a 2px phosphor ring.

## Motion

Optional, and stepped. A figure counts up once from 1× to its value; a wash can fill upward in steps; grey spikes can switch off one after another. `duration-ui` is 120ms with `ease-ui` steps(3). No smooth easing on cells, no looping glow, no parallax. Under `prefers-reduced-motion` every piece renders in its final state.

## Accessibility

- `phosphor` on `surface` is about 16.4:1, `surface-foreground` about 17.6:1, `muted` about 5.4:1. `ink` on `paper` is about 15.9:1, `ink-soft` about 6.7:1. `ink-go` and `ink-fix` are about 4.5:1 and `ink-new` about 5.4:1, so tag words stay at 11px or more and new values are set bold.
- `was-text` on the ground is about 6:1; struck values are still readable.
- Tag colours are always paired with the tag word. Before and after are always paired with the words or the struck style, never colour alone.
- Figures in cells or images carry a text label (`aria-label` or a visible caption). The version number exists as text.

## Don't

- No smooth CSS gradient as light, no blurred neon text, no gaussian glow beyond the one short `shadow-glow` on figures and the mascot.
- No round halftone dots and no cells of mixed sizes inside one piece.
- No scaling a cell image by a fraction: redraw it at the new size.
- No rounded corners, no pills, no white cards on grey, no drop shadows at rest.
- No violet, indigo, cyan neon or rainbow; green is the light, grey is the past.
- No hiding the before value. A figure without its before is a claim, not a result.
- No mono for sentences, no display face for body text.
- No straight cut between the halves, and no flat, untextured loud half.
- No invented numbers. Every figure traces to a measurement.
