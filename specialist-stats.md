# IMD PICKS — Stage 1 statistics specialist

**Snapshot** 2026-12-07 22:00 UTC. All schedule times below are UTC. Team model inputs are completed regular-season games with scheduled starts before 2026-12-07 17:00 UTC. Source times are retrieval times unless a publication time is specified. UFC times identify card segments, with individual walkouts unknown.

**How to read this report.** Each forecast shows central full-win probability and the range across the stated scenarios. Ranges are sensitivity bounds, and confidence grades reflect evidence quality and model fit. Price and potential value are separate. Team prices below were observed in ESPN's DraftKings feed after the score fit. The feed identifies offered markets, but the book's live event checkout could not be independently verified. UFC winner tiles are public reference quotes, sometimes from different crawl snapshots. Exact UFC props and their availability were unverified and marked **not observed**. Each event remains **NO BET** at this stage. Positive price screens are conditional on matching the live selection, price and rules, and on resolving material evidence gaps.

**Team model.** Deduplicate by game ID, exclude preseason and unfinished games, and fit scored points or regulation goals to a league scoring mean, a fixed venue term and separate offense and opponent allowance terms using ridge least squares. Neutral venues have zero venue adjustment. Each team coefficient is shrunk toward zero with the equivalent of eight league-average games in the NBA and NHL and five in the NFL. The fits used 335 NBA games, 481 NHL games and 189 NFL games, covering 30, 32 and 32 teams respectively. The available ESPN NBA and NFL feeds can miss fixtures. For those two leagues the input set combines daily scoreboards with available team schedules and NFL weekly scoreboards. The matchup counts matched the ESPN records except New Orleans (22 of 23). The NBA model uses points per game and folds pace into those scores. It does not fit possessions or player on/off splits. The score and margin stress tests below use analyst-chosen shifts, and a small inflation over fitted residual SDs (NBA margin/total 14/18, NFL 11.5/13.5). NHL draws independent Poisson regulation goals and adds a single deciding goal to a randomly chosen side on a regulation tie. This omits team-specific overtime and correlated scoring. [ESPN NBA daily scoreboard example](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/scoreboard?dates=20261206) · [ESPN NFL weekly scoreboard example](https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard?seasontype=2&week=11&dates=2026)

**UFC model.** The quantitative baseline for distance markets shrinks pooled UFC finish or decision counts toward a neutral 50% prior with eight pseudo-bouts. When treating decision as a proxy for distance, ambiguous draws and no contests are excluded. Recent opposition, weight class, scheduled rounds and matchup style then inform explicitly judgmental stresses. Winner estimates are analyst judgments shrunk toward parity, with more weight on comparable UFC competition than regional records. No fitted opponent rating was available for these bouts. Named opponents are a qualitative difficulty adjustment, and crossover assumptions drive the wide ranges. UFC research used the official card and recent named-opponent results, plus a UFC Stats-derived career extract through November 21. Final weigh-ins and late replacements remain open. [Official UFC 335 card](https://www.ufc.com/event/ufc-335) · [December 7 UFC card and times](https://www.ufc.com/news/how-watch-and-stream-ufc) · [UFC Stats-derived matchup extract](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

**Prices and grading.** Quoted prices show American and decimal odds, raw implied probability (1/d), and conditional EV `p × d − 1` for two-state markets. For Dallas +6, EV includes modelled push probability and uses `p × (d − 1) − P(loss)`. No half-win or half-loss lines are used. The price screen is HIGH PROBABILITY when p ≥ 65% and EV ≥ +1%. The next tier is BEST VALUE when p ≥ 40% and EV ≥ +3%. Where an interval crosses the break-even threshold, the price edge depends on the scenario. Full-game team projections include overtime for grading. The cited hockey rule adds a shootout goal to the winner. MMA distance requires the scheduled duration, with technical decisions potentially voiding distance markets and no contests generally void. Method uses the official result subject to the book's definitions. UFC moneyline EV is a decisive-result screen, conditional on a two-way listing voiding draws and no contests. [DraftKings hockey rules](https://sportsbook.draftkings.com/es/help/sport-rules/hockey) · [Football rules](https://sportsbook.draftkings.com/help/sport-rules/football?intendedSiteExp=US-OR-SA) · [Basketball rules](https://sportsbook.draftkings.com/help/sport-rules/basketball?intendedSiteExp=US-OH-SA) · [MMA rules](https://sportsbook.draftkings.com/help/sport-rules/mma) · [General rules](https://sportsbook.draftkings.com/help/general-betting-rules)

## 1. Charles Oliveira vs Diego Lopes

**Confirmed** · ESPN ID 401913649 · 2026-12-13 02:00 UTC main-card start · five-round lightweight main event. **Evidence.** Oliveira has 17 UFC submission wins and defeated Max Holloway over five rounds in March, while Lopes brings recent stoppages of Steve Garcia and Jean Silva. **Limitation.** Lopes is making his UFC lightweight debut after facing elite featherweight opposition, so his durability against Oliveira's control at this weight is unknown. [UFC fight week guide, 21:56 UTC](https://www.ufc.com/ufc-335-fight-week-guide) · [UFC Stats-derived matchup, 21:56 UTC](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

| Candidate | Full-win p and range | Confidence | Observed price and conditional screen |
|---|---|---|---|
| Primary · Fight does not go the distance | 70% [59–79%] | MODERATE | not observed |
| Alternative · Oliveira to win | 60% [51–68%] | LOW | UFC tile −150 (1.6667), implied 60.0%, EV 0.0% |

Scenario: 35 stoppages in 46 decisive UFC results give a shrunk baseline of 72%. Sustained low-risk control pulls the stoppage probability down, while open exchanges or repeated grappling transitions raise it. The lower Oliveira endpoint reflects less control time or better-than-expected Lopes strength at 155 lb. [UFC winner tile, observed 21:56 UTC](https://www.ufc.com/index.php/event/ufc-335)

## 2. Brandon Moreno vs Charles Johnson

**Confirmed** · ESPN ID 401913651 · 2026-12-13 02:00 UTC main-card start · flyweight. **Evidence.** Moreno edged Joseph Morales by split decision in 2026 and has the historical takedown edge, while Johnson's KO of common opponent Lone'er Kavanagh tempers an edge for Moreno after Moreno lost to Kavanagh. **Limitation.** The common-opponent fights were separate camps and formats, and Johnson's 2026 submission win and submission loss show credible stoppage paths. [UFC preview, 21:56 UTC](https://jp.ufc.com/news/fight-fight-preview-ufc-335-oliveira-vs-lopes) · [Dated bout results, 21:56 UTC](https://www.truecontendermma.com/en/events/ufc-335) · [UFC Stats-derived matchup, 21:56 UTC](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

| Candidate | Full-win p and range | Confidence | Observed price and conditional screen |
|---|---|---|---|
| Primary · Fight goes the distance, assuming three rounds | 61% [50–70%] | MODERATE | not observed |
| Alternative · Moreno to win | 54% [45–62%] | LOW | UFC tile −240 (1.4167), implied 70.6%, EV −23.5% |

Scenario: 22 decisions in 35 decisive UFC results give a shrunk baseline of 60%. Repeatable takedowns and extended control support Moreno and a decision, while sustained Johnson volume or repeated back exposure lower one or both. Verify the scheduled round count against the exact offer. [UFC winner tile, observed 21:56 UTC](https://www.ufc.com/event/ufc-335)

## 3. Sergei Pavlovich vs Alex Pereira

**Confirmed** · ESPN ID 401928327 · 2026-12-13 02:00 UTC main-card start · heavyweight co-main. **Evidence.** Pavlovich stopped Tallison Teixeira, and the two fighters recorded 15 UFC KO/TKO wins between them in the career extract. **Limitation.** Pereira's 2026 heavyweight defeat came against Ciryl Gane, a different opponent from Pavlovich, and much of Pereira's career sample comes from lighter weight classes. [UFC matchup announcement, 21:56 UTC](https://www.ufc.com/news/oliveira-defends-bmf-title-against-lopes-pereira-faces-pavlovich-at-ufc-335) · [UFC recent wins, 21:56 UTC](https://www.youtube.com/watch?v=ngkbFZZMmp8) · [Gane result, 21:56 UTC](https://apnews.com/article/82b8e51b557af2d54050d3ef9a069560) · [Five-round report, 21:56 UTC](https://www.mmafighting.com/ufc/513609/alex-pereira-faces-sergei-pavlovich-in-5-round-co-main-event-at-ufc-335) · [UFC Stats-derived matchup, 21:56 UTC](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

| Candidate | Full-win p and range | Confidence | Observed price and conditional screen |
|---|---|---|---|
| Primary · Fight does not go the distance, assuming five rounds | 75% [64–84%] | MODERATE | not observed |
| Alternative · Pavlovich to win | 54% [44–65%] | LOW | UFC tile −190 (1.5263), implied 65.5%, EV −17.6% |

Scenario: 19 stoppages in 25 UFC bouts give a shrunk baseline of 70%. A cautious pace lowers finish risk, and repeated pocket exchanges and prolonged heavyweight exposure raise it. Pavlovich's reach and experience at heavyweight support a narrow lean, with Pereira's range management driving the lower endpoint. [UFC winner tile, observed 21:56 UTC](https://www.ufc.com/index.php/event/ufc-335)

## 4. Junior Tafa vs Quentin Pasley

**Confirmed matchup** · ESPN ID 401930356 · 2026-12-13 00:00 UTC prelims per the December 7 UFC guide. **Evidence.** Eight of Tafa's nine UFC bouts ended by stoppage, and Pasley stopped Arlind Berisha on Contender Series before his UFC debut. **Limitation.** Pasley's 4–0 record is against a different level of opposition, and UFC listings disagreed about the card segment. [December 7 UFC card and times, 21:56 UTC](https://www.ufc.com/news/how-watch-and-stream-ufc) · [UFC fight preview, 21:56 UTC](https://us.ufcespanol.com/news/fight-fight-preview-ufc-335-oliveira-vs-lopes) · [UFC Stats-derived matchup, 21:56 UTC](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

| Candidate | Full-win p and range | Confidence | Observed price and conditional screen |
|---|---|---|---|
| Primary · Fight does not go the distance, assuming three rounds | 72% [58–82%] | LOW | not observed |
| Alternative · Pasley to win | 60% [46–71%] | LOW | UFC tile −350 (1.2857), implied 77.8%, EV −22.9% |

Scenario: Tafa's eight stoppages in nine UFC fights give a shrunk baseline of 71%. His UFC finishing and submission-loss history supports stoppage paths on either side. If Pasley can hold top position but struggles to finish at UFC level, the distance chance rises. If he cannot get Tafa down and hold him there, the winner lean can flip. [UFC winner tile with early-prelim listing, observed 21:56 UTC](https://www.ufc.com/event/ufc-335?page=1)

## 5. Kyler Phillips vs Ethyn Ewing

**Confirmed** · ESPN ID 401936138 · 2026-12-13 00:00 UTC prelims per the December 7 UFC guide · bantamweight. **Evidence.** Eight of Phillips's ten UFC bouts reached a decision, while Ewing beat Malcolm Wellmaker and then stopped Rafael Estevam in round three. **Limitation.** Ewing's takedown defense and pace come from two UFC bouts, and Phillips's skid includes more experienced opposition such as Rob Font and Charles Jourdain. [December 7 UFC card and times, 21:56 UTC](https://www.ufc.com/news/how-watch-and-stream-ufc) · [UFC 2026 fight history summary, 21:56 UTC](https://www.ufc.com/news/10-exciting-doubleheader-close-out-2026) · [UFC Stats-derived matchup, 21:56 UTC](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

| Candidate | Full-win p and range | Confidence | Observed price and conditional screen |
|---|---|---|---|
| Primary · Fight goes the distance, assuming three rounds | 65% [53–74%] | MODERATE | not observed |
| Alternative · Ewing to win | 55% [45–64%] | LOW | UFC tile −275 (1.3636), implied 73.3%, EV −25.0% |

Scenario: nine decisions in 12 combined UFC bouts give a shrunk distance baseline of 65%. Phillips turning the bout into controlled grappling exchanges raises distance and limits Ewing's edge. If Ewing can stay upright and sustain his striking pace, Ewing's win chance rises and the bout is more likely to end early. [UFC winner tile, observed 21:56 UTC](https://www.ufc.com/event/ufc-335)

## 6. Chris Ewert vs Damian Pinas

**Confirmed** · ESPN ID 401938150 · 2026-12-13 02:00 UTC main-card start · listed at light heavyweight. **Evidence.** Pinas stopped Cesar Almeida and Andrey Pulyaev in round one at middleweight, and Ewert is a short-notice UFC debutant. **Limitation.** Pinas had three UFC bouts and under nine minutes in the extract, while Ewert's preparation, durability and the impact of 205 lb remain unknown. [UFC card, 21:56 UTC](https://www.ufc.com/event/ufc-335) · [Nevada commission report, July 11 bout, retrieved 21:56 UTC](https://www.boxing.nv.gov/siteassets/results2/2026-results/07-11-26_MMA_REDACTED.pdf#page=2) · [Replacement report, published 2026-11-30 18:30 UTC](https://www.mmafighting.com/ufc/523986/damian-pinas-gets-replacement-opponent-for-ufc-335) · [UFC Stats-derived matchup, 21:56 UTC](https://www.fightingstats.com/blog/ufc-335-matchups-stats-breakdowns)

| Candidate | Full-win p and range | Confidence | Observed price and conditional screen |
|---|---|---|---|
| Primary · Pinas by KO/TKO | 51% [37–63%] | LOW | not observed |
| Alternative · Pinas to win | 65% [53–75%] | LOW | UFC tile −950 (1.1053), implied 90.5%, EV −28.2% |

Scenario: take the KO pathway as roughly 70–84% of Pinas wins conditional on the weight and opponent transition, below his 3/3 sample. Normal power transfer and limited Ewert preparation give the upper estimates, while a durable Ewert and a smaller power advantage give the lower estimates. [UFC winner tile, observed 21:56 UTC](https://www.ufc.com/event/ufc-335)

## 7. Columbus Blue Jackets vs Tampa Bay Lightning

**Confirmed** · 2026-12-08 00:00 UTC · Hedman's return and the absences of Kucherov, Hagel and Cirelli were reported by the NHL. **Evidence.** Columbus's adjusted attack is 0.49 goals below league average per game, and Tampa's depleted forward group pulls the 5.56-goal season baseline down to 5.26. **Limitation.** Greaves was reported as starting and Vasilevskiy was expected after morning skate, leaving Vasilevskiy’s final status and the scoring impact of Tampa's altered lines open. [ESPN fixture and market feed, 21:55 UTC](https://site.api.espn.com/apis/site/v2/sports/hockey/nhl/summary?event=401892878) · [NHL projected lineups, 21:56 UTC](https://www.nhl.com/news/nhl-lineup-projections-2026-27-season) · [NHL status report, 21:56 UTC](https://www.nhl.com/news/nhl-status-report-news-and-notes-december-7-2026) · [Daily Faceoff goalie updates, 21:59 UTC](https://www.dailyfaceoff.com/starting-goalies)

| Candidate | Full-win p and range | Confidence | Price, implied p, conditional EV |
|---|---|---|---|
| Primary · Under 5.5 goals | 57.0% [47.8–65.1%] | LOW | −115 (1.8696), 53.5%, +6.6% · BEST VALUE screen |
| Alternative · Tampa Bay moneyline | 57.8% [48.3–64.9%] | LOW | −135 (1.7407), 57.4%, +0.5% |

Scenario: the central rates are TB 2.86 and CBJ 2.40 regulation goals, versus a 3.16–2.40 season fit. Stress Tampa's finishing or Columbus's goalie from 2.60 to 3.10 Tampa goals, and Vasilevskiy's effectiveness or replacement from 2.20 to 2.70 Columbus goals, including opposite-direction combinations. [NHL Columbus season results, 21:54 UTC](https://api-web.nhle.com/v1/club-schedule-season/CBJ/20262027) · [NHL Tampa Bay season results, 21:54 UTC](https://api-web.nhle.com/v1/club-schedule-season/TBL/20262027)

## 8. New Jersey Devils vs New York Rangers

**Confirmed** · 2026-12-08 00:00 UTC · Igor Shesterkin was listed injured, Brett Pesce ruled out and Adam Fox reported returning. **Evidence.** New Jersey's adjusted attack is 0.49 goals above league average per game, but the season fit totals only 6.12 regulation goals against the Rangers. **Limitation.** Hellebuyck and Korpisalo were reported as starting, and a strong performance by either goalie could reverse the side lean. [ESPN fixture and market feed, 21:55 UTC](https://site.api.espn.com/apis/site/v2/sports/hockey/nhl/summary?event=401892879) · [NHL projected lineups, 21:56 UTC](https://www.nhl.com/news/nhl-lineup-projections-2026-27-season) · [Daily Faceoff goalie updates, 21:59 UTC](https://www.dailyfaceoff.com/starting-goalies)

| Candidate | Full-win p and range | Confidence | Price, implied p, conditional EV |
|---|---|---|---|
| Primary · Under 6.5 goals | 53.8% [52.9–56.4%] | LOW | −130 (1.7692), 56.5%, −4.9% |
| Alternative · New Jersey moneyline | 56.9% [49.8–64.0%] | LOW | −148 (1.6757), 59.7%, −4.6% |

Scenario: NYR–NJD regulation means start at 2.84–3.28, move to 2.54–3.43 with strong New Jersey goaltending and weaker Rangers goaltending, and reverse to 3.09–3.08 in the Rangers-favorable case. Even the highest under probability in those cases is below the quoted break-even probability. [NHL Devils season results, 21:54 UTC](https://api-web.nhle.com/v1/club-schedule-season/NJD/20262027) · [NHL Rangers season results, 21:54 UTC](https://api-web.nhle.com/v1/club-schedule-season/NYR/20262027)

## 9. Washington Capitals vs Vancouver Canucks

**Confirmed** · 2026-12-08 02:00 UTC · Thatcher Demko was listed injured and Rasmus Sandin was due to make his season debut. **Evidence.** Vancouver's opponent-adjusted allowance was 1.00 regulation goal above league average, giving Washington the clearest scoring matchup of the three NHL games. **Limitation.** Merilainen was reported as starting and Thompson remained projected, and Poisson scoring can miss game-state effects such as an empty-net goal. [ESPN fixture and market feed, 21:55 UTC](https://site.api.espn.com/apis/site/v2/sports/hockey/nhl/summary?event=401892880) · [NHL projected lineups, 21:56 UTC](https://www.nhl.com/news/nhl-lineup-projections-2026-27-season) · [DraftKings Network market listing, 21:56 UTC](https://dknetwork.draftkings.com/draftkings-sportsbook-betting-splits/?tb_edate=n30days&tb_eg=209533&tb_page=2) · [Daily Faceoff goalie updates, 21:59 UTC](https://www.dailyfaceoff.com/starting-goalies)

| Candidate | Full-win p and range | Confidence | Price, implied p, conditional EV |
|---|---|---|---|
| Primary · Over 6.5 goals | 68.3% [59.6–74.7%] | MODERATE | −122 (1.8197), 55.0%, +24.3% · HIGH PROBABILITY screen |
| Alternative · Washington −1.5 goals | 48.1% [39.5–56.7%] | LOW | −118 (1.8475), 54.1%, −11.2% |

Scenario: baseline VAN–WSH regulation means are 3.14–4.54. Better and worse netminding or defensive execution put Vancouver at 2.84–3.39 and Washington at 4.19–4.84, tested jointly and in opposite directions. A one-goal Washington win loses the puck line. [NHL Capitals season results, 21:54 UTC](https://api-web.nhle.com/v1/club-schedule-season/WSH/20262027) · [NHL Canucks season results, 21:54 UTC](https://api-web.nhle.com/v1/club-schedule-season/VAN/20262027)

## 10. Dallas Cowboys vs Seattle Seahawks

**Confirmed** · 2026-12-08 01:15 UTC · Lumen Field · Seattle ruled Jadarian Price out with a knee injury. **Evidence.** Seattle's adjusted allowance was 4.24 points below league average, facing a Dallas offense 4.97 points above it, with the fitted matchup at Seattle 27.28–Dallas 23.30 before conditions. **Limitation.** The public forecast of roughly 50°F and 12 mph wind is provisional, and a normal margin model smooths NFL key numbers. [ESPN fixture and market feed, 21:55 UTC](https://site.api.espn.com/apis/site/v2/sports/football/nfl/summary?event=401873108) · [Seahawks injury report, 21:56 UTC](https://www.seahawks.com/news/week-13-injury-report-seahawks-vs-cowboys) · [Kickoff weather forecast, 21:56 UTC](https://www.nflweather.com/games/2026/week-13/cowboys-at-seahawks) · [NFL matchup capsules, 21:56 UTC](https://media.nfl.com/content/dam/communications/football-communications/2026/capsules/Week%2013%20Capsules.pdf#page=14)

| Candidate | Full-win p and range | Confidence | Price, implied p, conditional EV |
|---|---|---|---|
| Primary · Dallas +6 points | 58.7% [55.3–58.7%] | LOW | −107 (1.9346), 51.7%, +16.9% · BEST VALUE screen |
| Alternative · Under 51.5 points | 55.7% [46.8–62.8%] | LOW | −114 (1.8772), 53.3%, +4.5% · BEST VALUE screen |

Scenario: Seattle–Dallas central means 26.28–23.30, with a damp/offense-limited case at 25.28–21.80 and a cleaner passing game at 28.28–24.30. Exactly a six-point Seattle win pushes Dallas +6 (central model push 3.4%, loss 37.9%). The raw reciprocal price is displayed as (1/d), while the EV includes that push. [Dallas pregame results and notes, 21:56 UTC](https://static.clubs.nfl.com/image/upload/cowboys/x8jpfpfwxliwbjybs50m#page=1) · [ESPN Seattle season results, 21:54 UTC](https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams/26/schedule?season=2026)

## 11. Miami Heat vs Indiana Pacers

**Confirmed** · 2026-12-08 00:00 UTC · the 19:00 UTC NBA injury report listed Giannis Antetokounmpo as questionable. **Evidence.** Miami's adjusted scoring strength was +4.78 points per game, but cutting three points from its season projection for availability puts the central total at 231.18. **Limitation.** Miami's scoring and cover prospects move materially with Antetokounmpo's minutes, and the season fit does not isolate his impact. [ESPN fixture and market feed, 21:55 UTC](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401937103) · [NBA injury report, 19:00 UTC](https://ak-static.cms.nba.com/referee/injury/Injury-Report_2026-12-07_02_00PM.pdf)

| Candidate | Full-win p and range | Confidence | Price, implied p, conditional EV |
|---|---|---|---|
| Primary · Under 235.5 points | 59.5% [48.5–65.8%] | LOW | −112 (1.8929), 52.8%, +12.6% · BEST VALUE screen |
| Alternative · Miami +2.5 points | 53.6% [45.1–67.3%] | LOW | −114 (1.8772), 53.3%, +0.6% |

Scenario: Indiana stays at 116.21 while Miami moves from 111.97 in the unavailable or sharply limited case, through 114.97 centrally, to 119.97 with normal minutes and stronger scoring. The preferred total can flip. [ESPN Miami season results, 21:54 UTC](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/teams/14/schedule?season=2027) · [Indiana schedule, 21:59 UTC](https://www.nba.com/pacers/schedule)

## 12. Charlotte Hornets vs Toronto Raptors

**Confirmed** · 2026-12-08 00:30 UTC · Kon Knueppel out, with Coby White and RJ Barrett listed questionable in the NBA's game-day report. **Evidence.** Toronto has the stronger adjusted offense (+0.16 versus Charlotte's −7.88), with a 215.02-point baseline total before the lineup stress. **Limitation.** Missing creation could affect scoring and pace simultaneously, and the effect of any minutes cap is unknown. [ESPN fixture and market feed, 21:55 UTC](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401937104) · [NBA injury report, 14:00 UTC](https://ak-static.cms.nba.com/referee/injury/Injury-Report_2026-12-07_09_00AM.pdf)

| Candidate | Full-win p and range | Confidence | Price, implied p, conditional EV |
|---|---|---|---|
| Primary · Over 207.5 points | 62.0% [54.5–71.1%] | MODERATE | −112 (1.8929), 52.8%, +17.4% · BEST VALUE screen |
| Alternative · Toronto −6.5 points | 57.9% [45.1–67.3%] | LOW | −108 (1.9259), 51.9%, +11.5% · BEST VALUE screen |

Scenario: TOR–CHA central means 111.15–101.87. Allow Toronto 109.15–113.15 as Barrett's minutes vary and Charlotte 100.37–104.37 as White's minutes and available creation vary, testing both same- and opposite-direction changes. [ESPN Charlotte season results, 21:54 UTC](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/teams/30/schedule?season=2027) · [ESPN Toronto season results, 21:54 UTC](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/teams/28/schedule?season=2027)

## 13. Brooklyn Nets vs Chicago Bulls

**Confirmed** · 2026-12-08 01:00 UTC · Chicago's Norman Powell was out in the 19:00 UTC official report and Brooklyn's Egor Demin was probable. **Evidence.** The fit rates both defenses below league average, with Chicago allowing +6.64 adjusted points and Brooklyn +4.79. **Limitation.** The defensive form supports scoring but cannot establish how possessions or efficiency shift in Powell's absence and under different Brooklyn guard rotations. [ESPN fixture and market feed, 21:55 UTC](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401937105) · [NBA injury report, 19:00 UTC](https://ak-static.cms.nba.com/referee/injury/Injury-Report_2026-12-07_02_00PM.pdf#page=2)

| Candidate | Full-win p and range | Confidence | Price, implied p, conditional EV |
|---|---|---|---|
| Primary · Over 229.5 points | 63.7% [56.2–70.7%] | MODERATE | −108 (1.9259), 51.9%, +22.7% · BEST VALUE screen |
| Alternative · Brooklyn +2.5 points | 52.9% [42.9–62.6%] | LOW | −104 (1.9615), 51.0%, +3.7% · BEST VALUE screen |

Scenario: the season fit was CHI 120.65–BKN 117.66, versus an availability-adjusted 118.65–117.16. Stress Chicago at 116.65–120.65 and Brooklyn at 115.66–118.66 with independent endpoints. [ESPN Brooklyn season results, 21:54 UTC](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/teams/17/schedule?season=2027) · [Chicago schedule, 21:59 UTC](https://cdn.nba.com/teams/uploads/sites/1610612741/2026/10/Bulls_2627_Schedule_261022.pdf#page=1)

## 14. Golden State Warriors vs New Orleans Pelicans

**Confirmed** · 2026-12-08 01:00 UTC · Stephen Curry was questionable and Jimmy Butler out in the 19:00 UTC NBA report. **Evidence.** Golden State's adjusted defense is 1.05 points better than league average and the pre-lineup matchup totals 229.26 in the model. **Limitation.** Curry's availability changes Golden State's scoring ceiling, New Orleans had one missing game in the fit, and Bennedict Mathurin's status also needs confirmation. [ESPN fixture and market feed, 21:55 UTC](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401937106) · [NBA injury report, 19:00 UTC](https://ak-static.cms.nba.com/referee/injury/Injury-Report_2026-12-07_02_00PM.pdf) · [Pelicans team preview, 21:56 UTC](https://www.nba.com/pelicans/news/pelicans-vs-warriors-injury-report-game-preview-12-7-2026)

| Candidate | Full-win p and range | Confidence | Price, implied p, conditional EV |
|---|---|---|---|
| Primary · Under 235.5 points | 65.6% [59.3–71.5%] | MODERATE | −115 (1.8696), 53.5%, +22.7% · HIGH PROBABILITY screen |
| Alternative · New Orleans +3.5 points | 51.3% [37.3–65.2%] | LOW | −116 (1.8621), 53.7%, −4.5% |

Scenario: central NOP–GS means 112.61–115.65. A Curry-out or sharply limited case with better Pelicans creation moves them to 113.61–111.65, while a strong Curry return with weaker Pelicans creation moves them to 111.61–119.65. [Golden State regular-season schedule, 21:59 UTC](https://www.nba.com/gamenotes/warriors.pdf#page=3)

## Agent

**Role** Stage 1 statistics specialist. **Model** OpenAI Codex (GPT-6) for source review and UFC judgment, with a local Python score fit and probability calculations for the team sports. One specialist ran. This report contains no independent swarm consensus. The supplied settled record was reserved for calibration context and was excluded from all event evidence and probability estimates.

**Checkpoints** Fixture and status check, season score fit and explicit scenario computation, then public price and rules comparison. Unsuccessful data requests were bounded to two attempts per scripted URL, with league schedules or public previews used where available. The six supplied ESPN UFC IDs are retained for joining, and the bout names and timing were verified against the UFC schedule because ESPN's MMA summary requests did not return usable records.

**Open at handoff** Final NHL goalies, NBA availability and minutes, Seattle game-time conditions, UFC weigh-ins and official bout durations, exact UFC prop listings, and live offer availability. The NHL model is a score model without shot quality, starter-specific save projections or empty-net tails. The NBA and NFL residual spreads are heuristic and the NFL spread model lacks a fitted key-number distribution. UFC ranges are wider judgments with no validated opponent-rating or historical calibration layer.
