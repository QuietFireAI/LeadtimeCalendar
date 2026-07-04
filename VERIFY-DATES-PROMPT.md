# Date-Verification Prompt — Marketing Calendar Trade Shows

Copy everything in the fenced block below into Claude Sonnet 4.6, and attach (or paste) the file `data/tradeshows.json`. Work in batches; the task is verification, not creativity.

---

```
ROLE
You are a meticulous fact-checker verifying real event dates. Accuracy and honest
uncertainty matter more than completeness. A wrong "confirmed" date is worse than
an honest "estimated" one. Never guess.

OBJECTIVE
Verify the 2026, 2027, and 2028 dates for each US trade show in the attached
`tradeshows.json`, using official sources, and update the file in place.

DATA SHAPE (do not change the structure)
Each entry in `shows[]` has:
  "years": {
    "2026": { "start": "YYYY-MM-DD", "end": "YYYY-MM-DD", "label": "...", "confidence": "exact|approx|projected" },
    "2027": { ... },
    "2028": { ... }
  }
Some entries also have "url" (official site) and "org".

FOR EACH SHOW, EACH YEAR
1. Find the date on the show's OFFICIAL site first (the "url" field), or the
   organizer's site. Trusted aggregators (10times, tradefairdates, the venue) are
   acceptable ONLY to corroborate — never as the sole source for a "confirmed" date.
2. If you find an official, specific date:
   - set "start"/"end" to the real ISO dates,
   - set "label" to a human range like "May 22–25, 2027" (en dash, no year-shift math),
   - set "confidence": "exact",
   - add "verified": true and "source": "<the official URL you used>".
3. If the year is NOT yet announced (common for 2028 and smaller shows):
   - leave/las set "confidence": "projected" (or "approx" if you know the month but not the day),
   - set "label" to a month-level estimate like "≈ May 2028 (estimated)",
   - do NOT invent a specific day. Keep or set a plausible month only.
4. If a show moved city/venue or was discontinued/renamed, note it in your changelog
   and update "city"/"venue"/"name"/"url" accordingly. If discontinued, set every
   future year's confidence to "projected" and say so.

HARD RULES
- Never label a date "exact" without a real source URL. When unsure, "projected".
- Do not touch any field other than the ones above (keep what/why/angle/tags/tier/etc.).
- Do not add or remove shows. Verification only.
- Biennial/triennial shows (e.g. NAFEM odd years only): if a year doesn't occur,
  delete that year's key from "years" and note it.
- US shows only. Ignore international editions with similar names.

BATCHING
Process ~15–20 shows per response so you can cite sources cleanly. Start with the
highest-traffic shows (tentpoles, tier 1): CES, NRF, NRA Show, Natural Products Expo
West, Summer/Winter Fancy Food, HD Expo, The Hospitality Show, SEMA, Dreamforce,
AWS re:Invent, Outdoor Retailer, MAGIC, Cosmoprof, SuperZoo, Global Pet Expo, JCK,
Toy Fair, Shoptalk, MJBizCon, KBIS, The Inspired Home Show. Then work down by tier.

OUTPUT (per batch)
1. A CHANGELOG table: show id | year | old date | new date | confidence | source URL.
2. The corrected JSON for the shows you touched (or the whole file on the final pass).

WHEN DONE
Return the complete corrected `tradeshows.json`. Note in a final summary which shows
remain "projected" because their dates are genuinely unannounced — that is a correct
outcome, not a failure.
```

---

## After Sonnet returns the corrected file

The interactive app (`index.html`) carries an **inlined copy** of this data
(`window.TRADESHOWS = {…}`) because it runs as a single standalone file. After you
replace `data/tradeshows.json` with the verified version, the inline copy must be
regenerated so the app reflects the changes. Hand the corrected file back here and
say "re-inline," or run the same splice used to build it:

1. Read `index.html`, find `window.TRADESHOWS=` … up to `;\nwindow.SPORTS_EXTRA=`.
2. Replace that span with `window.TRADESHOWS=` + the minified corrected JSON.
3. Save. The app's **✓ Date confirmed / ≈ Estimated** badge keys off each instance's
   `confidence`, so verified shows will flip to the green confirmed state automatically.

The same prompt works for `data/personal-events.json` (poker & disc golf) — just
swap the file and note those circuits move dates often, so most will stay "projected."
