---
name: FL Evolution
description: The league's memory and its weekly story, in the press box.
colors:
  crest-navy: "#00316b"
  signal-blue: "#0082c3"
  link-blue: "#3498db"
  link-blue-on-card: "#6ea8ff"
  press-orange: "#ff7a2f"
  press-orange-soft: "#ff9a52"
  win-green: "#27ae60"
  your-team-green: "#2ecc71"
  loss-red: "#e74c3c"
  help-amber: "#e67e22"
  scoreboard-midnight: "#131a2a"
  scoreboard-well: "#0d1320"
  scoreboard-rule: "#25304a"
  scoreboard-control: "#1b2740"
  scoreboard-ink: "#e8edf5"
  stadium-black: "#000000"
  field-dark-start: "#111111"
  field-dark-end: "#222222"
  field-light-start: "#f4f4f4"
  field-light-end: "#ebebeb"
typography:
  page-title:
    fontFamily: "Roboto, sans-serif"
    fontSize: "6rem"
    fontWeight: 300
    lineHeight: 1.15
    letterSpacing: "-0.01em"
  section-title:
    fontFamily: "Roboto, sans-serif"
    fontSize: "1.5em"
    fontWeight: 900
    lineHeight: 1.15
  eyebrow:
    fontFamily: "Roboto, sans-serif"
    fontSize: "0.72em"
    fontWeight: 800
    letterSpacing: "0.12em"
  body:
    fontFamily: "Roboto, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  data:
    fontFamily: "Roboto, sans-serif"
    fontSize: "0.9em"
    fontWeight: 400
    lineHeight: 1.35
  label:
    fontFamily: "Roboto, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 500
    letterSpacing: "0.09em"
  masthead:
    fontFamily: "'Playfair Display', Georgia, serif"
    fontSize: "clamp(2.3em, 10vw, 4.6em)"
    fontWeight: 900
    lineHeight: 1
    letterSpacing: "-0.01em"
  print-headline:
    fontFamily: "'Playfair Display', Georgia, serif"
    fontSize: "clamp(1.7em, 6vw, 2.8em)"
    fontWeight: 800
    lineHeight: 1.12
  print-body:
    fontFamily: "'Source Serif 4', Georgia, serif"
    fontSize: "1em"
    fontWeight: 400
    lineHeight: 1.55
rounded:
  tag: "3px"
  control: "8px"
  card: "10px"
  module: "12px"
  feature: "14px"
  pill: "999px"
spacing:
  xs: "0.4em"
  sm: "0.6em"
  md: "0.9em"
  lg: "1.5em"
components:
  scoreboard-card:
    backgroundColor: "{colors.scoreboard-midnight}"
    textColor: "{colors.scoreboard-ink}"
    rounded: "{rounded.feature}"
    padding: "0.9em 1em"
  scoreboard-row:
    backgroundColor: "{colors.scoreboard-midnight}"
    textColor: "{colors.scoreboard-ink}"
    rounded: "{rounded.card}"
    padding: "0.55em 0.8em"
  scoreboard-button:
    backgroundColor: "{colors.scoreboard-control}"
    textColor: "{colors.scoreboard-ink}"
    rounded: "{rounded.control}"
    padding: "0.5em 0.9em"
  jump-chip:
    textColor: "inherit"
    rounded: "{rounded.feature}"
    padding: "0.2em 0.7em"
  jump-chip-hover:
    textColor: "{colors.link-blue}"
  status-tag:
    backgroundColor: "#24406e"
    textColor: "#ffffff"
    rounded: "{rounded.tag}"
    padding: "0 0.5em"
  status-tag-new:
    backgroundColor: "{colors.win-green}"
    textColor: "#ffffff"
    rounded: "{rounded.tag}"
  meter-fill:
    backgroundColor: "{colors.link-blue}"
    rounded: "{rounded.pill}"
    height: "7px"
  nav-tab-active:
    textColor: "{colors.signal-blue}"
---

# Design System: FL Evolution

## Overview

**Creative North Star: "The Press Box"**

The press box is where the broadcast and the beat writers sit over the same
game. The live numbers are up on the scoreboard and the written story comes
below. FL Evolution works the same way. The site chrome is a black stadium
frame: the gold and purple league crest, centered, with an uppercase tab bar
beneath it. Inside that frame, data comes in **scoreboard cards** (midnight navy,
orange eyebrows, italic slab headings) and the week's story comes in **newsprint**
(the *FL Evolution Weekly* masthead, Playfair headlines, a drop cap). Everything
else sits on a plain Material base built for reading tables.

Each of the three layers has a job, and new work picks its layer by what it is.
A new stat module is a scoreboard card. A new written feature goes in newsprint.
A new index, table or settings page uses the plain base. The layers don't blend
inside one component.

The site is **dark first**. Most people see it on a near-black field. Light mode
must keep working, but no design decision is made in light mode first. Density
is high on purpose. These are stat pages for people who argue about decimals, so
tables stay tight, numbers stay big, and explanations are short and sit right
under the title.

**Key Characteristics:**
- Black stadium frame: crest centered, uppercase icon tabs, the "Which team is yours?" bar under the tabs.
- Huge light page titles (Roboto 300) over a one-paragraph explainer, then a "Jump to" chip row.
- Scoreboard cards for data: midnight navy, hairline navy rule, a 900 italic slab title.
- Newsprint for the weekly story: serif masthead and headlines, columns, a blue drop cap.
- Color carries meaning: green = your team, a win or a move up; red = a loss or a move down; blue = links, bars and progress.

## Colors

A night-game palette. Black and charcoal fields, midnight-navy cards, and a few
saturated signal colors, each with a fixed meaning.

### Primary
- **Crest Navy:** the template's primary in light mode and the color of the rule under the nav bar. Deep, institutional, almost never used as a fill on dark.
- **Signal Blue:** the theme primary in dark mode. It marks the active nav tab and its underline, the week banner on the home page, and loading bars.
- **Press Box Orange:** the scoreboard accent, used for eyebrows ("RECORD WATCH", "TOP CALCULATED RIVALRY"), the border of the #1 feature card, and the "leads 8-7" line in the soft variant. It's the only warm accent in the data layer.

### Secondary
- **Link Blue:** links, chip hovers, meter fills, horizontal bar charts, the newsletter drop cap and the "Fixed" tag. Use **Link Blue on Card** for links that sit on scoreboard navy, where plain Link Blue loses contrast.

### Tertiary (semantic only)
- **Win Green / Your Team Green:** a win, a move up, the "New" tag, and the visitor's own team. Your team is always the `--yourTeam` border plus the `--yourTeamTint` fill, defined in both themes. Never blue, never mint, never a side bar.
- **Loss Red:** a loss, a move down, "collapse" notes and the live "in progress" tag.
- **Help Amber:** "Help wanted" features in the newsletter.
- Position colors (QB pink, WR sky, RB teal, TE apricot and the rest) live as `--QB`/`--WR`/… custom properties in the theme and stay fixed across the family.

### Neutral
- **Stadium Black:** the header, the footer, and the dark-mode surface.
- **Field Dark:** the page background in dark mode, a diagonal gradient from `#111` to `#222`.
- **Field Light:** the page background in light mode, `#f4f4f4` to `#ebebeb`.
- **Scoreboard Midnight / Well / Rule / Control / Ink:** the scoreboard-card set. Midnight is the card, Well is a card inside a card, Rule is the hairline border and divider, Control is button fill, and Ink is the text. Use them through the theme variables (`--sbCard`, `--sbWell`, `--sbRule`, `--sbInk`, `--sbMuted`, `--sbLink`), which hold the same navy in both themes.
- The template's gray ramp (`--fff`, `--eee`, `--ddd` … `--g000`) flips between themes. Plain-base components must use it, not raw hex.

### Named Rules
**The Meaning Rule.** Green, red and blue are already spoken for. Green means good
for that manager or *your* team, red means bad, and blue means you can click or
read it as a quantity. Never use them for decoration.

**The One Warm Accent Rule.** Orange is the only warm color in the data layer, and
it labels. It goes on eyebrows, the lead card and the leader's line. It never
fills a large area.

## Typography

**Display / UI Font:** Roboto (300–900), with Arial and sans-serif fallbacks
**Print Fonts:** Playfair Display (headlines) and Source Serif 4 (text), both with a Georgia fallback; newsletter and recaps only
**Mono:** Roboto Mono for code only

**Character:** Roboto is the broadcast voice: neutral and numeric, pushed to
extremes. It runs from a hairline 300 for page titles to a 900 italic for
scoreboard slabs. The serifs belong to the beat writer and appear only where the
site is telling the week's story.

### Hierarchy
- **Page Title** (300, 6rem / 96px, line height 1.15): one per page, centered. It drops to `min(96px, 14vw)` under 600px so a word like "Standings" never forces the page to zoom out.
- **Section Title** (900 italic, uppercase, 1.5em): scoreboard sections ("THE LEAGUE'S BIGGEST RIVALRY"). Plain-base sections use Roboto 400 at about 1.5–2.2em instead.
- **Eyebrow** (800, 0.72em, 0.12em tracking, uppercase, Press Box Orange): legacy. It survives on existing modules such as Rivalry Hub and the Record Book. New work doesn't add one. The slab title carries the section on its own.
- **Body** (400, 1rem, line height 1.5): explainers stay one paragraph, centered under the page title, at most about 62em wide.
- **Data** (400–800, 0.8–0.95em): tables, rows and card stats. Stat numbers inside cards go bold at 1.2–1.4em.
- **Label** (500, 0.875rem, uppercase, wide tracking): nav tabs, chip labels and "JUMP TO".
- **Masthead / Print Headline / Print Body:** newsletter only. See the frontmatter.

### Named Rules
**The Two Extremes Rule.** Roboto is either very light (page titles) or very heavy
(scoreboard slabs, stat numbers). Mid-weight display text is plain-base filler,
not a style.

**The Serif Stays in Print Rule.** Playfair and Source Serif appear only in the
newsletter and recaps. A serif on a stat page means the page has wandered into
the wrong layer.

## Layout

The layout is a single centered column with no sidebar, except on the home page,
which has a right rail for the NFL week banner, awards and transactions. Content
widths cap at 1000–1100px, and the newsletter body at 1040px. Each page starts
the same way:

1. **Frame**: the crest, the tab bar, and the "Which team is yours?" bar.
2. **Jump To**: a centered, wrapping row of chips linking to each section (pages with three or more sections).
3. **Page title**: huge, centered.
4. **Explainer**: one short centered paragraph saying where the numbers come from.
5. **Sections**: a `.slab` section title, then a table, card grid or chart.

Card grids use `repeat(auto-fill, minmax(240–290px, 1fr))` with gaps of about
0.8–0.9em. Under 600px the tab bar collapses into a hamburger drawer, the team
picker's note wraps under it, and grids drop to one column. Wide tables keep
their columns and scroll sideways inside their container. They don't reflow into
cards. Spacing is em-based, so it scales with the text: about 0.4em inside
controls, about 0.9em inside cards, and about 1.5em between sections.

**The One Screen Answer Rule.** On a phone, the first screen under the frame
answers the page's question (the leader, the score, the record). The full
history comes after it.

## Elevation & Depth

The site is mostly flat. Depth comes from **tonal stacking**: a Field Dark page,
Scoreboard Midnight cards, Scoreboard Well cards inside cards, and hairline
Scoreboard Rule borders, not shadows. The template's Material shadow survives on
legacy plain-base panels. New work doesn't add shadows.

### Shadow Vocabulary
- **Legacy panel** (`box-shadow: 0px 3px 3px -2px var(--boxShadowOne), 0px 3px 4px 0px var(--boxShadowTwo), 0px 1px 8px 0px var(--boxShadowThree)`): older template panels only.
- **Your-team inset** (`box-shadow: inset 4px 0 0 #27ae60`): legacy, still on some rows (the newsletter's own-team card). Don't add it to new work; mark your team with the border and tint instead.

### Named Rules
**The Flat Scoreboard Rule.** Scoreboard cards never cast shadows. They separate by
tone and a one-pixel rule. The #1 card gets a 2px orange border, not a lift.

## Shapes

The shapes are soft rectangles with stepped radii, plus fully round pills and
avatars. The radius grows with the size of the element: 3px for small tags, 8px
for buttons and tabs, 10px for rows and small cards, 12–14px for scoreboard
modules and feature cards, and 999px for chips, meters and live tags. Manager
avatars and team helmets are always circles (`border-radius: 50%`,
`object-fit: cover`). The newsletter is the exception. It uses straight rules
instead of rounded boxes: a 3px top rule and 1px bottom rule around the
masthead, and 2px section underlines.

## Components

### Navigation
Black frame, centered crest (`static/badge.png`), and seven uppercase tabs with
Material icons: Home, This Week, This Season, The Numbers, Grades, History, The
League. Inactive tabs are gray (`--g555`). The active tab turns Signal Blue with a
Signal Blue underline. The nav bar sits on a 1px Crest Navy rule. On phones it
becomes a hamburger drawer, with the crest centered and the theme toggle (a moon
icon) on the right.

### Team Picker Bar
A full-width band directly under the nav: Link Blue at 12% over the page, with a
35% Link Blue bottom border. It holds "Which team is yours?", a native select,
and the note "Remembered on this device only…". The choice drives every
your-team highlight on the site.

### Jump To Chips
Small pill links (0.85em, 1px border in 40% gray, 14px radius) behind a dimmed
uppercase "JUMP TO" label. On hover the border and text turn Link Blue. They wrap
and center, and never scroll sideways.

### Scoreboard Card (signature)
- **Corner Style:** 14px for feature modules, 10–12px for rows and sub-cards.
- **Background:** Scoreboard Midnight, Scoreboard Well for nested cards, and Scoreboard Ink text.
- **Border:** 1px Scoreboard Rule. The lead card gets a 2px Press Box Orange border, and the visitor's row gets a Your Team Green border.
- **Content:** a 900 italic uppercase `.slab` title (older modules still carry an orange eyebrow above it), circular avatars, big bold stat numbers over tiny uppercase stat labels in a four-column grid, and a `details` disclosure in Link Blue on Card for the "how it's scored" text.
- **Buttons inside:** Scoreboard Control fill, 8px radius, uppercase 800 at 0.72em. Tab-style toggles turn `#1f3a6b` when selected.

### Status Tags
Small, square-cornered labels (3px radius, 0.74em, bold, uppercase) set inline
before a line of text: **New** in green, **Fixed** in blue, **Set this season**
in green, **Milestone** in navy (`#24406e`). Live states use a pill instead: a
red-outlined "in progress" tag, and the gold "Being looked into" tag on Rule Ideas.

### Tables
Plain-base tables have hairline row rules, left-aligned names, right-aligned
numbers, and a small uppercase header row. Heat tables (Lineup Heat, the
newsletter score grid) fill cells on a red → amber → green scale. Win and loss
deltas are colored text, never colored cells, outside the heat maps.

### Bars & Meters
Horizontal bars run in Link Blue with the value printed at the end of the bar.
Signed bars (Luck) grow green right and red left from a zero line. Meters are 7px
pill tracks with a fill that grows in over 700ms on
`cubic-bezier(0.22, 0.85, 0.25, 1)`. The growth animation is turned off under
`prefers-reduced-motion`.

### Loading State
Data loaded in the browser shows a short message ("Retrieving roster data…",
"Loading league transactions…") above a thin Material linear progress bar in
Signal Blue. These loading states are part of the experience on many pages and
need to read as intentional.

### Newsprint (signature)
*FL Evolution Weekly*. A folio line (VOL · NO / SEASON · WEEK / EST. 2019) above
the masthead, then the Playfair 900 masthead, an italic Source Serif tagline, a
standings ticker between rules, "THE LEAD" eyebrow in blue, a Playfair headline,
an italic dek, and Source Serif body text with a Link Blue Playfair drop cap.
"Inside this issue" is a ruled box with a blue top bar and page refs (A2, A3…).
Feature blocks: help in amber, article with a blue left bar, notes with a green
left bar.

## Do's and Don'ts

### Do:
- **Do** choose the layer by job: scoreboard card for a stat module, newsprint for the written story, plain base for indexes, tables and settings.
- **Do** design in dark mode first, then check light mode. Plain-base components use the flipping `--fff`/`--g555`-style properties, not raw hex.
- **Do** open every page with the frame, the Jump To row (three or more sections), a huge light title and a one-paragraph explainer of where the numbers come from.
- **Do** mark the visitor's own team with `--yourTeam` (1px border) and `--yourTeamTint` (fill). On a scoreboard card, layer the tint over `--sbCard`.
- **Do** keep avatars circular and stat numbers bold and big over tiny uppercase labels.
- **Do** keep SMUI components (tabs, drawer, data tables, linear progress) for chrome and controls.
- **Do** make every design change work on the sibling sites (FL Players, League Bound): keep the crest slot, layout and components the same; only data, name and managers change.

### Don't:
- **Don't** use green, red or blue for decoration. They mean your team or good, bad, and clickable or a quantity.
- **Don't** put a serif on a stat page, or scoreboard navy inside the newsletter.
- **Don't** add shadows to scoreboard cards. Separate them by tone and a 1px rule.
- **Don't** fill large areas with Press Box Orange. It labels; it doesn't paint.
- **Don't** hard-code scoreboard navy. Use the `--sb*` theme variables. Cards that still hard-code it (Record Watch, Rivalry Hub, Football and others) are known debt, not the pattern to copy.
- **Don't** add an eyebrow label above a heading, or a colored bar down one side of a rounded box, in new work.
- **Don't** set page titles that overflow a 390px screen. Respect the `min(96px, 14vw)` cap.
- **Don't** show a number, record or comparison the league data doesn't back, including in placeholder or demo states.
