# Changelog

All notable changes to **Lead Time Calendar** are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

**Versioning:** this project is pre-1.0 (`0.x`) while the dataset — especially
future-year (2027–2028) dates — is still being verified against official sources.
Minor bumps (`0.1 → 0.2`) mark feature milestones; patch bumps (`0.6.0 → 0.6.1`)
mark data corrections and small fixes. **`1.0.0`** lands when the tentpole dates are
confirmed and the schema is considered stable.

---

## [0.8.0] — 2026-07-04 — "Etsy & handmade"

Better coverage for Etsy sellers, solopreneurs, and the handmade/digital gift market.

### Added
- **8 new gifting moments** that this audience builds launches around:
  Galentine's Day, Teacher Appreciation Week, Graduation Season,
  Wedding Season, Engagement Season, Christmas in July, National Boss's Day,
  and **Small Business Saturday** (the shop-small tentpole, previously missing) —
  each with dates for 2026–2028, why-it-matters copy, and sources.
- **New "Etsy, printables & digital" niche** in onboarding (short, no-inventory
  runway), alongside a shared "Etsy & handmade sellers" audience that also feeds
  the Handmade and Gifts niches.
- **"Don't show this again" checkbox** on the intro screen.

### Changed
- The intro explainer now **keeps appearing on each visit until you either
  personalize or tick "Don't show this again"** — instead of vanishing after one
  dismissal.
- **20 existing gifting tentpoles** (Valentine's, Mother's/Father's Day, the
  winter holidays, Black Friday/Cyber Monday, Grandparents & Friendship days,
  pet days, etc.) retagged so they surface for handmade and digital sellers.
- **Administrative Professionals Week** re-framed from a health observance to the
  gifting occasion it actually is for sellers.
- Since lead times are computed from your product type, every new moment serves
  **both** digital (short runway) and handmade (make-time runway) sellers.

## [0.7.2] — 2026-07-01 — "Mobile"

### Fixed
- **Real mobile layout.** The header used to pack the logo, all five view tabs,
  three year tabs, the business chip, and search into one non-wrapping row — far
  wider than a phone screen — so controls were clipped off the edge and the app
  felt broken. Now:
  - View navigation moves to a **fixed bottom tab bar** (with icons) on phones.
  - The header collapses to **two compact rows** (brand + chip + filter icon,
    then year + search).
  - The detail drawer goes full-width; the filter sidebar, bulk-action bar, and
    toasts all sit correctly above the new bottom nav.
  - No more horizontal scrolling or off-screen controls at 360–767px widths.

## [0.7.1] — 2026-07-01 — "Guided start"

### Changed
- **Onboarding is now a two-step flow.** First open shows a plain-language
  overview — what the calendar is, why lead time matters ("the value isn't the
  date, it's the deadline before the date"), and the three steps to use it —
  *before* asking any questions. "Personalize it" advances to the niche/ship
  questions; "Just browse" opens the default view. Re-opening from the header
  chip goes straight to the questions.
- Removed the "future dates may be approximate" line from the personalize
  screen, matching the honesty rule (dates are firm unless marked ≈ estimated).

## [0.7.0] — 2026-07-01 — "Bulk planning"

Plan many moments at once, and a leaner detail drawer.

### Added
- **Multi-select** on every For You and Trade Shows card — a checkbox to pick
  several moments at once, with a floating action bar to **add the whole
  selection to your plan** or **download a single `.ics`** for it.
- **Select all** per group (Happening now / Start now / Start this month / On deck)
  and for the entire Trade Shows list — so you can plan or export most of a list
  in one action instead of one card at a time.

### Removed
- **Campaign starter** section from the detail drawer (subject/hook and offer
  templates). The suggestions repeated across entries and didn't earn their place.

## [0.6.0] — 2026-06-30 — "Lead Time Calendar"

Naming, date honesty, and the open-source repo.

### Added
- **Confirmed vs. estimated date badge** on every entry (✓ Date confirmed /
  ≈ Estimated, confirm on the official site) so no date pretends to be precise.
- `VERIFY-DATES-PROMPT.md` — a delegation prompt to have an AI verify trade-show
  dates against official sources, in batches.
- In-depth, repo-ready `README.md` (table of contents, deploy, agent usage, roadmap).

### Changed
- Renamed the project to **Lead Time Calendar** (domain: leadtimecalendar.com).
- Verified and corrected **CES**, **NRF Big Show**, and **NRA Show** dates from their
  official sites (2026–2028 where published).
- Finalized the repo: MIT license © Firelands AI; removed the internal
  `COMPARISON-REPORT.md`.

### Fixed
- Trade Shows view was listing already-past shows with negative day counts; it now
  shows only upcoming/live, matching For You.

## [0.5.0] — Trade shows & sports

### Added
- **Trade Shows**: a `Tradeshow` category with an exhibitor timeline
  (book booth 210d → plan 120d → build/ship 75d → outreach 35d → final 10d), a
  dedicated above-the-fold tab with region + industry filters, and a drawer showing
  city/venue plus official + exhibitor links.
- **Poker & disc golf** events, filed under **Sports** with a lighter attendee
  timeline (register 60d → travel 30d → prep 10d), kept in their own data file.
- `data/tradeshows.json` (~120 curated US shows) and `data/personal-events.json`.
- Trade-show contract added to all four agent skills.

## [0.4.0] — Trust & scaffolding

### Added
- **Prevalent date disclaimer** bar (stronger wording for 2027–2028).
- Smooth onboarding exit (cancel with ✕ / "switch to default view", Escape).
- GitHub scaffolding: `LICENSE` (MIT), `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`,
  `CHANGELOG.md`, `.gitignore`.

### Changed
- Reference search link switched to DuckDuckGo (Google blocks sandboxed new-tab opens).
- Softened future-date wording to "may be approximate."

## [0.3.0] — UX pass

### Added
- Card status clarity — Happening now / Start now / Behind, with accents.
- Multi-select niches ("select all that apply").
- Grid: clickable days open a day list, a Today banner, and a "runs all month" banner.
- Editable campaign starter (tap any line) with a reset.

## [0.2.0] — Personalized rebuild

### Added
- **For You** ranking by when-to-start; **My Plan** with checkable milestones and a
  "due this week" nudge.
- **Flexible lead engine** with an extra long-lead source/stock-up step (105–150d) for
  high-value gift dates.
- Business onboarding (niche + how you ship), `.ics` export + a removal file, and an
  AI-style campaign starter. Rebuilt as a single standalone file.

## [0.1.0] — First light

### Added
- Initial standalone calendar: ~580 marketing moments per year for 2026–2028, with
  agenda, month-grid, search, and a detail drawer. Deploy-safe single file
  (fixed the original Netlify break).
- Agent skills for Claude, Gemini, OpenAI, and Hermes.
