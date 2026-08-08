# Mockify

**A local desktop app that turns rough notes into styled, publish-ready mockups you can actually look at before deciding to ship them.**

Mockify scans a folder of content entries — each one a small bundle of YAML metadata plus self-contained HTML (and optionally a PDF and images) — and renders them as polished, blog-style previews. Ideas that would otherwise rot in a notes vault get a "suit mode": you see the finished thing in motion, then decide fast whether it's worth publishing. There's also a built-in creator flow for making new entries and a tracker for marking what you've already posted.

Built with Tauri (Rust + React). Everything runs locally — no accounts, no network, no telemetry.

## Table of Contents

- [What Does This Do](#what-does-this-do)
- [Installation](#installation)
- [Usage](#usage)
- [What Can You Do With This](#what-can-you-do-with-this)
- [Privacy](#privacy)
- [Tech Details](#tech-details)
- [Contributing](#contributing)
- [License](#license)

## What Does This Do

- **Browse a content library** — auto-scans `~/Documents/AOS/Mockify/`, one folder per entry. Add or remove a folder and it appears (or disappears) on the next refresh.
- **Render entries in isolation** — each entry's HTML loads in a sandboxed iframe with its images and assets inlined, so an entry's styling never collides with the app's.
- **Filter and sort fast** — full-text search, filter by category, drag a minimum-score slider, sort by title / score / date, and collapse every category group at once.
- **Track what you've shipped** — mark entries "posted" and filter by posted / not-posted. State is saved locally.
- **Create new entries** — the "+ New Blogpost" wizard scaffolds a folder, lets you paste in generation prompts, drop images, and write the files without leaving the app.
- **Lint before you trust it** — flags empty YAML, missing titles, missing HTML, and image references that point to files that don't exist.
- **Jump to the source** — open an entry's folder in Finder or its PDF in your system viewer with one click.

## Installation

Mockify targets **macOS** right now (the open-in-Finder and open-PDF helpers are macOS-specific).

### Option A — Download a build

1. Download the latest `.dmg` from the [Releases](https://github.com/alman-os/mockify/releases) page.
2. Open it and drag **Mockify** into your Applications folder.
3. On first launch macOS will refuse to open it, because the app isn't notarized. Clear that one of two ways:
   - Right-click `Mockify.app` → **Open** → **Open** in the dialog, or
   - Run `xattr -cr /Applications/Mockify.app` in Terminal, then open it normally.

You only have to do step 3 once.

### Option B — Build from source

You'll need **Rust** (stable), **Node 18+**, **pnpm**, and the Tauri system dependencies. On macOS that means the Xcode Command Line Tools (`xcode-select --install`).

```bash
git clone https://github.com/alman-os/mockify.git
cd mockify
pnpm install
pnpm tauri dev      # run in development
pnpm tauri build    # build a .app / .dmg into src-tauri/target/release/bundle/
```

If `pnpm tauri` isn't found, the CLI is in `devDependencies` — `pnpm install` pulls it in, so run that first.

## Usage

### Quick start

1. Launch Mockify. On first run it creates `~/Documents/AOS/Mockify/` — that's where your content lives.
2. Add content: drop entry folders into that directory, or hit **+ New Blogpost** to scaffold one.
3. In **Preview**, click any card to render it. Use the sidebar to search, filter by category, set a minimum score, and sort.
4. When a piece is ready, open it and toggle **Posted** to keep track of what's gone out.

### Entry format

Each entry is one folder. The folder name is the slug. Inside it:

- `<slug>.yaml` — metadata, and the spine of the entry. An entry with no valid title is skipped.
- `<slug>.html` — the styled content. Self-contained; this is what gets rendered.
- `<slug>.pdf` — optional. Adds a PDF badge and opens in your system viewer.
- image files (`.png` / `.jpg` / `.jpeg` / `.webp` / `.gif`) — referenced by the HTML.

A minimal YAML file looks like this:

```yaml
title: AI Model Vulnerability: The 'Fair Use' Smoking Gun
category: AI Safety
tags: ai, copyright, security, policy
entertainment_score: 0.85
pdf: Y
top_cluster: T01 Fair Use
source_date: 2026-03-24
```

Only `title` is strictly required. `entertainment_score` (0.0–1.0) drives the score bar and the min-score filter, `pdf: Y` enables the PDF badge, and `tags` is a plain comma-separated list. Note the colon inside the title above — the parser splits on the first colon only, so punctuation in titles won't break it.

### Customizing creator prompts

The creator wizard reads its prompts from `prompts.yaml` in your content root. Edit that file to change the prompts it offers; if it's missing, Mockify falls back to a built-in default.

## What Can You Do With This

- **Run a publishing decision board** — line up everything in the pipeline, sort by score, and decide what ships versus what gets cut.
- **Preview AI-generated drafts in context** — if you generate HTML mockups from notes, this is where you see them rendered instead of squinting at raw markup.
- **Keep a personal idea archive** — a browsable, filterable library of finished pieces, grouped by category and tagged.
- **Work through a content backlog** — mark what's posted, filter to what isn't, and chip away at the rest.
- **Skim a large batch quickly** — score bars and category grouping make it easy to flag the good ones across dozens of entries.

## Privacy

Mockify is fully local. It reads and writes a single folder (`~/Documents/AOS/Mockify/`), makes no network requests, and collects no telemetry. Your "posted" state is kept in one `.mockify-state.json` file inside that folder.

## Tech Details

- **Shell:** Tauri 2 — Rust backend, native system webview
- **Frontend:** React 18 + TypeScript, built with Vite; icons from lucide-react
- **Backend:** Rust commands for folder scanning, file I/O, HTML asset-inlining, and linting
- **Content model:** filesystem-only, no database — the library is derived by scanning the content folder on each refresh, so the scanner is stateless and new entries need no extra wiring
- **Storage:** `~/Documents/AOS/Mockify/` (entries plus the state file)

## Contributing

Issues and pull requests are welcome at [github.com/alman-os/mockify](https://github.com/alman-os/mockify). Keep changes focused and run `pnpm tauri dev` to test locally. If you're touching the Rust side, the content scanner is intentionally stateless — it re-reads the folder on every call — so most new functionality should slot in without touching the scan path.

## License

Mockify is released under the **PolyForm Noncommercial License 1.0.0** — free to use, modify, and share for any noncommercial purpose; commercial use requires a separate license. See [LICENSE.md](LICENSE.md) for the full text.
