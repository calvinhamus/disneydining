# WDW Dining

Seven interactive planning tools for eating and drinking at Walt Disney World.
Static HTML, no build step, no dependencies to install.

| Page | What it does |
|---|---|
| `index.html` | Landing page and router between the seven tools |
| `atlas.html` | 140 restaurants plotted on food quality vs. immersion, each with a menu panel |
| `value.html` | 88 quick-service counters scored against the dining plan break-even |
| `quick-service.html` | The same counters with tunable alcohol and plant-based weights |
| `snacks.html` | 112 snacks with a credit allocator and a trap list |
| `drinking.html` | World Showcase drinking passport with standard-drink tracking (21+) |
| `festival.html` | EPCOT Festival of the Holidays 2026: booths in walking order, tasting plan, Cookie Stroll, Candlelight schedule |
| `log.html` | On-trip log of places and snacks with a running spend estimate and dining plan check |

## Deploying to GitHub Pages

```bash
git init
git add .
git commit -m "WDW dining tools"
git branch -M main
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```

Then in the repository: **Settings → Pages → Build and deployment**, set
*Source* to **Deploy from a branch**, *Branch* to **main** and the folder to
**/ (root)**, and save. The site publishes at
`https://<you>.github.io/<repo>/` within a minute or two.

All internal links are relative, so it works correctly whether it's served
from a project subpath (`/<repo>/`) or a user site at the domain root. It also
works if you just open `index.html` off the filesystem.

## How it's put together

Each page is a single self-contained HTML file: markup, styles, data, and
logic in one place. That is deliberate. There is no bundler, no framework, and
no shared asset directory to break. Editing a page means editing one file.

The only external request is the Google Fonts stylesheet (Archivo, DM Mono,
Public Sans). Remove those two `<link>` tags and the pages fall back to system
fonts and still work offline.

Adding a page means copying the `<nav class="sitenav">` block from any existing
page, adding a matching `<a>` to the nav on every other page, and adding a card
to `index.html`.

### Data

Every page holds its data in one array near the top of its `<script>` block,
with a comment above it explaining the fields:

- `atlas.html` — `const D` — food score, immersion score, price band, status, and an
  optional `menu:[[name, price|null], ...]` array of verified dishes
- `value.html` — `const DATA` — entree ceiling, alcohol tier, plant-based tier
- `quick-service.html` — `const DATA` — base value, alcohol tier, plant-based tier
- `snacks.html` — `const S` — price, eligibility (0 trap / 1 verify / 2 confirmed)
- `drinking.html` — `const ROUTE` — pavilions stored west to east and reversed on
  demand, with rest stops interleaved; each pour carries a price and an
  approximate US standard-drink count
- `festival.html` — `const BOOTHS` and `const FEST` — booths in walking order and
  every menu item with price, kind, flags and reviewer verdict. Seasonal: replace
  both arrays and the `START`, `END` and `NARRATORS` constants each year.
- `log.html` — `const CAT` — generated, not hand-edited: places come from the
  atlas, snacks from the snack page, and priced festival items from the festival page. Re-run `add_log.py` after changing
  either page so the log picks up the change. `const EST` holds the typical
  per-person spend for each kind of place at each price band

Adding a restaurant, a snack, or a pour means adding one object to the relevant
array. Nothing else needs to change.

### Saved state

Shortlists, snack baskets, and the drinking passport persist via
`window.storage` where it exists, and fall back to `localStorage` otherwise.
Data stays on the visitor's device. Nothing is sent anywhere and there is no
analytics.

Storage keys are namespaced `wdw-dining:` — `atlas-saved`, `snack-basket`,
`qs-planned`, `qs-value-planned`, `epcot-passport`, `trip-log`, `fest-2026`.

The festival page writes into `trip-log` when you send a tasting plan, so the
two pages share that key and its entry format.

The trip log lives in one browser on one device and does not sync. Pick one
phone as the log for the trip; the page has a Copy log as text button for backups.

## Caveats

Prices are estimates assembled from current reporting and they move. The food
and immersion scores are editorial judgments, not measurements. Dining plan
credit eligibility varies by location and changes without notice; items marked
*check the board* are flagged for that reason.

Standard-drink counts in the passport are approximations, since World Showcase
pour sizes are not published and vary considerably. They exist to keep the
running total visible, not to substitute for paying attention.

Menus are deep-linked to Disney's official pages rather than copied, because
they rotate constantly. The optional `menu` array on an atlas entry lists only
dishes that were actually verified; entries without one render an explicit
"no list on file" state. To add dishes to a restaurant, append a `menu` array
to its object.

Everything reflects November 2026.

## Changelog

**November 30, 2026.** Added the Festival of the Holidays page and made
festival items searchable in the Trip Log. `add_log.py` now builds both
template pages and rewrites the nav on every page.

**November 2026, later.** Added the Trip Log page. Replaced the favicon, whose
three-circle shape read as a trademarked silhouette, with a star.

**November 2026.** Prices raised to reflect Disney's October 6, 2026 increase:
entree ceilings by the reported 6.6% entree average, snacks by the 10.4% snack
average, beer by $0.75 and mixed drinks by $0.50, with individually verified
prices used where available. Break-even page defaults to the 2027 Quick-Service
plan ($62.78) with a toggle for 2026 ($60.50); snack credit value set to $7.25 on
both credit pages. Atlas: Coral Reef, Yachtsman Steakhouse, and Turf Club marked
reopened; Restaurant Marrakesh removed (closed since March 2020); added The Beak
and Barrel, The Diamond Horseshoe Lounge, GEO-82, Wailulu Bar & Grill, 1900 Park
Fare, The Cake Bake Shop, and Summer House on the Lake; character dining prices
updated. Snack auto-fill now treats confirmed eligibility as a hard tier.

**July 2026.** Initial release.
