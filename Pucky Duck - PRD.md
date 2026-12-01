# Pucky Duck — Product Requirements Document

## Summary

Pucky Duck tracks NHL player and team stats through the season and generates two fun facts for every NHL game. The first fact comes out before the game and the second after it. Each fact is written in a stats-broadcaster voice and reads as a ready-to-post social media caption. The bar for every fact: fun enough to share, provably accurate, and readable in a few seconds.

- **Product:** a dashboard showing the day's games. Clicking a game shows both teams' records and that game's fun facts. A trend tracker shows each player's season pace for goals, assists and points. The app will be hosted publicly, with optional Google sign-in.
- **Team focus:** each user marks their own favourite team (default: Ottawa Senators). It gets its own dashboard panel with one extra fact, on top of the two facts per game.
- **Core rule:** every fact is computed in code and traced to exact NHL `game_id`s. An LLM only rewrites the wording, in plain text with no emoji or hashtags.

## Brand and mascot

The app is called Pucky Duck. Its logo is an original cartoon duck that wears a jersey in the user's favourite team's colours and delivers every fun fact in a speech bubble.

- **Jersey:** the duck's jersey switches to the favourite team as soon as the user changes it. Signed-out visitors see the default, Ottawa (OTT).
- **Jersey design:** team colours plus the team's three-letter code. No official NHL or team logos, crests or wordmarks.
- **Fact delivery:** on fact cards and in the favourite team panel, the duck appears beside a speech bubble containing the fact. It wears the favourite team's jersey everywhere, including on other teams' games.
- **One drawing, 32 colourways:** the duck is a single SVG with colour variables for the jersey. Each team's colours are stored as data, so no team needs a separate drawing.
- **Copying:** the copy button copies only the fact text, never the duck.
- **Accessibility:** the speech bubble holds real text, not an image, and the duck has alt text (e.g. "Pucky Duck in an Ottawa jersey").
- **Originality:** the duck must be clearly distinct from the Anaheim Ducks' marks and any existing cartoon duck character.

## Problem

Stat sites show the numbers but not the story, so fans and social media posters research trivia by hand. That's slow and easy to get wrong. AI-written sports trivia often states "facts" that aren't true. This app produces game-day facts that are ready to post and traceable to the games behind them.

## Goals and success metrics

| Goal | Metric | Target |
| --- | --- | --- |
| Every game covered | Games with a pregame fact published before puck drop | 100% |
| Fast postgame facts | Time from final horn to published postgame fact | 45 minutes or less |
| Accurate facts | Published facts later found to be wrong | 0; every fact links to its `game_id`s |
| Posts people use | Copy-button clicks per fact, plus the owner's thumbs-up/down rating | Set a baseline in the first month |
| Free to run | Monthly hosting cost | $0 |

## Non-goals

- Live in-game facts. Facts are pregame and postgame only.
- Posting to social media automatically. Users copy facts by hand.
- Making money, ads or paid tiers.
- Preseason games, and leagues other than the NHL.
- Fantasy or betting projections.
- A native mobile app (v1 is a responsive web dashboard).
- Minute-level windows and all-time "first ever" facts. These are planned for v2.

## Users

- **Fan (signed out):** browses the day's games, team records, facts and player trends.
- **Fan (signed in with Google):** everything above, plus a saved favourite team with its own panel and daily fact.
- **Social media poster:** copies facts into posts and checks the sources before posting.
- **Owner (admin):** monitors the scheduled jobs and can hide a fact that turns out to be wrong.

## User stories

| ID | User story | Acceptance criteria | Priority |
| --- | --- | --- | --- |
| US-1 | As a fan, I want to see today's games and both teams' records. | Dashboard lists every NHL game for the date, with status, start time (ET) and records | P0 |
| US-2 | As a fan, I want a pregame fact for every game. | Each game has a pregame fact before puck drop | P0 |
| US-3 | As a fan, I want a postgame fact soon after each game. | Postgame fact appears within 45 minutes of the final | P0 |
| US-4 | As a poster, I want to copy a fact as a ready-to-post caption. | One-click copy; plain text, no emoji or hashtags, about 280 characters max | P0 |
| US-5 | As a poster, I want to check what a fact is based on before I post it. | "Source" link shows the fact record, its stats and its `game_id`s | P0 |
| US-6 | As a signed-in fan, I want to save a favourite team. | Google sign-in; the choice persists across devices; signed-out visitors see OTT | P1 |
| US-7 | As a fan, I want a daily fact about my favourite team. | Panel shows one extra fact a day that doesn't repeat that game's two facts | P1 |
| US-8 | As a fan, I want to see a player's season pace. | Trend tracker shows goals, assists and points pace, projection and last-10 form | P1 |
| US-9 | As a fan, I want to look back at past days. | Date navigation shows earlier days' games and facts | P1 |
| US-10 | As a fan, I want a goalie fact once the starter is confirmed. | Goalie update appears before puck drop when a starter is confirmed | P2 |
| US-11 | As the owner, I want to hide a wrong fact. | Admin action unpublishes a fact; the template fallback or the next-best fact replaces it | P1 |

The sections below give the detailed spec behind these stories.

## Scope and phasing

Version 1 covers the current NHL regular season, with fact windows measured in games and calendar days. Version 2 adds minute-level windows and all-time "first ever" facts.

| Capability | v1 | v2 |
| --- | --- | --- |
| Season coverage | Current season (2026-27) | All-time history |
| "Within x" windows | Games, calendar days | Adds minutes within a game (needs play-by-play) |
| "First" facts | First this season | First ever |
| Career milestones | Career totals from the player landing endpoint | Same |
| Game types | Regular season and playoffs (no preseason) | Same |

## Fact catalog

Version 1 has five fact categories, and they cover both skaters and goalies. Facts can be compared within the league, a team, a nationality, a position or the rookie class. The examples below use made-up numbers.

| Category | Pregame example | Postgame example | Data needed |
| --- | --- | --- | --- |
| Firsts | — | "Tim Stützle is the first German-born player to reach 20 points this season." | Game logs + birth country |
| Streaks | "Brady Tkachuk brings a 7-game point streak into tonight, the longest active run in the NHL." | "Linus Ullmark has won 5 straight starts, a season high for the Sens." | Game logs (skater + goalie) |
| Trends | "Drake Batherson has 9 points in his last 5 games, more than double his season pace." | "Jake Sanderson logged 26:40, his most ice time this season." | Game logs, rolling windows |
| Milestones | "Thomas Chabot plays his 600th NHL game tonight, against Toronto." / "Batherson is 2 goals away from 150." | "With that assist, Claude Giroux reached 1,100 career points." | Career totals (player landing) + game counts |
| Head-to-head | "Stützle has 14 points in his last 8 games vs. Montreal." / "Ullmark is 6-1-0 lifetime against Buffalo." | "Ottawa has won 4 straight at Scotiabank Arena." | Player game logs filtered by opponent, team schedule history |

**Fact window types (v1):**

- **Within N games:** "first Canadian to score 3 goals within his first 4 games"
- **Within a calendar window:** "most goals by a Senator in November"
- **v2 only, within N minutes of a game:** "two goals 38 seconds apart". This needs play-by-play goal times.

## Fact rules

Every game gets two core facts, plus a goalie update when the starter is confirmed. The pregame fact looks ahead and the postgame fact sums up what happened.

1. **Pregame fact:** a player or goalie to watch in that matchup. Examples: an active streak, a milestone game or a milestone within reach, a hot trend, a strong head-to-head record. It must involve a player on one of the two teams. Goalie facts use the projected starter, based on each team's recent start pattern, and are labelled "projected starter." Once the starter is confirmed, a second goalie fact is added closer to game time. If the confirmed starter differs from the projection, the projected fact is hidden.
2. **Postgame fact:** a fact the game just produced. Examples: a first, a milestone reached, a streak extended or snapped, a season or career high. It must cite that game's `game_id`.
3. **Ties:** shown, not hidden. For example, "tied with Kyle Connor for the longest active streak (7 games)".
4. **Minimum group size:** a nationality or other group needs at least 5 active players before a "first \[group\]" fact counts. The threshold can be configured.
5. **Ranking:** candidate facts are scored by rarity, recency and group size. The top-scoring candidate is chosen, and the same player can't appear in both facts for one game.
6. **Favourite team boost:** when the favourite team plays, its players get a ranking boost. At least one of that game's two facts features a player from that team.
7. **Fallback:** if no candidate clears the threshold, use the best team-level fact, such as a record or a head-to-head streak. A game never ends up with zero facts.
8. **Variety:** feature the same player at most two games in a row, and don't use the same fact category in a team's back-to-back games.
9. **Boring filter:** drop facts whose group is too broad to be notable (e.g. "one of 200 players with 10 points"), or whose milestone is routine for that player.
10. **Minimum samples:** season long trend facts need at least 6 games played, and head-to-head facts need at least 3 games against that opponent. Small samples make shaky claims.
11. **Definitions:** nationality means birth country, so facts say "Canadian-born", not "Canadian". Regular-season and playoff stats are counted separately. In v1, with no all-time data, no fact may say "first ever" or "record".

**Favourite team fact:** the dashboard shows one extra fact a day about the favourite team.

- **Game days:** a team-level fact about tonight's game, such as a record against the opponent or a streak on the line. It must not repeat either of the game's two facts.
- **Days off:** a team or player trend, such as "Ottawa is 8-2-0 in its last 10" or a player's scoring pace.
- **After the game:** once the favourite team's game is final, its postgame refresh replaces the fact with one about the result.
- **Traceability:** the same rules as every other fact. It's computed in code and tied to `game_id`s.

## Dashboard

The dashboard opens on today's games. Clicking a game opens its detail view.

- **Games of the day:** each game shows matchup, start time (ET) and status (scheduled, live, final). Final games also show the score. The favourite team's game is pinned to the top.
- **Date navigation:** move back to past days to see their postgame facts, and forward to tomorrow once its pregame facts exist.
- **Game detail:** both teams' records (W-L-OTL, points, standing, last-10 record, current streak), the pregame fact, and the postgame fact once the game is final.
- **Fact cards:** said by Pucky Duck in a speech bubble and written as a social post, with a copy button (facts are posted to social by hand) and a "source" link that shows the game IDs and stats behind the fact.

**Favourite team panel:** a fixed panel at the top of the dashboard, with Pucky Duck in that team's jersey.

- **Setting:** pick the favourite team from a team selector (default OTT). Each user picks their own, saved to their account, using Google sign-in. Anyone can view the whole dashboard without signing in. Signed-out visitors just can't save a favourite team, and they see the default (OTT).
- **Panel contents:** team record, standing, next game, and the favourite team fact of the day.

### Trend tracker

The trend tracker shows each player's season pace for goals, assists and points. It defaults to the favourite team's roster, and any NHL player can be searched.

- **Pace numbers:** for each stat, the current total, games played, per-game rate and projected season total.
- **Pace chart:** a cumulative line for each stat across the season, with a dashed line projecting the current pace to the end of the season.
- **Recent form:** the last-10-game rate compared with the season rate, so you can see whether a player is heating up or cooling off.
- **Benchmarks:** markers for round numbers (20, 30, 40 goals; 50, 75, 100 points) and the player's career-best season.
- **Sorting:** sort a team's players by projected goals, assists or points.

Projected season total = current total + (per-game rate × team games remaining). Games a player misses lower the projection until he returns.

## Generation schedule

Facts are generated by two separate jobs. Each game gets its own postgame refresh when it ends. Pregame facts for the day come from one morning batch.

**Postgame refresh (one per game):**

1. **Detect final:** during game windows, a check runs every 10 minutes and picks up each game once it's final.
2. **Wait for corrections:** wait 30 minutes, because stat corrections often land right after a game.
3. **Ingest:** pull that game's box score and the game logs for both rosters, then refresh standings.
4. **Generate:** compute the game's postgame fact. If the game involves the favourite team, also replace the favourite team fact.
5. **Publish:** write the fact to the database and update the trend tracker data for both teams.

**Pregame batch (once a day):**

1. **When it runs:** each morning at 10:00 ET, or 2 hours before the first puck drop if that's earlier (weekend matinees).
2. **Re-check yesterday:** re-pull yesterday's box scores. Recompute any postgame fact whose stats changed overnight.
3. **Ingest:** pull the day's schedule, standings, rosters and career totals.
4. **Generate:** create one pregame fact per game, plus the favourite team fact of the day.
5. **Publish:** write the facts to the database.

**Goalie update (per game, closer to game time):** about 90 minutes before each puck drop, check whether the starting goalies are confirmed. If they are, add the second goalie fact and hide any projected fact that named the wrong goalie. If no starter is confirmed by puck drop, skip the update.

**Edge cases:** postponed games skip their postgame refresh. Late West Coast games still count toward the NHL game date they were scheduled on.

## Accuracy and traceability

No fact gets published unless it's computed in code and backed by stored evidence. The LLM's only job is the wording.

- **Fact record:** each fact stores its type, players, numbers, comparison group, the `game_id`s it relies on (the triggering game plus any supporting games), and the date it was computed.
- **Template first:** a code template turns each fact record into a plain sentence. That sentence is the fallback if the LLM step fails.
- **LLM rewrite:** the LLM gets only the fact record and the template sentence, and returns a broadcaster-style social post (about 280 characters max).
- **Validation:** check every number and name in the LLM's output against the fact record. If anything was added or changed, discard the rewrite and publish the template sentence.
- **Audit:** the dashboard's "source" link opens the fact record and its game IDs.

**Writing rules (so facts read in a few seconds):**

- Lead with the player's name and the one number that matters.
- One fact per post, with one piece of context that makes it impressive: "first this season", "most since October", "longest active streak".
- Write stats as words ("goals", not "G"), numbers as digits, and no hedging.
- Templates follow the same rules, so the fallback sentence reads well too.

## Non-functional requirements

| Area | Requirement |
| --- | --- |
| Accuracy | 100% of facts trace to stored stats and `game_id`s; LLM output passes validation or falls back to the template sentence |
| Freshness | Pregame facts by 10:00 ET (or 2 hours before the first game); postgame facts within 45 minutes of the final |
| Reliability | Jobs can safely re-run without duplicating facts; a failed postgame run is picked up by the next 10-minute run; failed workflows send an email alert |
| Performance | Dashboard first load under 2 seconds on a typical connection |
| Cost | $0 a month on free tiers (Vercel Hobby, Supabase Free, GitHub Actions) |
| Privacy and security | Store only the Google account ID, email and favourite team; row-level security on user data; API keys kept in environment secrets |
| Data etiquette | Cache NHL API responses and throttle requests; credit MoneyPuck wherever its data is used |
| Branding | Show a "not affiliated with the NHL" notice; Pucky Duck is an original mascot whose jerseys use only team colours and three-letter codes, never official logos, crests or wordmarks |
| Accessibility | WCAG 2.1 AA colour contrast and full keyboard navigation |

## Data sources

The NHL's own free APIs cover everything v1 needs. The NHL Records API and MoneyPuck are the best free sources for adding history in v2. Sportradar is the only official, documented source, but it's paid.

| Source | What it gives us | Cost / terms | Use |
| --- | --- | --- | --- |
| [NHL Web API](https://github.com/Zmalski/NHL-API-Reference) (api-web.nhle.com) | Schedule, scores, standings, rosters, player landing (career totals, birth country), game logs, box scores, play-by-play | Free, no key. Undocumented, so it can change without notice | v1 core |
| [NHL Stats REST API](https://github.com/jakubsvobodacz/nhl-api-client) (api.nhle.com/stats/rest) | Filterable stat tables across seasons; draft data | Free, no key, undocumented | v1 leaderboards, v2 history |
| [NHL Records API](https://git.unsupervised.ca/Gitlab/nhlapi/src/branch/master/records-api.md) (records.nhl.com/site/api) | Franchise records, head-to-head all-time records, milestones, draft history | Free, undocumented | Head-to-head, v2 "first ever" |
| [NHL EDGE](https://www.nhl.com/news/nhl-edge-launches-website-for-puck-and-player-tracking-data) (api-web.nhle.com/v1/edge/…) | Skating speed, shot speed, distance, zone time; data from 2021-22 on | Free, undocumented endpoints | Optional "fastest skater" facts |
| [MoneyPuck](https://moneypuck.com/data.htm) | Downloadable CSVs: shot-level data from 2007-08 on with expected goals, game-level skater and goalie data, player bios | Free for non-commercial use, credit required, no scraping beyond the listed files | v2 history, xG facts |
| [Sportradar NHL API](https://developer.sportradar.com/ice-hockey/docs/nhl-overview) | Official NHL data partner; documented and stable | Paid; free trial available | Only if this goes commercial |
| [SportsDataIO](https://sportsdata.io/developers/apis) | Documented NHL feeds | Paid; the free trial returns scrambled data | Not recommended |
| [Hockey-Reference](https://www.sports-reference.com/data_use.html) | Most complete all-time history | Terms forbid building tools on scraped data | Manual fact-checking only |

The NHL APIs have no published rate limit. Cache responses and space requests out. The app will be hosted publicly, so MoneyPuck data is only allowed while the app stays non-commercial, with credit shown.

## Architecture and hosting

Vercel hosts the dashboard and sign-in. The scheduled Python jobs and the database run elsewhere, because Vercel's free Hobby plan can't run them. The app is non-commercial, which fits Vercel Hobby, the free database tiers and MoneyPuck's terms.

| Part | Where | Why |
| --- | --- | --- |
| Dashboard (Next.js) | Vercel Hobby (free) | Good fit for a frontend; the free plan covers non-commercial projects |
| Database + user favourites | Supabase (free tier): Postgres + Supabase Auth with Google sign-in | Vercel functions have no persistent disk, so a local DuckDB file won't survive between runs. Supabase Auth ties each favourite team to a user account, and row-level security stops users from editing each other's favourites. The free tier gives 500 MB across 2 projects (dev and prod); the daily jobs keep it active, so it won't hit Supabase's inactivity pause |
| Pregame batch, postgame refreshes, goalie updates (Python) | GitHub Actions scheduled workflows | Vercel Hobby cron runs at most once a day, can fire anywhere within the scheduled hour, and functions stop after 5 minutes |

**Postgame trigger:** instead of a separate timer per game, a workflow runs every 10 minutes during game windows (about noon–2 a.m. ET). Each run processes any game that went final at least 30 minutes earlier and hasn't been processed yet.

Vercel Pro ($20 a month) would allow minute-level cron, but its functions still have time limits. Running the jobs on GitHub Actions avoids paying for Pro.

## Milestones

The v1 build runs in seven milestones, each usable on its own, and v2 follows. No dates are set yet.

1. **Data pipeline:** ingest the schedule, rosters, game logs, standings and career totals into Supabase.
2. **Fact engine:** detectors for the five fact categories, plus templates, ranking and validation. Tested against last season's data.
3. **Scheduling:** GitHub Actions workflows for the pregame batch, the 10-minute postgame run and the goalie update.
4. **Dashboard:** games of the day, game detail, Pucky Duck mascot and speech-bubble fact cards with copy and source links, and date navigation.
5. **Accounts:** Google sign-in, saved favourite team, the favourite team panel and its daily fact, and the duck's jersey switching with the favourite team.
6. **Trend tracker:** pace numbers, pace chart, recent form and benchmarks.
7. **Launch:** LLM rewrite with validation, the admin hide action, and deployment to Vercel.
8. **v2:** play-by-play minute windows, all-time "first ever" facts, and storage for history.

## Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| The NHL changes its undocumented API | Ingestion breaks and facts stop | Keep all parsing in one client; test the response shape on every run; alert on failure |
| A wrong fact gets published | Lost trust; a wrong post goes out | Facts are computed in code; LLM output is validated; source link; morning re-check of stats; admin hide |
| Free-tier limits change (Vercel, Supabase, GitHub Actions) | Cost or downtime | Stay portable: plain Postgres and standalone Python jobs |
| GitHub Actions scheduled runs are delayed under load | Postgame facts arrive late | The 10-minute run catches up on any missed games |
| The starting goalie is unknown or changes late | A goalie fact names the wrong player | "Projected starter" label; hide the fact if the confirmed starter differs |
| v2 history outgrows the 500 MB free tier | Storage limit reached | Decide between Supabase, MotherDuck or look into others |
