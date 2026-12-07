# IMD PICKS — Stage 2 markets specialist

**Tier 3** · 14 events · stage 2 of 3 · all times UTC. Team-market prices were retrieved on 2026-12-07 at 22:01:21 UTC. The feed did not give an effective quote timestamp. UFC times identify card segments. [Stage 1 statistics and source trail](specialist-stats.md)

**How to read this report.** Stage 1 supplies forecast probabilities, scenario ranges and confidence grades. Probability is the estimated chance of a full win, confidence grades the evidence and model fit, and the range shows sensitivity to the tested assumptions. The two forecasts at each event cover distinct markets and can be correlated. Team prices pair both outcomes for the same DraftKings market, full-game period and line within the same ESPN record. Opening prices are ESPN’s open fields and latest prices are its pregame close fields at retrieval. The records give the two endpoints, with opening timestamps and intermediate updates unavailable. The public feed shows prices and selection links. The direct DraftKings checks left live price, bet-slip availability and applicable jurisdiction unconfirmed.

**Prices and grading.** Quote cells show American odds / decimal odds / raw implied probability (1/d). For normal two-state settlement, EV = p × d − 1. For a push or split settlement, net EV = P(win) × (d−1) + P(half win) × (d−1)/2 − P(half loss)/2 − P(loss). A push contributes zero. Dallas +6 is the only modeled push market. EV uses displayed Stage 1 probabilities, so rounding can move results by a tenth of a percentage point. A price screen is HIGH PROBABILITY with p ≥ 65% and EV ≥ +1%, BEST VALUE with p ≥ 40% and EV ≥ +3%, and NO BET otherwise. HIGH PROBABILITY takes precedence. All event verdicts are **NO BET** at this checkpoint because live availability is unconfirmed. Price screens are conditional estimates. [DraftKings general settlement rules](https://sportsbook.draftkings.com/help/general-betting-rules/general-rules?intendedSiteExp=US-SB)

**Settlement by league.** The full-game NHL markets include overtime and count one goal for the shootout winner in the final score and total. Washington −1.5 requires a win by at least two. The NFL and NBA full-game totals and spreads include overtime. Dallas +6 pushes on a six-point Seattle win, with model probabilities of 58.7% win, 3.4% push and 37.9% loss. Half-point lines cannot push on the score. DraftKings’ MMA distance rule requires the full scheduled rounds and voids the distance market on a technical decision. No contests generally void unless the outcome has already been determined. A two-way winner draw pushes under the general rules. The exact method field, any DQ treatment and the actual UFC offer rules remain unverified. [DraftKings hockey rules](https://sportsbook.draftkings.com/es/help/sport-rules/hockey) · [Football rules](https://sportsbook.draftkings.com/help/sport-rules/football?intendedSiteExp=US-OR-SA) · [Basketball rules](https://sportsbook.draftkings.com/help/sport-rules/basketball?intendedSiteExp=US-OH-SA) · [MMA rules](https://sportsbook.draftkings.com/help/sport-rules/mma)

**UFC reference quotes.** The public Fuseki board displayed both winner prices in the same card view on December 7, labeled the feed “DraftKings +1,” and gave no book or effective timestamp for the individual quotes. The pairs below are reference observations with raw implied probabilities. Comparable same-book pairs, opener movement and exact distance or method prices were **not observed**. EV is withheld for UFC. [Fuseki UFC odds board](https://fuseki.app/odds)

## UFC

### 1. Charles Oliveira vs Diego Lopes

**2026-12-13 02:00 UTC** · ESPN 401913649 · 5 rounds per public fallback · **NO BET**. **Evidence.** Oliveira has 17 UFC submission wins and defeated Max Holloway over five rounds in March, while Lopes brings recent stoppages of Steve Garcia and Jean Silva. **Limitation.** Lopes is making his UFC lightweight debut after facing elite featherweight opposition, so his durability against Oliveira's control at this weight is unknown. [UFC fight week guide, 21:56 UTC](https://www.ufc.com/ufc-335-fight-week-guide) · [UFC Stats-derived matchup, 21:56 UTC](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

| Forecast | Full-win p and range | Confidence | Matched book price |
|---|---|---|---|
| Primary · Fight does not go the distance | 70% [59–79%] | MODERATE | not observed |
| Alternative · Oliveira to win | 60% [51–68%] | LOW | not observed |

**Winner reference** · Oliveira −148 / 1.6757 / 59.7% · Lopes +124 / 2.2400 / 44.6%.

### 2. Brandon Moreno vs Charles Johnson

**2026-12-13 02:00 UTC** · ESPN 401913651 · 3 rounds per public fallback · **NO BET**. **Evidence.** Moreno edged Joseph Morales by split decision in 2026 and has the historical takedown edge, while Johnson's KO of common opponent Lone'er Kavanagh tempers an edge for Moreno after Moreno lost to Kavanagh. **Limitation.** The common-opponent fights were separate camps and formats, and Johnson's 2026 submission win and submission loss show credible stoppage paths. [UFC preview, 21:56 UTC](https://jp.ufc.com/news/fight-fight-preview-ufc-335-oliveira-vs-lopes) · [Dated bout results, 21:56 UTC](https://www.truecontendermma.com/en/events/ufc-335) · [UFC Stats-derived matchup, 21:56 UTC](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

| Forecast | Full-win p and range | Confidence | Matched book price |
|---|---|---|---|
| Primary · Fight goes the distance, assuming three rounds | 61% [50–70%] | MODERATE | not observed |
| Alternative · Moreno to win | 54% [45–62%] | LOW | not observed |

**Winner reference** · Moreno −238 / 1.4202 / 70.4% · Johnson +195 / 2.9500 / 33.9%.

### 3. Sergei Pavlovich vs Alex Pereira

**2026-12-13 02:00 UTC** · ESPN 401928327 · 5 rounds per public fallback · **NO BET**. **Evidence.** Pavlovich stopped Tallison Teixeira, and the two fighters recorded 15 UFC KO/TKO wins between them in the career extract. **Limitation.** Pereira's 2026 heavyweight defeat came against Ciryl Gane, a different opponent from Pavlovich, and much of Pereira's career sample comes from lighter weight classes. [UFC matchup announcement, 21:56 UTC](https://www.ufc.com/news/oliveira-defends-bmf-title-against-lopes-pereira-faces-pavlovich-at-ufc-335) · [UFC recent wins, 21:56 UTC](https://www.youtube.com/watch?v=ngkbFZZMmp8) · [Gane result, 21:56 UTC](https://apnews.com/article/82b8e51b557af2d54050d3ef9a069560) · [Five-round report, 21:56 UTC](https://www.mmafighting.com/ufc/513609/alex-pereira-faces-sergei-pavlovich-in-5-round-co-main-event-at-ufc-335) · [UFC Stats-derived matchup, 21:56 UTC](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

| Forecast | Full-win p and range | Confidence | Matched book price |
|---|---|---|---|
| Primary · Fight does not go the distance, assuming five rounds | 75% [64–84%] | MODERATE | not observed |
| Alternative · Pavlovich to win | 54% [44–65%] | LOW | not observed |

**Winner reference** · Pavlovich −218 / 1.4587 / 68.6% · Pereira +180 / 2.8000 / 35.7%.

### 4. Junior Tafa vs Quentin Pasley

**2026-12-13 00:00 UTC** · ESPN 401930356 · 3 rounds per public fallback · **NO BET**. **Evidence.** Eight of Tafa's nine UFC bouts ended by stoppage, and Pasley stopped Arlind Berisha on Contender Series before his UFC debut. **Limitation.** Pasley's 4–0 record is against a different level of opposition, and UFC listings disagreed about the card segment. [December 7 UFC card and times, 21:56 UTC](https://www.ufc.com/news/how-watch-and-stream-ufc) · [UFC fight preview, 21:56 UTC](https://us.ufcespanol.com/news/fight-fight-preview-ufc-335-oliveira-vs-lopes) · [UFC Stats-derived matchup, 21:56 UTC](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

| Forecast | Full-win p and range | Confidence | Matched book price |
|---|---|---|---|
| Primary · Fight does not go the distance, assuming three rounds | 72% [58–82%] | LOW | not observed |
| Alternative · Pasley to win | 60% [46–71%] | LOW | not observed |

**Winner reference** · Tafa +285 / 3.8500 / 26.0% · Pasley −360 / 1.2778 / 78.3%.

### 5. Kyler Phillips vs Ethyn Ewing

**2026-12-13 00:00 UTC** · ESPN 401936138 · 3 rounds per public fallback · **NO BET**. **Evidence.** Eight of Phillips's ten UFC bouts reached a decision, while Ewing beat Malcolm Wellmaker and then stopped Rafael Estevam in round three. **Limitation.** Ewing's takedown defense and pace come from two UFC bouts, and Phillips's skid includes more experienced opposition such as Rob Font and Charles Jourdain. [December 7 UFC card and times, 21:56 UTC](https://www.ufc.com/news/how-watch-and-stream-ufc) · [UFC 2026 fight history summary, 21:56 UTC](https://www.ufc.com/news/10-exciting-doubleheader-close-out-2026) · [UFC Stats-derived matchup, 21:56 UTC](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

| Forecast | Full-win p and range | Confidence | Matched book price |
|---|---|---|---|
| Primary · Fight goes the distance, assuming three rounds | 65% [53–74%] | MODERATE | not observed |
| Alternative · Ewing to win | 55% [45–64%] | LOW | not observed |

**Winner reference** · Phillips +220 / 3.2000 / 31.2% · Ewing −270 / 1.3704 / 73.0%.

### 6. Chris Ewert vs Damian Pinas

**2026-12-13 02:00 UTC** · ESPN 401938150 · 3 rounds per public fallback · **NO BET**. **Evidence.** Pinas stopped Cesar Almeida and Andrey Pulyaev in round one at middleweight, and Ewert is a short-notice UFC debutant. **Limitation.** Pinas had three UFC bouts and under nine minutes in the extract, while Ewert's preparation, durability and the impact of 205 lb remain unknown. [UFC card, 21:56 UTC](https://www.ufc.com/event/ufc-335) · [Nevada commission report, July 11 bout, retrieved 21:56 UTC](https://www.boxing.nv.gov/siteassets/results2/2026-results/07-11-26_MMA_REDACTED.pdf#page=2) · [Replacement report, published 2026-11-30 18:30 UTC](https://www.mmafighting.com/ufc/523986/damian-pinas-gets-replacement-opponent-for-ufc-335) · [UFC Stats-derived matchup, 21:56 UTC](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

| Forecast | Full-win p and range | Confidence | Matched book price |
|---|---|---|---|
| Primary · Pinas by KO/TKO | 51% [37–63%] | LOW | not observed |
| Alternative · Pinas to win | 65% [53–75%] | LOW | not observed |

**Winner reference** · Ewert +520 / 6.2000 / 16.1% · Pinas −900 / 1.1111 / 90.0%.

## NHL

### 7. Columbus Blue Jackets vs Tampa Bay Lightning

**2026-12-08 00:00 UTC** · ESPN 401892878 · **NO BET**. **Evidence.** Columbus's adjusted attack is 0.49 goals below league average per game, and Tampa's depleted forward group pulls the 5.56-goal season baseline down to 5.26. **Limitation.** Greaves was reported as starting and Vasilevskiy was expected after morning skate, leaving Vasilevskiy’s final status and the scoring impact of Tampa's altered lines open. [NHL projected lineups, 21:56 UTC](https://www.nhl.com/news/nhl-lineup-projections-2026-27-season) · [NHL status report, 21:56 UTC](https://www.nhl.com/news/nhl-status-report-news-and-notes-december-7-2026) · [Daily Faceoff goalie updates, 21:59 UTC](https://www.dailyfaceoff.com/starting-goalies)

| Forecast | Full-win p and range | Confidence | Latest price / decimal / implied | EV at quote and screen |
|---|---|---|---|---|
| Primary · Under 5.5 goals | 57.0% [47.8–65.1%] | LOW | −115 / 1.8696 / 53.5% | +6.6% · BEST VALUE · range −10.6% to +21.7% |
| Alternative · Tampa Bay moneyline | 57.8% [48.3–64.9%] | LOW | −135 / 1.7407 / 57.4% | +0.6% · NO BET · range −15.9% to +13.0% |

- Total opened Over 6.5 (+110) / Under 6.5 (−130). Latest other side Over 5.5 at −105 / 1.9524 / 51.2%, model p 43.0%, EV −16.0%.
- Moneyline opened Columbus (+136) / Tampa Bay (−162). Latest other side Columbus at +114 / 2.1400 / 46.7%, model p 42.2%, EV −9.7%.

[ESPN DraftKings opening and pregame snapshot](https://site.api.espn.com/apis/site/v2/sports/hockey/nhl/summary?event=401892878) · [DraftKings event page](https://sportsbook.draftkings.com/event/35142804)

### 8. New Jersey Devils vs New York Rangers

**2026-12-08 00:00 UTC** · ESPN 401892879 · **NO BET**. **Evidence.** New Jersey's adjusted attack is 0.49 goals above league average per game, but the season fit totals only 6.12 regulation goals against the Rangers. **Limitation.** Hellebuyck and Korpisalo were reported as starting, and a strong performance by either goalie could reverse the side lean. [NHL projected lineups, 21:56 UTC](https://www.nhl.com/news/nhl-lineup-projections-2026-27-season) · [Daily Faceoff goalie updates, 21:59 UTC](https://www.dailyfaceoff.com/starting-goalies)

| Forecast | Full-win p and range | Confidence | Latest price / decimal / implied | EV at quote and screen |
|---|---|---|---|---|
| Primary · Under 6.5 goals | 53.8% [52.9–56.4%] | LOW | −130 / 1.7692 / 56.5% | −4.8% · NO BET · range −6.4% to −0.2% |
| Alternative · New Jersey moneyline | 56.9% [49.8–64.0%] | LOW | −148 / 1.6757 / 59.7% | −4.7% · NO BET · range −16.6% to +7.2% |

- Total opened Over 6.5 (+105) / Under 6.5 (−125). Latest other side Over 6.5 at +110 / 2.1000 / 47.6%, model p 46.2%, EV −3.0%.
- Moneyline opened New Jersey (−142) / NY Rangers (+120). Latest other side NY Rangers at +124 / 2.2400 / 44.6%, model p 43.1%, EV −3.5%.

[ESPN DraftKings opening and pregame snapshot](https://site.api.espn.com/apis/site/v2/sports/hockey/nhl/summary?event=401892879) · [DraftKings event page](https://sportsbook.draftkings.com/event/35142805)

### 9. Washington Capitals vs Vancouver Canucks

**2026-12-08 02:00 UTC** · ESPN 401892880 · **NO BET**. **Evidence.** Vancouver's opponent-adjusted allowance was 1.00 regulation goal above league average, giving Washington the clearest scoring matchup of the three NHL games. **Limitation.** Merilainen was reported as starting and Thompson remained projected, and Poisson scoring can miss game-state effects such as an empty-net goal. [NHL projected lineups, 21:56 UTC](https://www.nhl.com/news/nhl-lineup-projections-2026-27-season) · [DraftKings Network market listing, 21:56 UTC](https://dknetwork.draftkings.com/draftkings-sportsbook-betting-splits/?tb_edate=n30days&tb_eg=209533&tb_page=2) · [Daily Faceoff goalie updates, 21:59 UTC](https://www.dailyfaceoff.com/starting-goalies)

| Forecast | Full-win p and range | Confidence | Latest price / decimal / implied | EV at quote and screen |
|---|---|---|---|---|
| Primary · Over 6.5 goals | 68.3% [59.6–74.7%] | MODERATE | −122 / 1.8197 / 55.0% | +24.3% · HIGH PROBABILITY · range +8.5% to +35.9% |
| Alternative · Washington −1.5 goals | 48.1% [39.5–56.7%] | LOW | −118 / 1.8475 / 54.1% | −11.1% · NO BET · range −27.0% to +4.8% |

- Total opened Over 6.5 (−122) / Under 6.5 (+102). Latest other side Under 6.5 at +102 / 2.0200 / 49.5%, model p 31.7%, EV −36.0%.
- Spread opened Washington −1.5 (−125) / Vancouver +1.5 (+105). Latest other side Vancouver +1.5 at −102 / 1.9804 / 50.5%, model p 51.9%, EV +2.8%.

[ESPN DraftKings opening and pregame snapshot](https://site.api.espn.com/apis/site/v2/sports/hockey/nhl/summary?event=401892880) · [DraftKings event page](https://sportsbook.draftkings.com/event/35142806)

## NFL

### 10. Dallas Cowboys vs Seattle Seahawks

**2026-12-08 01:15 UTC** · ESPN 401873108 · **NO BET**. **Evidence.** Seattle's adjusted allowance was 4.24 points below league average, facing a Dallas offense 4.97 points above it, with the fitted matchup at Seattle 27.28–Dallas 23.30 before conditions. **Limitation.** The public forecast of roughly 50°F and 12 mph wind is provisional, and a normal margin model smooths NFL key numbers. [Seahawks injury report, 21:56 UTC](https://www.seahawks.com/news/week-13-injury-report-seahawks-vs-cowboys) · [Kickoff weather forecast, 21:56 UTC](https://www.nflweather.com/games/2026/week-13/cowboys-at-seahawks) · [NFL matchup capsules, 21:56 UTC](https://media.nfl.com/content/dam/communications/football-communications/2026/capsules/Week%2013%20Capsules.pdf#page=14)

| Forecast | Full-win p and range | Confidence | Latest price / decimal / implied | EV at quote and screen |
|---|---|---|---|---|
| Primary · Dallas +6 points | 58.7% [55.3–58.7%] | LOW | −107 / 1.9346 / 51.7% | +17.0% · BEST VALUE · range +10.4% to +17.0% (push fixed) |
| Alternative · Under 51.5 points | 55.7% [46.8–62.8%] | LOW | −114 / 1.8772 / 53.3% | +4.6% · BEST VALUE · range −12.1% to +17.9% |

- Spread opened Dallas +4.5 (−110) / Seattle −4.5 (−110). Latest other side Seattle −6 at −113 / 1.8850 / 53.1%, model p 37.9%, EV −25.2%.
- Total opened Over 48.5 (−110) / Under 48.5 (−110). Latest other side Over 51.5 at −105 / 1.9524 / 51.2%, model p 44.3%, EV −13.5%.

[ESPN DraftKings opening and pregame snapshot](https://site.api.espn.com/apis/site/v2/sports/football/nfl/summary?event=401873108) · [DraftKings event page](https://sportsbook.draftkings.com/event/34118020)

## NBA

### 11. Miami Heat vs Indiana Pacers

**2026-12-08 00:00 UTC** · ESPN 401937103 · **NO BET**. **Evidence.** Miami's adjusted scoring strength was +4.78 points per game, but cutting three points from its season projection for availability puts the central total at 231.18. **Limitation.** Miami's scoring and cover prospects move materially with Antetokounmpo's minutes, and the season fit does not isolate his impact. [NBA injury report, 19:00 UTC](https://ak-static.cms.nba.com/referee/injury/Injury-Report_2026-12-07_02_00PM.pdf)

| Forecast | Full-win p and range | Confidence | Latest price / decimal / implied | EV at quote and screen |
|---|---|---|---|---|
| Primary · Under 235.5 points | 59.5% [48.5–65.8%] | LOW | −112 / 1.8929 / 52.8% | +12.6% · BEST VALUE · range −8.2% to +24.5% |
| Alternative · Miami +2.5 points | 53.6% [45.1–67.3%] | LOW | −114 / 1.8772 / 53.3% | +0.6% · NO BET · range −15.3% to +26.3% |

- Total opened Over 237.5 (−110) / Under 237.5 (−110). Latest other side Over 235.5 at −108 / 1.9259 / 51.9%, model p 40.5%, EV −22.0%.
- Spread opened Miami +1.5 (−114) / Indiana −1.5 (−106). Latest other side Indiana −2.5 at −106 / 1.9434 / 51.5%, model p 46.4%, EV −9.8%.

[ESPN DraftKings opening and pregame snapshot](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401937103) · [DraftKings event page](https://sportsbook.draftkings.com/event/35145311)

### 12. Charlotte Hornets vs Toronto Raptors

**2026-12-08 00:30 UTC** · ESPN 401937104 · **NO BET**. **Evidence.** Toronto has the stronger adjusted offense (+0.16 versus Charlotte's −7.88), with a 215.02-point baseline total before the lineup stress. **Limitation.** Missing creation could affect scoring and pace simultaneously, and the effect of any minutes cap is unknown. [NBA injury report, 14:00 UTC](https://ak-static.cms.nba.com/referee/injury/Injury-Report_2026-12-07_09_00AM.pdf)

| Forecast | Full-win p and range | Confidence | Latest price / decimal / implied | EV at quote and screen |
|---|---|---|---|---|
| Primary · Over 207.5 points | 62.0% [54.5–71.1%] | MODERATE | −112 / 1.8929 / 52.8% | +17.4% · BEST VALUE · range +3.2% to +34.6% |
| Alternative · Toronto −6.5 points | 57.9% [45.1–67.3%] | LOW | −108 / 1.9259 / 51.9% | +11.5% · BEST VALUE · range −13.1% to +29.6% |

- Total opened Over 210.5 (−110) / Under 210.5 (−110). Latest other side Under 207.5 at −108 / 1.9259 / 51.9%, model p 38.0%, EV −26.8%.
- Spread opened Charlotte +6.5 (−114) / Toronto −6.5 (−106). Latest other side Charlotte +6.5 at −112 / 1.8929 / 52.8%, model p 42.1%, EV −20.3%.

[ESPN DraftKings opening and pregame snapshot](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401937104) · [DraftKings event page](https://sportsbook.draftkings.com/event/35145312)

### 13. Brooklyn Nets vs Chicago Bulls

**2026-12-08 01:00 UTC** · ESPN 401937105 · **NO BET**. **Evidence.** The fit rates both defenses below league average, with Chicago allowing +6.64 adjusted points and Brooklyn +4.79. **Limitation.** The defensive form supports scoring but cannot establish how possessions or efficiency shift in Powell's absence and under different Brooklyn guard rotations. [NBA injury report, 19:00 UTC](https://ak-static.cms.nba.com/referee/injury/Injury-Report_2026-12-07_02_00PM.pdf#page=2)

| Forecast | Full-win p and range | Confidence | Latest price / decimal / implied | EV at quote and screen |
|---|---|---|---|---|
| Primary · Over 229.5 points | 63.7% [56.2–70.7%] | MODERATE | −108 / 1.9259 / 51.9% | +22.7% · BEST VALUE · range +8.2% to +36.2% |
| Alternative · Brooklyn +2.5 points | 52.9% [42.9–62.6%] | LOW | −104 / 1.9615 / 51.0% | +3.8% · BEST VALUE · range −15.8% to +22.8% |

- Total opened Over 233.5 (−106) / Under 233.5 (−114). Latest other side Under 229.5 at −112 / 1.8929 / 52.8%, model p 36.3%, EV −31.3%.
- Spread opened Brooklyn +2.5 (−106) / Chicago −2.5 (−114). Latest other side Chicago −2.5 at −116 / 1.8621 / 53.7%, model p 47.1%, EV −12.3%.

[ESPN DraftKings opening and pregame snapshot](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401937105) · [DraftKings event page](https://sportsbook.draftkings.com/event/35145441)

### 14. Golden State Warriors vs New Orleans Pelicans

**2026-12-08 01:00 UTC** · ESPN 401937106 · **NO BET**. **Evidence.** Golden State's adjusted defense is 1.05 points better than league average and the pre-lineup matchup totals 229.26 in the model. **Limitation.** Curry's availability changes Golden State's scoring ceiling, New Orleans had one missing game in the fit, and Bennedict Mathurin's status also needs confirmation. [NBA injury report, 19:00 UTC](https://ak-static.cms.nba.com/referee/injury/Injury-Report_2026-12-07_02_00PM.pdf) · [Pelicans team preview, 21:56 UTC](https://www.nba.com/pelicans/news/pelicans-vs-warriors-injury-report-game-preview-12-7-2026)

| Forecast | Full-win p and range | Confidence | Latest price / decimal / implied | EV at quote and screen |
|---|---|---|---|---|
| Primary · Under 235.5 points | 65.6% [59.3–71.5%] | MODERATE | −115 / 1.8696 / 53.5% | +22.6% · HIGH PROBABILITY · range +10.9% to +33.7% |
| Alternative · New Orleans +3.5 points | 51.3% [37.3–65.2%] | LOW | −116 / 1.8621 / 53.7% | −4.5% · NO BET · range −30.5% to +21.4% |

- Total opened Over 228.5 (−110) / Under 228.5 (−110). Latest other side Over 235.5 at −105 / 1.9524 / 51.2%, model p 34.4%, EV −32.8%.
- Spread opened Golden State −3.5 (−106) / New Orleans +3.5 (−114). Latest other side Golden State −3.5 at −105 / 1.9524 / 51.2%, model p 48.7%, EV −4.9%.

[ESPN DraftKings opening and pregame snapshot](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401937106) · [DraftKings event page](https://sportsbook.draftkings.com/event/35145447)

## Agent

**Role** Stage 2 markets specialist. **Model** OpenAI Codex (GPT-6). One specialist ran this stage using public web checks and a local Python pass to pair ESPN quotes and recompute implied probabilities and EV. Stage 1 supplied the forecasts and model ranges. There was no independent swarm vote or review in this stage. The supplied settled record is calibration context only and did not enter the market analysis.

**Checkpoints** Checked the public DraftKings board and team event pages by league. Used one alternate price source per league, ESPN’s DraftKings feed for NHL, NFL and NBA, and Fuseki’s public board for UFC. The eight successful ESPN requests were captured once each under separate IDs, then checked for event identity, pregame status and the exact forecast price and line. The DraftKings event pages did not expose a verifiable pair at the snapshot. The UFC fallback provided mixed-source reference moneylines only. Reviewed public rules and checked prices and EV against the paired feed data. [DraftKings NHL board](https://sportsbook.draftkings.com/leagues/hockey/nhl) · [NFL board](https://sportsbook.draftkings.com/leagues/football/nfl) · [NBA board](https://sportsbook.draftkings.com/leagues/basketball/nba) · [UFC board](https://sportsbook.draftkings.com/leagues/mma/ufc)

**Open at handoff** Current exact offers and local settlement terms, book-specific UFC prices, final weigh-ins and official rounds, and Tafa–Pasley’s conflicting card-segment listings. Team scenarios still depend on NHL goalie news, NBA active lists and minutes, and Seattle conditions. The Dallas model smooths the six-point key number and its EV range holds the push rate fixed. Stage 1 documents the remaining model limits.
