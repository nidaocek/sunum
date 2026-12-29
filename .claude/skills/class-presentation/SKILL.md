---
name: class-presentation
description: Make or change a class presentation in this repository (one folder per deck). Use when asked for a new book or topic presentation, or to edit faustus/ or great-expectations/.
---

# Class presentations in this repo

- One folder per deck: `<name>/index.html` (self-contained, offline), `README.md`, `SPEECH.md`.
  Add a card to the root `index.html` and a row to the root `README.md`.
- Audience: B2 English class, shown on a Smart Board. Deck text in simple English.
- User preferences: about 5 minutes, 6 slides (7 at most), mostly pictures, few and very large
  words (body 56 units, labels 44+ on a 1600 x 900 stage), main lines of the story only.
- Headings in a red that fits the theme. No permanent name labels: names appear only when a
  character is pointed at or tapped (blurred, dark scene + large figure + name as in the book +
  one short description). Only in the scene where the character is new.
- Sizes must make sense: children small, adults bigger, but nobody absurdly big. Show age changes.
- Follow the book's looks and events. A little humour is welcome on the last "thank you" slide.
- Always horizontal (16:9), also on an upright phone or tablet (turn the stage 90 degrees).
- Smart Board use: swipe to change the scene (the user does not want arrow buttons), "Full screen" button on the title,
  large touch areas, everything works without keyboard or hover, taps on empty places do nothing,
  no long-press menu, and a light mode when frames are slow.
- Draw original art. Do not reuse the book's pictures or copy game characters.
- `great-expectations/index.html` is the game-style base: `ROOMS` (far/back/live/front layers),
  `STOP` / `SIZE` / `WEAR` (the hero in each scene), `WHO` (character cards), `NOTES` (speech), `.txt` sections (slide text).
  Keep `NOTES` and `SPEECH.md` the same.
- Book photos: order by the time in the file name, then read them with tesseract
  (`apt-get install tesseract-ocr`), several pages in parallel. Check every slide fact against them.
- Test with Playwright: a screenshot of every scene, mid-walk frames in both directions, fast
  repeated key presses, taps, and a 16:10 window. Check that no text sits on a figure.

## Profile card (part of publishing every new presentation)

The user will not remember this step, so a new presentation is not finished without it.
Do it right after the presentation is live. No need to ask: see the standing permission in CLAUDE.md.

1. Attach `nidaocek/nidaocek` with `add_repo` (access `push`) and clone it. If it cannot be
   reached, tell the user that the profile card is still missing.
2. Copy `assets/project-great-expectations.svg` to `assets/project-<name>.svg`. Keep the size
   (700 x 140), gold frame, text positions and "VIEW LIVE". Change the title, the one-line
   description, the background colours and the small animated picture on the left (x 30-105).
3. In `README.md`, under Projects, add the linked card above the "Repository" line. Link to
   `https://nidaocek.github.io/sunum/<name>/`, width 700, with alt text.
4. Check: the live link answers 200, and a screenshot shows the card next to the older ones.
5. Push to `main` and tell the user in one line. If an existing card's picture changes later,
   give the file a new name, because GitHub caches images.
