# Lurker

Lurker samples 4chan boards on a schedule, extracts keywords and their sentiment, draws wordclouds and keeps a history of topic frequency and sentiment that you can chart in the dashboard.

Data source: the public read-only [4chan API](https://github.com/4chan/4chan-API) at a.4cdn.org. Lurker is an independent project and is not affiliated with, endorsed by or sponsored by 4chan. Images are never downloaded.

## Installation

1. Add https://github.com/snorrea/ha-apps under Settings → Apps → Install app → ⋮ → Repositories.
2. Enable Advanced Mode and add ghcr.io under the App store's private registries, using username snorrea and a classic GitHub token with read:packages.
3. Install Lurker from the new repository, set the boards and notification targets, and start it.
4. Enable Start on boot and Automatic updates.

## Operation

The sidebar opens the ingress dashboard on port 8099. All generated wordclouds and scraper history are under /data/output.
New versions are published here only after private GHCR images have been built and verified. Home Assistant discovers them on repository refresh; no Samba deployment is required.

Lurker spaces API requests at least 1.1 seconds apart across boards, including retries, and waits at least 10 seconds before requesting the same thread again. The first scrape downloads every sampled thread (about 4 minutes for 200 threads). Later scrapes reuse cached threads where the catalog confirms they are current.

## Options

| Option | Default | Meaning |
| --- | --- | --- |
| selected_boards | `biz - Business & Finance`, `pol - Politically Incorrect` | Boards to sample each cycle |
| interval_hours | 6 | Hours between scrape cycles |
| retention_days | 30 | Keep wordcloud images and summaries this long |
| history_retention_days | 180 | Keep analytics snapshots this long (the database file is kept) |
| exact_wordcloud_retention_days | 0 | Keep exact wordcloud inputs this many days. Zero follows analytics retention. |
| max_threads | 200 | Threads sampled per board, most recently modified first |
| request_delay_ms | 1100 | Minimum spacing between API requests; lower values are raised to 1100 quietly |
| scrape_timeout_seconds | 10800 | Per-board timeout |
| run_on_startup | true | Start an extra scrape when there is room before the next scheduled run |
| log_level | info | debug, info, warning or error |
| notification_targets | [] | Opted-in notify.mobile_app_... actions |

Lurker removes the retired workers option from saved Supervisor settings at startup.

In **Configuration**, choose boards by code and name, for example `b - Random`.
Lurker converts saved board lists to labels on first start after upgrading.
Reload Configuration to see the converted choices. The dashboard displays
the short codes. An empty selection pauses board collection.

In the YAML editor, use `selected_boards` for the list of labels. If migration
reports an invalid saved entry, select the intended boards in Configuration,
save, and restart Lurker.

## Analytics

The Analytics section charts a topic's mentions per 1,000 sampled posts and its sentiment (−1 to +1) over 7, 30 or 90 days or all history. Summary cards show the latest absolute frequency, normalized rate, robust sentiment and observation count. Gaps mean no data: failed scrapes and partial samples are marked rather than shown as zero.

Use **View threads** on a Rising Topics card to see the top three contributing
threads and their shares of matching posts in the latest sample. Lurker shows
how many of those posts were created since the previous complete scrape when
timestamps are available. A new complete scrape is needed after upgrading.

## Upgrading from 0.2

Existing wordclouds and options are kept. History starts with the first 0.3 scrape; older summaries are not imported. Topic storage defaults to 1500 terms per focus per scrape (`history_max_topics: 0` stores all). The analytics database is included in app backups; lower `history_retention_days` or `history_max_topics` if it grows too large.

## History database upgrades and rollback

Lurker migrates its existing history database on startup. Schema v7 adds
scheduled scrape timing. Older Lurker releases that support schema v6 or
earlier cannot open the migrated database.

Before upgrading, keep a backup that includes Lurker. In **Settings → System →
Backups → App update backups**, choose **Backup before update**, or create a
manual backup that includes the app.

If you need to roll back, turn off **Automatic updates** for Lurker. Open
**Settings → System → Backups → Show all backups**, select the backup from
before the upgrade, select **Lurker** as the only item to restore, and choose
**Restore**. Keep access to the private GHCR registry so Home Assistant can
pull the older image if needed. After restoring, check the installed version
and open Analytics to verify your history. The restore replaces Lurker's
options and history with the backup's contents. Scrapes made after the backup
are absent from the restored history.

[Home Assistant backup and restore instructions](https://www.home-assistant.io/common-tasks/general/backups/)

## Troubleshooting

Check Settings → System → Logs → Supervisor for repository or image-pull errors. Renew the GHCR token before it expires.
Scrape problems are summarised on the dashboard and in the app log. Repeated HTTP 429 responses mean the API is throttling Lurker: increase request_delay_ms or interval_hours.

## Security

The app enables homeassistant_api to send opt-in mobile notifications. This grants privileged access to the HA Core API inside the container.
Do not put GitHub tokens in app configuration, a Git repository, or chat.


## Historical data quality

The dashboard excludes incomplete samples and runs using incompatible
measurement definitions from trend calculations by default. Opt-in controls
can show them with visible warnings. Lurker stores the measurement definition
alongside each new historical snapshot. On Home Assistant restart it also
records scheduled scraping slots missed during downtime as gaps; no missing
topic values are substituted with zero. SQLite schema migrations preserve
existing historical data. Keep /data/output/history.sqlite3 during upgrades.

Upgrades that leave the measurement rules and inputs equivalent can continue
using earlier samples in charts and Rising Topics. This includes the verified
v0.3.4–v0.3.6 releases when their sampling and analysis settings match, and
the v0.3.8 change that stopped scoring stopword terms (those terms never
entered topic history).


## Storage and concurrency (v0.3+)

Historical topic storage defaults to 1500 terms per focus per scrape; set
`history_max_topics: 0` to retain all terms at the cost of disk space.
The dashboard displays SQLite storage (including WAL), free space and recent growth. Configured boards are safely serialized across concurrent scraping
processes, and API cooldown state is atomically persisted. Malformed cooldown
state stops requests rather than risking an API-rate violation. Changes to
`interval_hours` are detected while the scheduler waits. New historical
snapshots include the start and end of the actual collection window.


## Wordclouds on demand (v0.3)

Home Assistant saves the frequencies and sentiment colours of the up to 10,000
labels the renderer can draw. Earlier full-vocabulary snapshots still render.
The separate `history_max_topics` setting controls which measurements are
available for charts. A worker prepares recent PNGs, and the dashboard can
render images on request from SQLite.

- `exact_wordcloud_retention_days` defaults to **0**, which keeps exact inputs for
  the full analytics history. Set it to **7** to keep one week of exact inputs.
  Expiry runs in small batches after scrape cycles. It always preserves the latest
  exact image for each board and focus while its scrape remains in history.
  After expiry, the gallery and image links show **Drawn from topic history**
  when stored terms are available. These images use the saved display label and
  distinct-post frequency for each retained topic. Reducing the setting
  permanently releases expired inputs. Increasing it affects future retention.

- **Latest** and **History** still show wordclouds and support the image viewer.
  New snapshots remain available for `history_retention_days` (default 180).
  Loading many images can use CPU on a Raspberry Pi; the dashboard lazy-loads
  them and the server renders one at a time within each process.
- Generated PNGs go in a temporary, **64 MiB maximum** disk cache; least-recently
  used entries are removed. These are not the source of truth. Removing
  `/data/output/render-cache` while the app is stopped only causes images to
  be rendered again on request.
- Existing pre-upgrade PNGs and JSON summaries continue working; they are
  automatically cleaned up by the old `retention_days` option (default 30).
  Older history records without rendering snapshots cannot be reconstructed
  exactly from the chart metrics.
- Mobile notifications now announce a **new successful analysis**, regardless
  of whether anyone has opened and rendered its wordcloud. Existing opt-in
  recipient settings are unchanged.
- This is an in-place history SQLite migration to schema **v5**. Do **not**
  delete `history.sqlite3` when upgrading. Rendering snapshots add compressed
  aggregate data to that database, so actual disk savings depend on the board.
- The CLI remains backward-compatible: `wordcloud` still writes PNGs unless
  `--defer-wordclouds` is supplied with history enabled. The HA scheduler
  supplies that flag.

The rendering snapshot holds aggregate terms and scores, not original post
text. Removing an analytics snapshot at the end of its retention period also
removes any exact image inputs still associated with that snapshot.
