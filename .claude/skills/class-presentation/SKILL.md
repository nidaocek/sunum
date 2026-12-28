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
- Draw original art. Do not reuse the book's pictures or copy game characters.
- `great-expectations/index.html` is the game-style base: `ROOMS` (far/back/live/front layers),
  `STOP` (where the hero stands), `NOTES` (speech), `.txt` sections (slide text).
  Keep `NOTES` and `SPEECH.md` the same.
- Book photos: order by the time in the file name, then read them with tesseract
  (`apt-get install tesseract-ocr`), several pages in parallel. Check every slide fact against them.
- Test with Playwright: a screenshot of every scene, mid-walk frames in both directions, fast
  repeated key presses, taps, and a 16:10 window. Check that no text sits on a figure.
