# Design brief — v6 "polish + special days" (2026-12-19)

Owner: Nirsh (for Shady). Single-file PWA, `index.html` (inline CSS + one ES5 IIFE script), `sw.js`.
Read skill `every-second-of-us-clock` first — its editing procedure and pitfalls are binding
(python patch scripts, `node --check`, id-existence check, `ALL_KEYS`, init-order guards, CACHE bump).

## Direction (5 lines)
1. Same app, same soul: dark aurora gradient, era palette system, handwritten quote font, the
   stacked unit card, lowercase intimate voice. Nobody should feel "they replaced it".
2. Refine, don't restyle: spacing on a golden-ratio rhythm, calmer chrome, sharper numerals,
   fewer competing accents. The clock numbers are the hero on a normal day.
3. Motion is quiet and physical: one curve `cubic-bezier(.22,1,.36,1)`, controls 120–180ms,
   entrances 300–500ms, `prefers-reduced-motion` honoured everywhere, transform/opacity only.
4. Special days (any calendar day holding a monthiversary, anniversary, birthday, a 100-day /
   round-number milestone, or any milestone with a note in milestone-notes.json) must be
   unmistakable within one second of opening the app — the whole screen changes mood.
5. Two quiet colours + one loud colour (the era `--accent`); the loud colour marks the key figure only.

## Pass A — overhaul (keep the look)
Apply skills in order: `unslop` (audit with its signs list, then 9 passes), `impeccable`,
`emil-design-eng`, `make-interfaces-feel-better`, then `review-animations` on your own motion.
House rules (`uiux-stack`): golden-ratio spacing/type (see uiux-stack references/golden-ratio.md),
sentence/lowercase copy, NO tracked uppercase eyebrows (the unit labels YEARS/MONTHS… and the
"WHILE YOU WERE AWAY" kicker become lowercase, small, muted), hover = colour/surface only, no card
lifts, no `transition: all`, no hue-to-hue gradients in chrome, no weights ≥700 (use 600 max;
numerals may use tabular-nums + a lighter weight at larger size), touch targets ≥44px.
Known defects to fix:
- milliseconds value wraps onto two lines at 390px (`15,803,651,0 / 07`) — must never wrap;
  scale with `clamp()` / tabular-nums / fit-to-width.
- the "while you were away" note card overlaps and hides the quote — it must sit in flow or as
  a dismissible sheet/toast that never covers content; enter/exit animated.
- top bar: monthiversary line + three icon buttons crowd at 390px.
- focus-visible rings, ::selection, scrollbar, theme-color meta per era/theme (impeccable floor).
Add tasteful micro-motion: number ticks (subtle, not every ms re-animating), sheet/drawer
spring-ish entrance, staggered milestone list reveal, button press feedback (scale .97 on :active).
Light theme and After Dark must still work and look intentional.

## Pass B — special-day mode (the headline feature)
Mechanism:
- `specialToday()` → the most important milestone(s) whose crossing falls on today's local date
  (00:00–23:59), plus birthdays from `BIRTHDAYS` and anything with a note. Priority:
  anniversary/year > birthday > monthiversary > 100-day/round series > other noted milestones.
  After Dark–only milestones only count when `isAD()`.
- Sets `body[data-special="1"]` and `data-special-kind="month|year|birthday|count|note"`.
  Guard against init order (MILESTONES may not exist yet when early code runs).
- Hidden test hook: URL `?special=month|year|birthday|count` forces the mode (no storage writes).
What changes on a special day (all scoped under `body[data-special="1"]`):
- Hero banner replaces the small top line: big handwritten "today is six months" (title from the
  milestone, lowercase) + a live status line: before the exact moment "in 3h 12m · at 23:46",
  within the final minute a seconds countdown, at the moment a celebration (reuse
  `celebrateMilestone` path — don't double-fire), after it "it happened at 23:46 ♥".
- Whole-screen mood shift: aurora goes warmer/brighter toward the milestone's era look, a slow
  ambient field of the milestone's heart glyph drifting upward (canvas or CSS, ≤40 particles,
  paused when tab hidden, off under reduced-motion), a soft gold-foil/animated hairline border
  on the clock card, the relevant unit row (months on a monthiversary, days on a count day,
  years on an anniversary) gets the loud accent + a gentle glow pulse.
- First open on a special day: a one-time full-screen intro (2–3s, tap to skip) — "today's a
  special one" → milestone title → fades into the app. Gate: `sn_sd_seen_<yyyy-mm-dd>`; add a
  matching prefix clear to the settings reset (ALL_KEYS covers fixed keys — handle the prefix).
- `document.title` and `<meta name=theme-color>` reflect the day.
- The milestone note (milestone-notes.json) for today's milestone is reachable from the banner.
- On normal days, a quiet line under the clock: "next special day · seven months · jan 19".
Birthdays: Shady Jun 17, Nirsh Jun 20 already in `BIRTHDAYS`; reuse their copy.

## Ship
- Bump `sw.js` CACHE to `sn-clock-v8` in the same commit.
- Verify (browser, served over `python3 -m http.server` from a scratch copy; `cdp('Page.bringToFront')`):
  390×844 and 1440×900, dark + light, normal day (`?special=` absent on a non-special date: fake by
  temporarily overriding Date in a scratch copy only) and each `?special=` kind; no console errors;
  milestone list count unchanged vs. before; After Dark toggle still works.
- Grep-verify: no `transition: all`, no `text-transform: uppercase`, no `font-weight: 7|8|900`,
  no `backdrop-filter` added.
- Commit message: `v6: design polish + special-day mode`.
