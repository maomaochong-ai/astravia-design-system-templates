# Brick Stage

A worked example ships alongside this spec as `demo.html`: the home page of Blob Quest, a fictional pixel platformer starring the Vetta blob, followed by the rules, a set of off-style counter-examples, and the same page on a phone.

## Atmosphere

A side-scroller paused on its title card. The first screen is split in two. The left half is the stage: a blue pixel brick wall, one sprite standing on a gold brick floor, coins arcing over its head, and the name set huge like a title card. The right half is the night sky beyond the wall, plain and quiet, where the visitor reads and decides.

The game is in the pictures, the names and the numbers, not in the sentences. Titles, labels and figures speak in bitmap faces. Anything longer than one line is set in a smooth sans so it can be read at a glance. The stage is loud; the reading side is calm.

Fits game and game-adjacent sites, indie studios, playful product and launch pages, community and event pages, achievement, level and streak screens, and release pages that want to feel like a level-up. A poor fit for dense tables, long documents, finance, and anything that needs photography.

## Color roles

Frames take colour from the tokens in `theme.css`.

- `surface` is the night sky, the ground of the reading side. `surface-raised` is a one-step lighter night, for a rare pressed state, never a card.
- `surface-foreground` and `primary` are the paper pixel: titles, body text, the whites of the sprite's eyes. `primary-foreground` is ink, for type on a gold or paper fill.
- `muted` is secondary text on the night sky: sublines, credits. It is not used for small text on the wall.
- `accent` is the sprite's body blue. `blue-light` and `blue-deep` are its lit and shaded sides. Together they are the only blues allowed on the sprite.
- `wall`, `wall-hi`, `wall-lo` and `mortar` paint the brick wall and nothing else. `star` is the odd lone pixel in the sky.
- `gold` is the coin, the floor, the primary button, section labels and marker words. `gold-deep` is the coin's and the floor's shaded side.
- `danger` is the heart and real errors. It is not a decoration colour.
- `ink` outlines the sprite, the coins and the hearts, and is the hard shadow under type that sits on the wall.

Marker words are coloured text, not filled badges: `gold` for the main one (W1, NEW), `blue-light` for the second kind, `primary` and `muted` for the rest.

## Typography

- Game face: `font-game` (Press Start 2P, `@fontsource/press-start-2p`). Uppercase. For the title card, the nav, the pitch line, buttons, section labels, marker words and counters. Sizes are multiples of 4 and of the face's 8px design grid: 12, 16, 24, 32, 64, 80, 96. Never for a sentence.
- Pixel heading face: `font-pixel` (Fusion Pixel 12px Proportional SC, `@fontsource/fusion-pixel-12px-proportional-sc`), for item titles and headings, Chinese and Latin. Set at whole multiples of 12 (24, 36, 48, 60) so the bitmap stays crisp.
- Body: `font-body`, a smooth system sans, 17–18px on a wide screen and 15px on a phone, line-height 1.5. Every sentence uses it.
- The title card on the wall is the largest type on the screen by a wide margin, set in two short lines with `shadow-lg` in `ink`.

## Spacing & layout

- The module is `pixel` (4px). Sprites, bricks, coins and stars are drawn in whole cells and rendered with crisp edges.
- Wide screen: the stage takes the left 40–45%, the reading side the rest. The wall's right edge breaks up into a Bayer dither of `cell-dither` squares over about 140–160px, so the stage fades into the sky without a hard line.
- The gold brick floor runs the full width along the bottom of the first screen. The sprite stands on it, its last outline row touching the floor's top.
- The nav is one row across the top edge: logo sprite and name over the wall, links and the coin button over the sky. Type only, no bar behind it.
- The reading side has no boxes: a short pitch, one sentence of detail, the start button, then content as open lists in two columns, separated by space alone.
- Below the first screen the page stays on the night sky; sections are separated by space, each led by a star and a `gold` label.
- Phone: the stage stacks on top at full width and about 360px tall, the reading side follows in one column, the floor stays at the bottom of the stage.

## Components

- **Sprite:** a pixel-art character on a 32-cell grid, `ink` outline, three blues with a stepped light-to-shade diagonal, solid eyes. Scaled by whole multiples only. One hero sprite per screen.
- **Brick wall:** a 64×32 brick bond on `mortar`, each brick `wall` with a 4px `wall-hi` top and a 4px `wall-lo` bottom, plus one or two speckle pixels per tile.
- **Dither fade:** columns of `cell-dither` squares in `wall` on `surface`, switched on by the 4×4 Bayer matrix with density falling to zero.
- **Gold floor:** two staggered brick rows in `gold` and `gold-deep` with `ink` mortar.
- **Coins:** 8×8 cell sprites. In the scene they arc over the sprite; in a counter they lead a short fact like "48 LEVELS".
- **Nav:** `font-game` 13–14px, links in `primary`, hearts as 7×7 sprites in `danger`, the coin button in `gold`.
- **List item:** a `gold` marker word in a fixed 40px column, a `font-pixel` uppercase title, and one or two sentences in `font-body` under it.
- **Section label:** a small star sprite and a `gold` uppercase label in `font-game` 11–12px.
- **Type on the wall:** always `shadow-sm` or `shadow-md` in `ink`, so it reads over the brick pattern.
- **Button:** `gold` fill, `primary-foreground` text in `font-game`, square, `shadow-md`; pressed drops to `shadow-sm` and moves 2px down-right. A quiet action is `gold` game-face text with a 6px-offset underline.
- **Focus:** `shadow-focus`, a gold ring outside a night gap.

## Motion

Steps, not eases. A pressed button hops one 2px step in `duration-step` with `ease-step`. Coins may bob one cell. Nothing fades, blurs or slides smoothly. Under `prefers-reduced-motion`, coins stand still and the press keeps only the shadow change.

## Don't

- No boxes on the reading side: no dialogue windows, no framed panels, no card around a list item, no rule between sections.
- No bitmap face for sentences, and no bitmap face below 12px for anything longer than a word.
- No scanlines, CRT curvature, glow or chromatic aberration over text.
- No gradients, no blur, no translucency. The wall fades by dither only.
- No filled badge for a marker; the marker is a coloured word.
- No radius above 0, and no smooth vector illustration next to the sprites.
- No small `muted` text on the wall without an `ink` shadow.
- No second sprite competing with the hero; extras are coins, hearts, stars and the floor.
