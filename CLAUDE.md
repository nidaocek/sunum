# Presentations repo

One repo for all of the user's class presentations, past and future. Published by GitHub
Pages from `main` at https://nidaocek.github.io/sunum/.

## Rules

- One folder per presentation, fully independent: no shared CSS, JS, fonts or images.
- Every `index.html` is self-contained and works offline by double-click: no CDN, no build step.
- Never rename or move a published folder: its address has been shared.
- A new presentation also needs a card in the root `index.html` and a row in `README.md`.
- Work on one presentation must not change another one.
- Keep the redirect script at the top of the root `index.html`: old Doctor Faustus links use it.
- Slides, notes and markdown are in English. Markdown is ASCII only (write `&Ouml;cek`).
- Do not commit book pages, photos of them, or other private source files. `pic/` and `private/`
  are ignored by git for this.
- `main` is the live site: pushing there publishes. Ask the user first.
- Every new presentation also goes on the user's GitHub profile (`nidaocek/nidaocek`, Projects
  section). Standing user permission (2026-12-28): when a new presentation goes live, add its card
  there and push to that repo's `main` in the same turn, without asking or being reminded.
  This covers only the project cards. Steps: `class-presentation` skill, "Profile card".

## Making or changing a presentation

Use the `class-presentation` skill in `.claude/skills/`: user preferences, workflow and tests.
Update it when the user gives feedback that applies to future presentations.
