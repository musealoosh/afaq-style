# AFAQ Style

AFAQ's unified UI style for all AFAQ apps (Windows desktop and web), distilled from the best parts of 9 open-source UI libraries (Motion, NumberFlow, Animate UI, Magic UI, Liquid Glass React, React Bits, Bézier Easing, Affect UI, dnd kit) and tuned to AFAQ's existing dark identity.

Reference implementation preview: **AFAQ Starlink Manager** main window (dark navy, teal/blue gradient header, account cards with rectangular status badges).

## Files

- `AFAQ-STYLE.md` — the full style specification: colors, motion, components, and hard rules. **This is the file an AI or developer must follow.**
- `PROMPT.md` — a ready-to-paste prompt: give it (with this repo link) to any AI and it will apply AFAQ Style to your program.

## Hard rules (summary)

1. One easing curve everywhere: `cubic-bezier(0.22, 1, 0.36, 1)`, duration 250–350ms.
2. Card/window corner radius 12–14px.
3. Status/day badges are **rectangular bars** (6px radius) — pill/circular badges are forbidden.
4. **No drag handles, no manual drag-and-drop reordering** — sorting is automatic only (alphabetical / by date).
5. Numbers animate (NumberFlow-style) only when their value actually changes.
6. Glass effect only on the stats strip. Animated shine border only on the single most urgent card.
7. No marquee tickers, no decorative looping animations.
8. Performance first: anything that slows the app down is removed, however pretty it is.

Full details in `AFAQ-STYLE.md`.
