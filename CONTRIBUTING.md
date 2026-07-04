# Contributing

Thanks for taking the time to contribute. This project is small and dependency-free on purpose — please keep it that way.

## The most valuable contribution: data corrections

The dataset (`data/calendar-data.json`) is the heart of this project. If you find a wrong date, a missing moment, or a weak marketing angle, that's the highest-impact fix you can make.

When you open a data PR:

1. **Cite a source.** Every dated entry must be verifiable. Add or update the `sources: [{label, url}]` array on the moment. Official organizing bodies, government calendars, and published event schedules beat blog posts.
2. **Keep dates exact.** Religious and lunar observances are computed from their real calendars (Hebrew, Islamic Umm al-Qura, Orthodox Paschal rule, Hindu, Buddhist, Chinese lunar). If you change one, explain the rule you used.
3. **Don't invent precision.** If an event's date for a given year isn't published yet, leave it out of that year rather than guessing.
4. **Match the schema.** See the schema block in the [README](README.md). Both `data/calendar-data.json` and `data/calendar-data.js` must stay in sync (the `.js` file is just `window.CALENDAR_DATA = <the JSON>`).

## Code contributions

`index.html` is a single, self-contained file: vanilla HTML, CSS, and JavaScript, no build step, no framework, no npm. The giant `<script>` block near the bottom is the data; the app code sits above it.

- **No dependencies.** No bundlers, no libraries, no CDN scripts (Google Fonts is the only external request, and it degrades gracefully).
- **No build.** A contribution is correct if opening `index.html` in a browser works. There is nothing to compile.
- **Keep it inline.** Styles live in the one `<style>` block; logic in the one `<script>`. Don't split the file.
- **Test the four views** (For You, My Plan, Agenda, Grid), the onboarding modal, and `.ics` export before opening a PR.
- **localStorage keys** are prefixed `mc_` (`mc_profile`, `mc_plan`, `mc_exported_ev`, `mc_starter`). Never clear keys you didn't write.

## Agent skills

The `skills/` folders mirror the dataset for Claude, Gemini, OpenAI, and Hermes. If you change the data schema, update each skill's instructions so the contract stays accurate.

## Pull requests

- One logical change per PR.
- Describe what changed and, for data, link your source.
- Small and reviewable beats large and sweeping.

## Reporting issues

Open an issue with: what you expected, what you saw, and (for date bugs) the source that proves the correct value.
