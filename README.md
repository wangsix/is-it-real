# Is it real? (team ratings site)

The web pages of "Is it real?", live at <https://wangsix.github.io/is-it-real/> (GitHub
Pages: static files, no server).

The pages are the `site/` folder of `nba_stabilization`, the private repository with the
Python package that computes the ratings; that folder is published on its own as
`wangsix/is-it-real`.  The pages do not import the package: the only interface is
`data/ratings.json`, written by `nba-stab export`.  The commands below run from the root
of `nba_stabilization`, where this folder is `site/`.

| file | what it is |
|---|---|
| `index.html` | the rank page: tabs Today, Teams, Players and Lab (By stat, Funnel, Table).  Loads `data/ratings.json`.  Addresses `#today`, `#teams`, `#players`, `#lab`, `#bystat`, `#funnel`, `#table`, `#tour` (the older `#overview` and `#byteam` still work).  Deep links: `#teams/MIN` (a team's page), `#tour/MIN` (the tour with that team), `#players/MIN` (a team's players), `#players/<name>` (name search), `#bystat/Net%20Rtg` (a stat; also `#funnel/…`, `#table/…`).  The address bar follows the team, filter or stat on screen |
| `explainer.html` | static walk-through of the method, English and 繁體中文 (EN/中文 switch; `?lang=zh` or the rank page's saved choice picks the start language).  A back link and a contents list (a fixed column on wide screens).  Each section opens with a plain summary, then the formal text.  Numbers are written in by hand |
| `build.py` | makes one self-contained file with the data inlined (stdlib only).  That file takes the fonts from Google Fonts, because it has no `fonts/` folder beside it |
| `fonts/` | the web fonts and `fonts.css`, served from the site so that no visitor's address goes to a font service: Barlow Condensed and Barlow Semi Condensed 500 / 600 / 700, IBM Plex Sans 400 to 600, IBM Plex Mono 400 / 500 (Latin and Latin Extended, from Google Fonts), with their licences (`OFL-*.txt`, SIL Open Font License 1.1) |
| `og.png`, `og.svg` | the link-preview picture (1200 × 630) and its source |
| `data/history/`, `data/trend/` | generated, for the date control and the team trend chart: `history/<date>.json` is the export as of that date (numbers rounded to 4 decimals), `history/index.json` lists the dates, `trend/<stat>.json` has every team's row fields as arrays over those dates.  Written by `nba-stab history-add` (the daily update) and `nba-stab history-backfill` (all dates again, after a change of the model).  Tracked in `wangsix/is-it-real` only |
| `data/ratings.json` | generated.  Not in git in `nba_stabilization`; tracked in `wangsix/is-it-real`, where the daily update commits it |
| `dist/` | generated; not in git |

## Build

```bash
uv run nba-stab update            # new games, then site/data/ratings.json
uv run nba-stab export            # only the JSON, from the stored box scores
python3 -m http.server --directory site     # http://localhost:8000 (the page fetches the JSON)
python3 site/build.py             # site/dist/rank.html, one file with the data inlined
```

Opening `index.html` from disk (`file://`) cannot fetch the JSON; use the server or
the single-file build.

## Sharing

- **Share as image** (Today): a dialog with a PNG drawn in the browser on a canvas, in the
  page's current theme and language: every team (1080 × 1350) or the chosen team's card
  (1200 × 675).  Buttons: the system share sheet where the browser can share files (phones),
  Download, and Copy.  Nothing is uploaded.
- **Link preview**: `index.html` and `explainer.html` carry Open Graph and Twitter card tags
  that point at `og.png` by its absolute address on the live site.  The picture has no data
  in it, so it does not go stale.  To change it, edit `og.svg` and render it again:

  ```bash
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --window-size=1200,630 --force-device-scale-factor=1 --virtual-time-budget=8000 --screenshot=site/og.png "file://$PWD/site/og.svg"
  ```

  Social sites cache the picture for days; a new one shows up late.

## Visit counts

Both pages load GoatCounter (`wangsix.goatcounter.com`, no cookies) when the host is
`wangsix.github.io`, so a local server, a copy or the single-file build is not counted.
It counts one view per page load, with the referrer; moving between tabs or teams inside
`index.html` is not counted.  Each footer says so.

## Data contract (`schema_version` 1)

Top level: `schema_version`, `season`, `last` (season labels), `games` ([min, max]
games played), `through` (date of the last game), `teams`, `k_seasons`,
`has_cont`, `has_full`, `stats`, and optionally `players`.

Each entry of `stats`: `name`, `unit` (`pct` or `pts`), `k`, `noise_sd`, `true_sd`,
`league_mean`, `league_mean_last`, `league_mean_full` (league average at full
strength, or null), `lower_is_better`, `style`, `q_ratio`, `beta`, `priors`
(`name`, `k`, `note`, `note_zh` (Traditional Chinese), `weight`) and `rows`.

Each row: `team`, `g`, `raw`, `raw_sd`, `raw_rk`, `last`, `delta`, `z`, `cont`,
`K_cont`, `missing`, and for each prior `P`: `P`, `P sd`, `P w`, `P rk`,
`P form`, `P form sd`, `P full`, `P full sd`, `P mean` (the prior's own value, i.e. the
pre-season expectation; the season estimate is `P w`·`raw` + (1 − `P w`)·`P mean`).  A stat
with `opp_adjusted` (Net Rtg, Pace) also has `P opp`, `P form opp`, `P full opp`: the part of
`P`, `P form`, `P full` that comes from the opponents' level, already included in them
(so for that stat the season estimate is the formula above plus `P opp`).  A missing
or non-finite number is `null`.

`players` (missing when the player files are not there; the page then hides the Players
tab): `through`, `fit_seasons` ([first, last] season the model is fitted on), `cols` and
`stats`.  Each entry of `players.stats`: `name`, `unit` (the opportunity n is counted in:
`games`, `min`, `FGA`, …), `k` (in that unit), `r` (season-to-season correlation of the true
level), `true_sd`, `drift_sd`, `shift` (league-wide change, already taken out of every `ch`)
and `rows`.  A row is a list in the order of `cols`: `id`, `player`, `team`, `age`, `last`,
`now` (last season, this season so far), `n` (this season's opportunities), `z`, `est`, `sd`
(expected level for the rest of the season ± SD), `ch`, `ch_sd` (true change from last
season ± SD) and `p` (probability that the direction of `ch` is right, rounded down to 4
decimals).  Values are in display units (per 36 minutes, percent); rows are sorted by `p`,
highest first.

Change `SCHEMA_VERSION` in `nba_stabilization/export.py` and `SCHEMA` in
`index.html` together when a key is removed or changes meaning.  The page shows an
error, not wrong numbers, when the versions differ.

## Publish

The public repository `wangsix/is-it-real` is this folder with its history
(`git subtree split --prefix site`) plus `data/ratings.json`; GitHub Pages deploys
branch `main`, folder `/`.

1. Page changes: commit them in `nba_stabilization`, then
   `git subtree split --prefix site -b site-only` and, in a clone of `wangsix/is-it-real`,
   `git pull --no-rebase --no-edit <path to nba_stabilization> site-only`.  Git writes that
   path into the merge message, so reword it before pushing
   (`git commit --amend -m "Merge site changes from nba_stabilization"`), then push.
2. Data, each day: the `Daily update` GitHub Actions workflow of `nba_stabilization`
   commits `data/ratings.json` to `wangsix/is-it-real` (see "Daily update" in its README).  By hand:
   `uv run nba-stab update`, copy `site/data/ratings.json` to the clone's
   `data/ratings.json`, then commit and push only that file.  The scraped CSVs never
   go into `wangsix/is-it-real`.
3. `.nojekyll` makes Pages serve the files as they are.  (In `nba_stabilization`,
   `site/data/` is ignored by the root `.gitignore`; `wangsix/is-it-real` has no such
   rule, so it tracks `data/ratings.json`.)

## Roadmap

Done: **Today** view (was Overview), the default for a first visit.  Written from the data on
every load, so it follows each `nba-stab update` with no extra step.  It always uses Current form
with the Continuity prior and Net Rtg.  The headline gives the answer: before game 5 "too early to
tell"; to game 40 the surprise with the largest (guess − expected)/SD on each side whose start
"looks real" (≥ 1), e.g. "12 games in: MIN's hot start and CHO's cold one look real"; from game 41
the same as "really is better / worse than expected".  Then one chart with every team: a band for
the 68% range, coloured (with ▲▼) on the starts that look real, a thin arrow from the expected
value to the best guess and a dotted line on to this season's value.  The cards and the share images
draw the same marks on the same axis, which covers only these values.  The Teams, Players and Lab
charts draw the same marks too (`rowMark` in `index.html`), with last season's value in place of
the expected one and a thin line for the 95% range.  On every page the band is coloured when the
range excludes the arrow's start: green toward better, red toward worse; where neither is
better, green for higher and red for lower (Today keeps its "looks real" test and Players its p ≥ 90%).  On the By stat chart and the
team page a "Compare with" switch (`state.cmp`) selects the start: the league average, or last
season's value moved by the league-wide change.  `verdict(st, r, state.cmp)` gives the label and
the band's colour for either.  The switch must not move the chart: legend labels that depend on it
hold the space of both choices (`B2`), and the team page's label column is as wide as the widest
label of either choice (the hidden `.sizer` in its header).

Text on the rank page is short and gives the conclusion: one idea per sentence, simple words, the
same term for the same thing.  Formulas, definitions and back-tests belong in `explainer.html`,
and the page links to it.  Then up to three hot and
three cold surprise cards (|raw − expected| ≥ one sampling SD, largest first), a card for a
chosen team, a signal meter n/(n+k) for seven stats at the median games played (shown as
skill % · luck %), and a Players count.  Each card gives the expected value (`P mean`), the
start, the best guess with its 68% range, the share of the gap the guess keeps ((guess −
expected)/gap, opponent term included, so the sentence adds up), and a label from (guess −
expected)/SD: ≥ 2 "clearly real", ≥ 1 "likely real", otherwise "too early to tell".  The same
three words (clearly, likely, too early / can't tell yet) are used on the team pages and the
Players view.  Checked on 2025-26 as of games 10, 20 and
41: 17 of the 18 surprise cards moved past the expectation over the rest of the season in the
direction the card said (the continuity fit includes that season, so this is not a clean
back-test).

The charts in `explainer.html` are drawn by its script in real pixels: the viewBox is as wide as
the figure (720 at most), so a 12px label is 12px on a phone too.  Each chart has a narrow layout
below its own width limit (`chartW`, `narrow`), and all of them are drawn again when the width or
the language changes (`drawCharts`).

Done: **Tour** (`#tour/TEAM`), three steps with one team's Net Rtg, for a first visit.  It is a
view without a tab: the header links to it, and Today offers it in one line until it has been
opened or dismissed (`tourSeen` in the saved state).  Step 1 gives the expected value and this
season's and asks for a guess of the true level on a slider.  Step 2 shows the best guess and its
68% range with the Today marks, next to that guess.  Step 3 is a games slider: the weight on this
season is n/(n+K) with the team's own K (from `P w`: K = g·(1 − w)/w), drawn as the same marks at
n games, and the signal meter for the seven stats at n games.  Step 3 is the season-average
shrinkage without the opponent term, so at today's games it differs a little from the page's best
guess; the step says so.  The guess and the step are not saved.

Done: **Funnel** view.  Each team's raw value against games played (√ scale), with
95% and 99.8% noise bands (league average ± z·σ_e/√n) and a count of teams outside
the bands against the count that chance gives.  It uses the current data contract.

Done: **Players** view.  Which player changes from last season are real: one row per
player and stat with last season, this season so far, the estimate with its 68% and 95%
range, Δ ± SD and p; filters by stat, team and name, and a count on the Today page.  The list
is in order of p (most certain first), and the count line says so.  A Sort control (`state.psort`,
`P_SORTS`) offers largest change (|Δ| / the stat's spread between players), player and stat; one
player's stats always come in the fixed stat order.  Uses the
`players` block.

Done: **Date control and trend chart.**  `?asof=YYYY-MM-DD` shows the whole page as of a
past date: the page then loads `data/history/<date>.json` in place of `ratings.json`, and
a line under the header says so.  A change of date loads the page again (the data is read
once per load); the date is in the address, not in the saved settings.  The control in
the header (previous / next game day, a date field, Latest) appears when
`data/history/index.json` exists.  A snapshot is what the current model says with the
games through that date (`nba-stab export --as-of`), not what the site showed that day;
the rosters and this season's player names and ages are not dated.  The team page has a
trend chart: for one stat (Net Rtg at first), the estimate and its 68% band, the raw
value, the pre-season expectation and the league average against the date, under the
chosen prior and model, from `data/trend/<stat>.json`.  A click on a day opens the site
as of that day.  The single-file build has neither.

Next, in this order:

1. **Bump chart.**  Each team's rank by estimated Net Rtg after each game day, as a view
   in the Lab.  Uses the trend files; useful from about game 20.
2. **Calibration page.**  How well the estimates at games 10, 20 and 41 predicted
   the rest of past seasons, and the coverage of the 68% / 95% ranges.  Most of the
   back-test code exists.
3. **Rest-of-season projection and seeding odds.**  Simulate the remaining schedule
   from the estimates and their uncertainty: expected wins with a range, a 30 × seed
   probability heatmap, remaining strength of schedule.  Needs the remaining schedule
   (`br_games.csv` has played games only), a win-probability model, and the
   conference, play-in and tie-break rules.  Useful from about game 20.
4. **Recent-stretch check** ("slump" / "surge"; team page).  Not started.  It answers one
   question: is a team's recent run of games more than luck?  For a recent window of w games
   against all earlier games it gives three numbers:
   - the swing in noise units: (recent − earlier) / (σ_e · √(1/w + 1/n_earlier));
   - how common a swing that large was at the same game count in past seasons;
   - what to expect: about 7 % of the swing, added to the page's estimate.

   Evidence (Net Rtg, the eight 82-game seasons 2015-16 … 2024-25, 240 team-seasons,
   checkpoints every 4 games from game 20 to 66, target = the next 15 games):

   | recent window | SD of the swing | from noise alone | share that carries on (95 %) | beyond 2 noise SDs |
   |---|---|---|---|---|
   | 5 games | 7.0 | 6.8 | 6 % (4 to 7) | 5.5 % |
   | 8 games | 5.9 | 5.7 | 8 % (5 to 11) | 5.2 % |
   | 10 games | 5.6 | 5.3 | 8 % (5 to 11) | 5.9 % |
   | 15 games | 5.0 | 4.7 | 7 % (2 to 13) | 6.9 % |

   "Share that carries on" is the slope of (next 15 − all games so far) on (recent − earlier),
   with seasons resampled for the interval.  Noise alone puts 5 % of swings beyond 2 SDs.  At
   game 21 a game in the last 8 counted 0.92 times a game in the first 13 for the rest of the
   season (95 % 0.51 to 1.48).  So a stretch is almost all noise, which agrees with the fitted
   drift (half-life of a game's weight: 22 games).

   Worked example, Boston through 2026-12-02: first 13 games +13.7, last 8 games +2.2 (3–5,
   four losses by 4 points or fewer).  Swing −11.5 = 1.8 noise SDs; 8 % of teams had a swing
   that large at game 21; expected carry-over about −0.8.  The page's estimate was +6.8 under
   both the season-average and the current-form model.

   Rules for the feature:
   - The window is fixed (for example the last 8 or 10 games), never chosen to fit the story.
     A window picked after the fact overstates the swing.
   - The wording is "no evidence yet that this is more than luck", not "nothing changed".  An
     8-game stretch must differ by about 13 points per 100 to pass 2 SDs, so a real change of
     a few points cannot be seen.
   - Known causes (injury, trade) are outside the check.  Point to the Full strength model.
   - Per stat: 3PAr and Pace can show a real change in a few games; 3PT% almost never does.
     The table above is for Net Rtg only.

   To do, in this order:
   1. Move the back-test into the package (a `nba-stab` command or a test that pins the
      table).  The numbers above came from one-off scripts and are not in the repository.
   2. Repeat it for the other stats, and for a fixed window as the only choice.
   3. Add what the page needs to `ratings.json`: the recent-window value and the earlier
      value per team and stat.
   4. Draw it on the team page.  An earlier offer to build it was declined on 2026-12-04:
      ask before starting.

Tested and dropped (see the main README):

- **A k-game moving window as the estimate** (for example 9 games for Net Rtg because
  k ≈ 9).  k is the weight of the prior, not a window length.  Against the Net Rtg of the next
  10 games (2015-16 … 2024-25, checkpoints from game 40), the error falls as the window grows:
  raw 7.72 / 6.67 / 6.04 / 5.69 / 5.49 for 5 / 9 / 15 / 25 / 40 games and 5.40 for all games
  so far; shrunk by n/(n+k) 6.02 / 5.82 / 5.63 / 5.48 / 5.40 and 5.35.  The change from one
  9-game window to the next has SD 6.8; noise alone gives 6.6.

- **Home/away term.**  No measurable gain in 2016–2025.  (The opponent term is on
  the page for Net Rtg, 1 to 2 % lower squared error, and for Pace, 3 to 6 %.  The older oracle adjustment at
  full weight showed no gain.)
- **Luck-adjusted ratings** (opponents' 3PT% and FT% set to the league average).
  They predict the rest of the season worse than the raw ratings at all N.

## Data and trademarks

- The box scores come from Basketball-Reference.com (Sports Reference LLC), credited in
  each page's footer.  The scraped box scores are not in `wangsix/is-it-real`;
  `data/ratings.json` holds season-level values computed from them.
- No NBA or team logos (they need a licence from NBA Properties): the pages use team
  abbreviations and say that the site is not affiliated with the NBA.
- Privacy: `explainer.html#privacy` says what the site and its two services (GitHub Pages,
  GoatCounter) record; the rank page's footer links to it.  Keep it true when a service, a
  stored setting or an outside resource is added.  The pages load nothing from another site
  but the GoatCounter script.
