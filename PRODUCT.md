# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

The managers of FL Evolution, a 12-team dynasty superflex league on Sleeper.
That means the 12 current managers plus past managers who still show up in the
league's history (16 manager records today). They come in two ways:

- **Phone:** a quick check after games or from a link someone posted in the
  league chat. They read the week's recap, look at standings or the playoff
  race, or look up a rivalry.
- **Desk:** longer sessions spent digging. They read trade grades, records, season
  pages and manager histories, and look through the newsletter archive.

Both modes matter. Neither is secondary.

The commissioner (T.J.) runs the site, writes the newsletter and recaps, and
uses it for show prep. He is an operator, not the main audience.

## Product Purpose

The site holds the league's memory and its weekly story. It keeps every FL
Evolution game since the league started on Sleeper in 2019 and turns that
history into records, rivalries, awards, grades and power rankings. Weekly
recaps and a newsletter keep the current season part of that story. It succeeds
when managers come back each week on their own and settle arguments with it.

## Positioning

This is not a stock league page. Nearly every page comes from FL Evolution's own
full game history, rebuilt every week. That includes the rivalry scores, trade
grades curved against the league, Record Watch, the Hall of Fame and per-season
pages. A generic fantasy app or a template fork can't show any of this, because
none of them hold this league's data.

## Operating Context

- Forked from the open-source `nmelhado/league-page` template (SvelteKit, Svelte 5),
  and now far beyond it: about 60 routes.
- Deployed on Vercel. Every push to `master` redeploys.
- Data is JSON in `src/lib/data/`, written by `scripts/update_site.py` and its
  siblings. They run weekly after Monday night's game, plus a daily build.
  Manager names, bios and photos come from `managers.json` and
  `manager_overrides.json`.
- Weekly content: recaps (`src/lib/data/recaps/2026-wNN.json`, which can carry
  the commissioner's intro, notes and a video link) and newsletter issues
  (`src/lib/data/newsletter/`).
- Sibling league sites run on the same codebase family and share script
  "masters" with this one: FL Players (Yahoo 2014–2020, then Sleeper) and League
  Bound (ESPN, through a shim).

## Capabilities and Constraints

- **Never invent stats or facts.** Every number, ranking and claim on the site
  comes from the generated league data. Copy, labels and design never add facts
  the data does not hold. Past corrections removed invented details and re-ranked
  margins against league history rather than a single week.
- **Keep Svelte Material UI (SMUI) and the Material Design foundation.** The light
  and dark themes compile from `src/theme` and `src/theme/dark` into
  `static/smui.css` and `static/smui-dark.css`.
- **Shared look across the league-site family.** Design decisions made here should
  carry over to FL Players and League Bound. Each site keeps its own data, name and
  managers.
- Terminology to keep: managers (not "owners"), Record Watch, Rivalry Hub, Power
  Lines, Grenades, Trophy Room, Hall of Fame, Trade Grades, What If, All-Play.

## Brand Commitments

- Name: **FL Evolution**. Manager handles are shown as written (for example
  "Triccster" with a capital T).
- League crest: `static/badge.png`, a gold "FL" shield on a purple "EVOLUTION"
  ribbon marked "EST. 2019". It sits centered at the top of every page.
- PWA manifest and favicons still carry the template's "League Page" name and
  icons.

## Evidence on Hand

- Complete game history 2019–2026 (`src/lib/data/history.json`), plus seasons,
  power rankings, odds, records, trackers, rivalries, grenades, rule ideas, team-name
  history and past managers.
- 2026 recaps for weeks 1–12 and newsletter issues for weeks 5–11.
- Manager photos: `static/managers/` holds only the template placeholders
  (`everyone.png`, `question.jpg`). Do not fabricate manager photos or bios.
- No testimonials, logos or press. None should be invented.

## Product Principles

1. **The data is the authority.** If the league history can't back a claim, it
   doesn't go on the page.
2. **Built for this league's arguments.** Lead with the comparisons managers
   actually fight over: head-to-head, records, luck and trades.
3. **Glanceable on a phone, deep at a desk.** The headline answer fits a phone
   screen. The full history is one step away.
4. **The weekly rhythm drives it.** Every Tuesday there should be something new.
5. **One family.** Changes should work for every league site, not just this one.
