# AFAQ Style — Full Specification v1

AFAQ Style is the unified interface style for all AFAQ software. It was distilled on 2026-12-31 from 9 open-source UI libraries and fitted to AFAQ's existing identity. Apply it exactly; do not improvise a different look.

## Identity

- Dark navy background: `#071528` (app), page backdrop `#04101F`.
- Header: horizontal gradient teal → blue (`#0B7285` → `#123A6D`).
- Primary action color: teal `#0EA5A4`. Primary blue: `#2563EB`. Session/open gradient: `#0891B2` → `#2563EB`.
- Text: `#EEF4FB` primary, muted at ~80% opacity.
- RTL Arabic first; English labels stay LTR inside their own elements. Font: the platform's native UI font (Segoe UI on Windows).

## Motion (from Motion + Bézier Easing)

- Single easing curve for the whole app: `cubic-bezier(0.22, 1, 0.36, 1)`.
- Duration: 250–350ms for every transition. No exceptions, no per-component improvisation.
- Cards lift `translateY(-4px)` with a soft shadow on hover.
- Dialogs open with a subtle scale (0.94 → 1) + fade + 8px rise.
- Success toasts slide in from the top and dismiss themselves.
- Motion must explain something (a value changed, a window opened, a save succeeded). Decorative or looping motion is removed.

## Numbers (from NumberFlow)

- Animated digit transitions for statistics, monthly totals, currency approximations, and license day counters.
- Numbers animate **only when the value actually changes** — never on a loop, never for decoration.

## Tabs, dialogs, toasts (from Animate UI)

- Filter tabs: rectangular buttons (8px radius) in a muted strip; the active tab is filled `#2563EB`.
- All dialogs and toasts follow the single motion rule above.

## Glass (from Liquid Glass React)

- Light glass (`backdrop-filter: blur(8px)`, white at 6% opacity, 1px border at 9% white) **only** on the statistics strip.
- Forbidden on cards, dialogs, and buttons.

## Urgency highlight (from Magic UI)

- One animated shine border (amber gradient `#D97706` → `#F59E0B`, ~2.8s sweep) on **at most one** card per screen: the single most urgent item (e.g. the account that needs messaging today).
- Gradient text (React Bits) only on selected main headings, never on body text.

## Badges — hard rule

- Status/day badges ("متبقي يومان", "متبقي 26 يوماً", "منتهية منذ 3 أيام") are **full-width rectangular bars inside the card**, radius 6px.
- Pill-shaped or circular badges are **forbidden**.
- Badge colors: OK = bg `#064E3B`, text `#6EE7B7` · Warning = bg `#713F12`, text `#FDE68A` · Expired = bg `#4C0519`, text `#FDA4AF`.

## No drag & drop — hard rule

- **No drag handles. No manual drag-and-drop reordering of cards or lists. Ever.**
- Sorting is automatic only (alphabetical, by date, or by status), matching the app's existing sort options. (dnd kit was evaluated and deliberately rejected by the owner.)

## Layout (reference: AFAQ Starlink Manager main window)

- Header: app logo + name on the right (RTL start), then primary "add" button, menus (Operations / About), license day counter, notifications, settings.
- Warning strip (amber, full width) directly under the header when a system warning exists.
- Statistics strip: 4 glass cells (totals, active, expiring soon, expired).
- Search field + country filter + sort select + view toggle (cards/list) + data menu.
- Filter row: All / Active / Expiring soon / Needs messaging / Expired + groups selector on the opposite side.
- Cards grid: 2 columns on desktop. Card content order: title, email, phone, country, plan price with USD approximation, payment date, full-width status badge bar, session note, gradient "Open session" button, then paired action buttons (primary action green `#065F46`, secondary muted).
- Footer: one muted line about local data storage.

## Forbidden list

- Pill/circular badges · drag handles and manual reordering · marquee/ticker strips · looping decorative animations · glass on cards or dialogs · more than one shine-border element per screen · changing the AFAQ navy/teal identity colors · any component that measurably slows startup or card rendering.

## Source libraries (credit)

Affect UI · NumberFlow · Magic UI · Liquid Glass React · dnd kit (evaluated, rejected) · Bézier Easing · Motion · React Bits · Animate UI — all on GitHub, see the AFAQ Style repo README discussion and the owner's copies for links.
