# Changelog

## 0.3.1 (2026-12-02)
- Votes: a copy counts as a small vote, ♥ as a big one; lists show the most loved first and a 🔥 Trending view (Cloudflare Worker + D1 in `worker/`). The CLI comes out ranked too.
- Categories in a second sidebar next to the main one, on every page that has categories.
- The CLI page is a full developer documentation.
- SEO: content pre-rendered in the HTML, a text per page, 34 collection pages (heart symbols, cute kaomoji, birthday emoji combos…), breadcrumbs, structured data (WebApplication, BreadcrumbList, FAQ), share image, sitemap dates, 404 page.
- Sidebar groups fold, only the current one is open.
- Libraries (symbols, kaomoji, combos, one-liners, ASCII, dividers): a search box, and one flat grid of every item when no category is picked, categories in a second column (a menu on mobile).

## 0.3.0 (2026-12-01)
- New name: CopyFonts (CLI command `copyfonts`, npm package `copyfonts-cli`).
- The library moves to plain-text files in `data/`, checked by `npm run check-data`.
- 88 text styles (was 50): world scripts, overline, dotted, rings, X marks, brackets, boxed letters, mocking case, leet, clap, Morse, binary, Wingdings and new decorated styles.
- Library: 5,658 symbols in 53 groups, 1,256 kaomoji in 56 moods, 983 emoji combos, 207 ASCII drawings, 554 one-line arts, 369 dividers, 243 frames, 82 emoji pixel drawings (unique items).
- New tools: Morse, binary and Wingdings translators (both ways), big ASCII text in 8 looks, nickname generator, lenny face builder, invisible characters.
- CLI: `nick`, `big`, `morse`, `binary`, `wingdings`, `lenny`, `blank`, `search`, `-r` random item, `-n` count, `-d` decode.

## 0.2.0
- Symbols & art: emoji combos, emoji letters, emoji pixel art, ASCII art, one-line art, dividers, frames and boxes.

## 0.1.0
- First version: 50 text styles, platform previews, CLI.
