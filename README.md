# Lead Time Calendar

![Version: 0.8](https://img.shields.io/badge/version-0.8-6f42c1.svg) ![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg) ![Dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen.svg) ![Build: none](https://img.shields.io/badge/build-none-brightgreen.svg) ![Data: 2026–2028](https://img.shields.io/badge/data-2026--2028-orange.svg)

**Most marketing calendars tell you when things happen. This one tells you when you need to have already started.**

If you've ever realized Valentine's Day is two weeks out and your shop isn't ready — this is the tool you needed. Every holiday, cultural moment, observance, trade show, and event comes with its **lead-up plan already calculated**. You don't just see the date. You see the dates *before* it that decide whether your campaign, product drop, or booth actually lands.

> The value isn't the date. It's the deadline before the date.

It ships two ways: a **single-file web app** anyone can open, and an **agent-ready dataset** you can hand to an AI assistant.

---

## Table of contents

- [Quick start](#quick-start)
- [What it does](#what-it-does)
- [The lead-time model](#the-lead-time-model)
- [What's in the data](#whats-in-the-data)
- [Repository layout](#repository-layout)
- [Deploy it](#deploy-it)
- [Use it with an AI agent](#use-it-with-an-ai-agent)
- [Date accuracy & the honesty rule](#date-accuracy--the-honesty-rule)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Quick start

- **Just use it:** open `index.html` in any browser. No install, no build, no account.
- **Host it:** drop `index.html` on Netlify, GitHub Pages, or any static host / FTP folder. It serves at the site root as a single file.
- **Feed an AI:** attach `data/calendar-data.json` (and `data/tradeshows.json`) to a Claude Project, Custom GPT, or Gemini Gem using the instructions in [`skills/`](skills/).

Your profile, saved plan, and progress live in your own browser (localStorage). Nothing is uploaded; there is no backend.

---

## What it does

The app personalizes the whole calendar to your business, flexes the timing to how you actually work, builds a checkable plan, and exports it to your real calendar.

- **For You** — every moment ranked by *when you need to start*, not just when it happens. Grouped into **Happening now / Start now / Start this month / On deck**.
- **Personalize** — pick one or more niches and how you ship (physical, handmade, digital, service). The calendar re-ranks for you and adjusts every lead time. One click returns to the default view.
- **Trade Shows** — a dedicated view of ~120 US trade shows planned from the **exhibitor's** point of view (book booth → logistics → outreach → on-site), filterable by region and industry. The hidden-gem shows where buyers actually write orders — the ones people find out about too late.
- **My Plan** — claim the moments you'll run, tick off each milestone, and get a "due this week" nudge. Saved locally.
- **Campaign starter** — editable, tone-aware subject lines and offer angles for each moment (sincere for observances, promotional for retail).
- **Export** — download any plan as an `.ics` (the event plus every milestone, with reminders) for Google, Apple, or Outlook. A one-click removal file undoes it.
- **Agenda & Grid** views, full-text search, and a detail drawer for every entry with sources and official links.
- **Honest dates** — every entry shows a **✓ Date confirmed** or **≈ Estimated, confirm on the official site** badge, so nothing pretends to be more certain than it is.

---

## The lead-time model

The core idea: work backward from the date. Different work needs different runways, so the model **flexes** rather than forcing one number.

**Marketing moments (holidays, observances, retail events)** — the classic 90 / 60 / 30:

| When | What you do |
|---|---|
| **~90 days before** | **Plan** — lock the offer, audience, and budget |
| **~60 days before** | **Create** — build listings, write emails, shoot photos, brief the team |
| **~30 days before** | **Launch** — go live, promote, start the push |

…and it adapts: a **handmade** maker gets a longer runway than a **digital** seller, and **high-value gift dates** (Christmas, Valentine's, Mother's Day, BFCM) add an earlier **source / stock-up** step at 105–150 days, because you can't make those last-minute.

**Trade shows (exhibitor timeline):** 210 book booth & budget → 120 plan booth & goals → 75 build, ship & book travel → 35 pre-show outreach → 10 final prep & on-site.

**Poker & disc-golf events (attendee timeline):** 60 register / win a seat → 30 book travel → 10 practice & prep.

Example — Valentine's Day (Feb 14) for a physical-product shop: decide the offer by **mid-November**, have photos and the email sequence ready by **mid-December**, start promoting **mid-January**. The app computes those dates for every entry automatically.

---

## What's in the data

**~580 marketing moments per year** across major holidays and federal observances; religious and cultural celebrations (Jewish, Islamic, Hindu, Buddhist, Sikh, Jain, Bahá'í, Orthodox Christian, East-Asian lunar, and more); awareness months; sports tentpoles; entertainment and awards; fashion weeks; and national "fun" days.

**~120 curated US trade shows** weighted toward restaurant, hospitality, hotel/resort, and solopreneur-friendly wholesale (gift/home/maker, specialty food, beauty, pet), plus tech/B2B, outdoor, jewelry, toys, and more. Each carries an official website and exhibitor page, city/venue, region, industry, tier, and audience tags.

**Poker & disc-golf events** (filed under Sports) — a personal, deep-and-narrow extra, kept in their own file and out of the business/agent data.

Every entry carries **what it is**, **why it matters** for marketing, **the angle** (and when to be sincere vs. playful), **audience tags**, a **tier** (Tentpole / Seasonal / Niche), and its **computed lead-up plan**.

---

## Repository layout

| Path | What it is |
|---|---|
| `index.html` | The complete app — single self-contained file (data is inlined). Open it, host it, gift it. |
| `data/calendar-data.json` | The marketing-moments dataset — agent-readable, documented schema. |
| `data/calendar-data.js` | The same data as `window.CALENDAR_DATA` for the browser. |
| `data/tradeshows.json` | ~120 US trade shows (exhibitor lens) — website, region, industry, tags, exhibitor milestones. |
| `data/personal-events.json` | Poker & disc-golf events, kept separate from the business data. |
| `skills/claude/`, `skills/gemini/`, `skills/openai/`, `skills/hermes/` | Drop-in instructions to run the dataset inside each AI platform. |
| `VERIFY-DATES-PROMPT.md` | A ready prompt to have an AI verify/correct trade-show dates against official sources. |
| `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md`, `LICENSE` | Standard repo docs. |

> **Note on the inlined data.** Because the app is a single standalone file, `index.html` embeds copies of the data (`window.TRADESHOWS`, `window.SPORTS_EXTRA`). The `data/*.json` files are canonical — edit those, then regenerate the inline copy (see `VERIFY-DATES-PROMPT.md` for the splice, or open an issue and it can be scripted).

---

## Deploy it

`index.html` needs no build step, framework, or server. Google Fonts is the only external request, and it falls back to system fonts offline.

- **Locally:** double-click the file.
- **Static host (Netlify / GitHub Pages / FTP):** upload the folder; `index.html` serves at the root.
- **Lead magnet:** host it behind a signup form, or hand out the file directly.

---

## Use it with an AI agent

Each folder in [`skills/`](skills/) has a ready instruction file for a different platform (Claude, Gemini, OpenAI, Hermes). Drop in the instructions and attach `calendar-data.json` (and `tradeshows.json`) as knowledge. The agent can then answer:

- *"What should I be starting on right now for a pet-supply shop?"*
- *"Am I too late to run a campaign for Mother's Day?"*
- *"Which US trade shows should a small coffee roaster exhibit at, and when do they book?"*
- *"Build me a full lead-up brief for Small Business Saturday."*
- *"What's the significance of Diwali and how should I approach it?"*

---

## Date accuracy & the honesty rule

Dates are exact **as currently known**. Current-year dates are firm; **future-year dates (especially 2027–2028) may be approximate and can change** — awards shows, conferences, and trade shows often aren't announced that far out. Religious and lunar observances are computed from their real calendars; biennial/quadrennial events only appear in the years they occur.

The rule this project holds to: **a wrong "confirmed" date is worse than an honest "estimated" one.** Rather than guess, unverified dates are labeled estimated in the UI and link to the official site. To promote estimates to confirmed, run [`VERIFY-DATES-PROMPT.md`](VERIFY-DATES-PROMPT.md) — it walks an AI through checking each show against its official source in batches and flipping the confidence flag.

---

## Roadmap

- Verify remaining trade-show dates to "confirmed" (see the verify prompt).
- Expand trade-show coverage further and into more regions.
- Keep the yearly data refresh current — an unmaintained calendar rots within a year.

Not planned (by design): accounts, multi-user, or a backend. It's a single honest file and a dataset; that's the point.

---

## Contributing

Data corrections are the most valuable contribution — a wrong date helps no one. See [CONTRIBUTING.md](CONTRIBUTING.md); every dated entry needs a source. Code stays vanilla and dependency-free: open `index.html`, edit, done.

## License

[MIT](LICENSE) — free to use, modify, and distribute, including commercially. Attribution appreciated, not required.

---

*Data covers 2026–2028. Dates are exact as currently known; future years may be approximate and can change. Confirm before you commit budget, inventory, or travel.*
