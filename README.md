# The Haunting of Witchlight: the website

The public page for **The Haunting of Witchlight**, a haunted-house party game
for one TV and everyone's phones, where one of the players is secretly the
traitor.

Live at https://benjaminwhiting.github.io/haunting-of-witchlight-site/

This repository holds only the website: one HTML page, one stylesheet, the
game's pixel font and some pictures. The game itself is developed in a
separate, private repository.

## Editing

There is no build step. Open `index.html` in a browser to preview, and push to
`main` to publish: GitHub Pages serves the repository root.

| Path | What it is |
| --- | --- |
| `index.html` | The page, with a few lines of script at the bottom that fade each part in as it scrolls into view (without the script, or when the visitor asks for reduced motion, everything simply shows) |
| `style.css` | The look, taken from the game's own colours, wallpaper and panel frames |
| `fonts/witchlight.ttf` | The game's pixel title font. It has no space character, so spaces come from the serif after it |
| `img/` | Art from the game (key art, place pictures, explorer portraits, haunt pictures) and screenshots taken from a real game played with bots |
| `img/card.png` | The picture shown when the page is shared (1200 x 630) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

The pixel art is small on purpose: `image-rendering: pixelated` scales it up
crisply in the browser, so keep the original sizes rather than enlarging the
files.

## Rights

© 2026, all rights reserved. The art, the font and the screenshots come from
the game.
