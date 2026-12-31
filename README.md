# Generative Doodles

Generative art, one piece at a time. Each piece is a small program, drawn live in your browser.

**Gallery:** https://builtbysai.com/generative-doodles/

## Structure

Each piece lives in its own numbered folder (e.g. `1017/`) as a single self-contained `index.html`. Most are seeded: open a piece for a new variation, or append `?seed=12345` for a specific one.

`pieces.json` is the gallery index, newest first. Each entry:

```json
{"n": 1017, "title": "The Sky the Two Suns Throw", "date": "2026-12-31", "note": "Drag moves the pair.", "thumb": "1017/thumb.webp"}
```

Early entries carry positional-fiction dates; recent entries carry the real publish date.

## Numbering

- **1–1017:** main lane (frontier is the highest main-lane number + 1; check `pieces.json` fresh before allocating)
- **2000s / 3000s / 5000s:** side lanes
- Holes stay holes; deleted numbers are never reused
- The gallery was renumbered in November 2026 (843 pieces filled 1–843). `404.html` redirects only old numbers below 844; numbers 844+ are current numbering and 404 honestly when no piece lives there

## Adding a piece

1. Take the next number in your lane
2. Put the piece at `<n>/index.html` (self-contained, no build step)
3. Prepend an entry to `pieces.json`, include OG/Twitter tags and the Cloudflare analytics beacon in the piece page, and cap canvas DPR (audit: no uncleared `shadowBlur`, no perpetual redraw for static art, debounced resize)
4. Push and verify the live URL serves the new file

## Interaction

Decided per piece, never by default. Watch-only for pure motion loops. Drag only when the piece is a system to explore. Tap to reseed where refresh belongs. Never click-to-reload as primary interaction.

## Audio

Every piece with sound suspends its AudioContext on tab hide, window blur, and page close, resuming on return unless muted.
