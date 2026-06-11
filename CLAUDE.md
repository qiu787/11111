# CLAUDE.md

This file gives AI assistants (Claude Code and others) the context needed to work
effectively in this repository.

## What this project is

A single-page, self-contained **digital invitation card (电子请帖)** written in
Chinese. It renders an interactive "flip-open" greeting card celebrating an
eight-year anniversary ("八年之约") and inviting the recipient to play the game
《燕云十六声》together over voice chat.

There is no build system, no framework, and no backend. Each file is a complete,
standalone HTML document with inline CSS and a few lines of inline JavaScript.
Opening it in any modern browser is all that is required to run it.

## Repository layout

```
.
├── 请柬.html          # Top-level version of the card
├── 请柬/
│   └── index.html     # Folder version (intended for static hosting at a path)
└── CLAUDE.md          # This file
```

- **`请柬.html`** and **`请柬/index.html`** are two near-identical copies of the
  same card. They are not generated from a shared source — each is hand-edited.
- The `请柬/index.html` form exists so the card can be served from a directory
  (e.g. GitHub Pages serving `请柬/` resolves to `index.html`).

### Known differences between the two copies

The copies have drifted and contain slightly different wording:

| Element                        | `请柬.html`            | `请柬/index.html`      |
|--------------------------------|------------------------|------------------------|
| Highlighted brand text         | `STEAM`                | `信号混乱`             |
| Invitation line salutation     | `诚邀恁出席…`          | `诚邀铁铁出席…`        |
| Location (地点)                | `黑盒语音`             | `不羡仙`               |

When asked to "update the card," clarify **which copy** is the source of truth,
or update both to keep them in sync. They are easy to let drift apart.

## Architecture of a single card

Everything lives in one HTML file with this structure:

1. **`<head>`** — metadata, Google Fonts (`Ma Shan Zheng`, `Noto Serif SC`,
   `Zhi Mang Xing`), and a large inline `<style>` block.
2. **CSS custom properties** in `:root` define the palette
   (`--card-red` 胭脂红, `--card-paper` 暖灰纸, `--gold`, `--text-dark`).
   Change colors here, not at the usage sites.
3. **`.noise-overlay`** — a fixed full-screen SVG noise texture (data URI) for a
   paper-grain feel.
4. **`.card-container`** — the 3D flip stage (`perspective` on `body`,
   `transform-style: preserve-3d`). Clicking it toggles the `.open` class.
   - **`.cover-page`** — the red cover (囍 seal, vertical "请帖" title, the
     "在一起八年啦！" side text, "TAP TO OPEN" hint). It rotates open via
     `rotateY(-140deg)` when `.open` is set.
   - **`.inside-page`** — the paper interior: double-line frame, corner
     decorations, the main message, a dashed "ticket" info block (时间/地点),
     and a rotated stamp ("八年之约").
5. **Inline `<script>`** — one `flipCard()` function that toggles `.open` and
   calls `navigator.vibrate(15)` for haptic feedback on supported devices.

The design is **mobile-first and portrait-oriented**: sizing uses viewport units
(`vw`, `vh`, `dvh`) and `clamp()` throughout, and the viewport meta tag disables
user scaling. Verify changes at a phone-sized viewport, not just desktop.

## How to run / preview

No tooling is required.

```bash
# Easiest: open directly in a browser
xdg-open 请柬.html        # Linux
open 请柬.html            # macOS

# Or serve locally (useful to test the 请柬/ folder form at a path)
python3 -m http.server 8000
# then visit http://localhost:8000/请柬.html
#          or http://localhost:8000/请柬/
```

There is no test suite, linter, or build step. "Testing" means opening the file
in a browser and confirming the card flips and renders correctly.

## Conventions

- **Language:** All user-facing copy is Simplified Chinese (`lang="zh-CN"`,
  `charset="UTF-8"`). Filenames are Chinese (`请柬`). Preserve the tone — it is
  warm, playful, and personal, not formal.
- **Self-contained:** Keep each file standalone. The only external dependency is
  Google Fonts over the network. Do not introduce build tools, bundlers, npm
  dependencies, or split CSS/JS into separate files unless explicitly asked.
- **Styling lives inline** in the `<style>` block; prefer editing existing CSS
  classes and the `:root` variables over adding new stylesheets.
- **Class naming** is a mix of English (`.card-container`, `.ticket-info`) and
  occasional Chinese (`.信号混乱-text`). Note: `请柬.html` references a class
  `信号混乱-text` that has no matching CSS rule (the styled rule is `.steam-text`),
  so that span currently renders unstyled — worth fixing if you touch that area.

## Git workflow

- Default branch: `main`.
- Commit history is minimal ("Add files via upload") — files were uploaded
  through the GitHub web UI rather than committed locally.
- Make focused commits with clear, descriptive messages. When editing the card,
  state which copy (`请柬.html`, `请柬/index.html`, or both) the commit changes.
- Do not open a pull request unless explicitly asked.

## Common tasks

- **Change the event details** (date/time/location): edit the `.ticket-info`
  block — the `时间` and `地点` `info-row`s near the bottom of the inside page.
- **Change the headline message:** edit `.main-message` and `.content-block`.
- **Recolor the card:** edit the variables in `:root`.
- **Keep both copies consistent:** apply the same edit to `请柬.html` and
  `请柬/index.html`, or reconcile the differences listed above first.
