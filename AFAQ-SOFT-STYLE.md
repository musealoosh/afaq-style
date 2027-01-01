# AFAQ Soft Style — Specification v1

Adopted by Ali on 2027-01-01 as a registered variant in the AFAQ style library.
It is an AFAQ adaptation of the "Soft Calendar" neumorphic template (uberdesigner.ai/t/soft-calendar-week-puck, studied 2027-01-01): the soft moulded-surface logic is kept, the light pastel execution is NOT — Ali approved the modified dark version (Example 2), not the original light one (Example 1).

Reference example (concept render, fake data): AFAQ Starlink Manager main window in AFAQ Soft Style — dark navy moulded surface, inset statistics and search, raised account cards, orange add button, saturated rectangular status badges.

## Relationship to AFAQ Style

- AFAQ Soft Style is a **variant** of AFAQ Style, not a replacement. AFAQ Style stays the default.
- All AFAQ Style hard rules still apply (single easing `cubic-bezier(0.22, 1, 0.36, 1)` at 250–350ms, numbers animate only on change, no marquee/looping decoration, performance first) — except where this spec explicitly overrides: surface treatment (neumorphic instead of flat/glass) and card radius (24px instead of 12–14px).

## Surface — dark neumorphism

- ONE deep navy surface everywhere: background and cards share `#0D1B2E`. Everything looks moulded out of that single surface.
- Dual soft shadows, dark-adapted: a subtle lighter top-left edge light (`#1E3A5F` tint) and a deep black bottom-right shadow. No hard borders.
- Pressed-IN (inset, inner shadow): statistics cells, search field, filter track, status bars' wells.
- RAISED (soft outer shadow): account cards, primary buttons, the sliding puck.
- Card/window corner radius: **24px** in this variant.

## Signature elements (from the source template, kept)

- A week-track style rail under the filter chips, with a **raised circular sliding puck** marking the active filter; the puck slides with the standard AFAQ easing when the filter changes.
- Tiny event dots (orange) above the most urgent card only.
- One single accent color: **orange** — reserved for the primary "add" button and the urgent dots. Nothing else is orange.

## Contrast fixes (Ali's approved modifications over the original)

- Text is near-white `#EDF3FA` and crisp everywhere — the original's soft grey text is forbidden.
- Status/day badges are **fully saturated** (strong green `#10B981`-family fill for remaining-days, strong rose-red for expired, strong amber for expiring) — pastel/washed badge colors are forbidden.
- Badges remain **full-width rectangular bars inside the card, radius 6px** — pill/circular badges stay forbidden (the puck is a slider control, not a badge).
- A thin AFAQ teal-to-blue gradient line under the header keeps the AFAQ identity inside the soft surface.

## Still forbidden

- The original light pastel theme (`#E6EBF2` surface) — evaluated and rejected for AFAQ work apps (low contrast, washed statuses, breaks AFAQ's dark identity).
- Drag handles and manual reordering (as in AFAQ Style).
- More than one orange element group per screen; orange body text; orange cards.
- Neumorphic treatment on tiny dense controls where the soft shadow would blur meaning (small icon buttons keep AFAQ Style flat treatment).

## Where it may be used

- Any AFAQ app (Starlink Manager, Daftari, AFAQ Phone Manager, AFAQ Razer) when Ali chooses the Soft variant for that app or screen. Adoption of this spec registers the style in the library; it does not by itself restyle any shipped app.
