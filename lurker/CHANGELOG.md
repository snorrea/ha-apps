# Changelog

## 0.6.24

- Recover the morning brief after restarts without repeating generation

## 0.6.23

- Fix races in scrape shutdown, cache retention, speech, settings and dashboard refreshes

## 0.6.22

- Open both alerts via the registered HA sidebar panel and exercise both notification links on mobile (v0.6.22)

## 0.6.21

- Gate phone alerts by Home Assistant dropdowns and preserve per-device delivery in v0.6.21

## 0.6.20

- Group Lurker settings into six expandable sections and keep boards and schedules at the top

## 0.6.19

- Bound Piper renders and stream digest continuations on demand in v0.6.19

## 0.6.18

- Verify multiple supporting phrases for a single discovery source in v0.6.18

## 0.6.17

- Pace Piper prefetch, prioritize playback and restore archived speech on demand in v0.6.17

## 0.6.16

- Keep oversized digest notes and verified citations, and log coverage and retries in v0.6.16

## 0.6.15

- Collapse source threads under each morning brief story

## 0.6.14

- Collapse source links under each digest topic and show the thread count

## 0.6.13

- Persist Piper passages across updates with separate 48-hour audio retention in v0.6.13

## 0.6.12

- Restore Piper audio on demand after a Lurker restart in v0.6.12

## 0.6.11

- Resume large digests, contain model loops and recover stale samples in v0.6.11

## 0.6.10

- Make diversified digests permanent and validate Under the radar discoveries in v0.6.10

## 0.6.9

- Allow extra speech cache space while paired digest editions are active in v0.6.9

## 0.6.8

- Preload Piper openings for both digest tabs and restore paired speech after restart in v0.6.8

## 0.6.7

- Recover expired digest threads and distinguish partial scrapes from missing boards in v0.6.7

## 0.6.6

- Gate Lurker v0.6.5 on Chromium and WebKit journeys, upgrades and recovery
- Fix first-touch topic replacement and enforce single-action mobile flows in v0.6.6

## 0.6.4

- V0.6.3 · Restore Explore suggestions during startup and allow in-place retries
- V0.6.4 · Keep Explore suggestions open through mobile taps

## 0.6.2

- V0.6.2 · Clarify scrape and digest actions and show queued or skipped boards

## 0.6.1

- V0.6.1 · Collapse morning brief coverage and link every named digest board

## 0.6.0

- V0.6.0 · Navigate Lurker on mobile and compare rising topics across boards

## 0.5.9

- Persist digest and collection jobs in SQLite and resume interrupted editions

## 0.5.8

- Reject citation-only digest summaries and allow collapsing the executive summary

## 0.5.7

- Preserve scrape plans and digest capture outcomes, and keep analytics gaps out of trends
- Isolate discussion refresh recovery and retry cleanup independently
- Separate board execution, cycle outcomes and history recovery from scheduling
- Group discussion and briefing routes and share collection settings checks

## 0.5.6

- V0.5.6 · Refresh discussion coverage and compare engagement with diversified digests

## 0.5.5

- V0.5.5 · Prepare local speech when digests and briefings are saved

## 0.5.4

- V0.5.4 · Refresh dashboard controls after updates and improve iPhone speech playback

## 0.5.3

- V0.5.3 · Listen to digest themes and morning briefs with local Piper or a device voice

## 0.5.2

- V0.5.2 · Set the tone and focus of morning briefs

## 0.5.1

- V0.5.1 · Keep supported morning brief stories when other citations fail

## 0.5.0

- V0.5.0 · Consolidated morning briefs and opt-in phone notifications

## 0.4.11

- Collect fresh posts for every digest board on request

## 0.4.10

- Show board names in the digest picker and clarify queue statuses

## 0.4.9

- Honor discussion board selections independently from analytics

## 0.4.8

- Keep complete evidence for board topics and skip redundant thread summaries

## 0.4.7

- Skip unavailable digest samples and offer explicit collection for missing boards

## 0.4.6

- Queue single-board collections behind active scrapes and show waiting boards

## 0.4.5

- Run wordcloud cleanup while idle, explain settings and separate digest actions

## 0.4.4

- Handle board references in repeated attribution and titles

## 0.4.3

- Keep digest paragraphs complete and recover missing disputes from cited notes

## 0.4.2

- Match HA discussion board labels and add an expanding ingress prompt editor

## 0.4.1

- Select Ollama prompt profiles by model and digest stage

## 0.4.0

- V0.4.0 · Configurable executive summaries for board digests

## 0.3.21

- Maintenance and reliability updates.

## 0.3.20

- Recover from invalid Ollama answers without dropping discussion evidence

## 0.3.19

- Rank threads by engagement and process all captured text in each selected thread

## 0.3.18

- Keep names and board language in digests with configurable NSFW filtering

## 0.3.17

- Queue all configured discussion digests and show per-board progress

## 0.3.16

- Add per-board discussion digests with same-host or LAN Ollama

## 0.3.15

- Load selected topic charts independently of board overviews
- Fix Home Assistant notification links, legacy options and storage scans

## 0.3.14

- Resolve ticker evidence before deduplicating spaCy spans

## 0.3.13

- Require explicit evidence before treating common words as crypto tickers

## 0.3.12

- Add read-only production SQLite diagnostics CLI
- Reduce history growth and protect scheduled scrapes after restarts

## 0.3.11

- Cache storage usage after scrapes to stop panel timeouts

## 0.3.10

- Drain in-flight board on shutdown; remove workers option
- Quietly clamp request\_delay\_ms below 1100

## 0.3.9

- Restore analytics trends after stopword-score skip

## 0.3.8

- Fix Storage panel hang with request timeout and slow-scan logs
- Keep spaCy NLP cache effective on multi-board Pi schedules
- Raise default NLP cache to 256 MiB with score-first eviction and stopword skip

## 0.3.7

- Fix Home Assistant changelog entries for merged pull requests
- Keep build and development tools out of the Home Assistant image
- Explain scrape progress, partial samples and shutdowns in Lurker logs
- Preserve scheduled scrape outcomes across restarts
- Test Home Assistant image startup and shutdown through s6
- Publish only release images that passed the s6 lifecycle test
- Warm recent wordclouds asynchronously and cancel warming on shutdown
- Record scheduled scrape timing and missed-slot causes
- Expose read-only SQLite history readiness to operators and CI
- Keep wordcloud galleries available across independent source failures
- Document Home Assistant rollback after the history schema upgrade
- Retain schedule overrun evidence until history is committed
- Preserve analytics history across equivalent measurement releases
- Refuse API dispatch when saved cooldowns are corrupt
- Keep slow gallery polls alive until their scope changes
- Address PR #14 code-quality P1/P2 findings
- Keep gallery poll timeouts longer than the status interval

## 0.3.6

- Maintenance and reliability updates.

## 0.3.5

- Maintenance and reliability updates.

## 0.3.4

- Add Rising Topics to the Lurker dashboard

## 0.3.3

- Show release notes in Home Assistant, load Latest images promptly, and share wordclouds

## 0.3.2

- Show recent wordclouds independently of analytics retention

## 0.3.1

- Maintenance and reliability updates.
