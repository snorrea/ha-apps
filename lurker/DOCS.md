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

Open **Settings → Apps → Lurker → Configuration**. Choose boards and set
the schedule at the top. Expand a section to change its settings, then
save and restart Lurker.

**Upgrading from the flat form**

Let Lurker start once before editing the new form. It moves your saved
values into sections automatically. Reload Configuration to see them.
If Lurker cannot verify the settings, check Supervisor and restart Lurker
before saving any changes.

In the YAML editor, the first four keys stay at the top level. Indent
the other keys under the section shown in each heading. When using the
examples below, edit the existing sections and keep their other fields.

### Boards and schedule

| Option | Default | Meaning |
| --- | --- | --- |
| `selected_boards` | `biz - Business & Finance`, `pol - Politically Incorrect` | Choose boards for wordclouds and analytics. Clear both board lists to pause collection. |
| `selected_discussion_boards` | `[]` | Choose discussion boards independently. Leave empty to disable discussion collection. |
| `interval_hours` | `6` | Hours between scheduled scrapes. Shorter intervals produce more history. |
| `run_on_startup` | `true` | Request an extra scrape if there is time before the next scheduled run. |

### Digests and summaries (`digests`)

| Option | Default | Meaning |
| --- | --- | --- |
| `ollama_url` | Empty | Address of a trusted server that receives post text, such as `http://desktop.local:11434`. Leave blank to collect without generating digests. |
| `ollama_model` | `qwen3.5:9b` | Installed model name and tag. Choose a model that supports structured JSON output. |
| `ollama_prompt_profile` | `auto` | Match instructions to the model name automatically, or select a profile for a custom alias. |
| `nsfw_filter` | `true` | Ask the model to paraphrase explicit language. This cannot guarantee safe output. |
| `executive_prompt` | Empty | Give the model a reader, focus and length. Leave blank to skip automatic executive summaries unless a board has its own prompt. |
| `executive_board_prompts` | `[]` | Each entry pairs a short `board` code such as `g` with a `prompt` that replaces the shared instructions for that board. |

### Morning brief (`morning_brief`)

| Option | Default | Meaning |
| --- | --- | --- |
| `briefing_enabled` | `false` | Schedule one consolidated edition per day. |
| `briefing_time` | `08:00` | Start time on the app clock, in 24-hour HH:MM format. |
| `briefing_language` | `English` | Language for generated stories and preview, such as Norwegian Bokmål. |
| `briefing_length` | `standard` | Choose `short`, `standard` or `detailed` for about 120, 280 or 500 words. |
| `briefing_prompt` | Empty | Optional tone and topic preferences for the report. Only the first 2,000 characters are used. |

### Phone notifications (`notifications`)

| Option | Default | Meaning |
| --- | --- | --- |
| `notification_targets` | `[]` | Add one Companion App action per phone, such as `notify.mobile_app_my_iphone`, for fresh analysis alerts. Leave empty to disable them. |
| `briefing_targets` | `[]` | Companion App actions for briefing previews only. |
| `briefing_quiet_start` | `22:00` | Pause brief delivery at this time. |
| `briefing_quiet_end` | `07:00` | Resume delivery. Equal start and end disable quiet hours. |

### Voice and playback (`speech`)

| Option | Default | Meaning |
| --- | --- | --- |
| `piper_entity` | `tts.piper` | Home Assistant entity for your local Piper voice. |
| `audio_retention_hours` | `48` | Hours to keep local Piper audio from digest or briefing generation (1–2160). Recordings expire with the edition if it expires sooner. |
| `piper_cooldown_seconds` | `20` | Minimum pause between background recordings in seconds (1–300). |

### Data retention (`retention`)

Shorter retention periods permanently delete older data. Check your backup first.

| Option | Default | Meaning |
| --- | --- | --- |
| `history_retention_days` | `180` | Delete analytics snapshots and their wordclouds after this many days. |
| `exact_wordcloud_retention_days` | `0` | Follow analytics history at 0. Set 7 for a week of exact clouds plus the latest per board and focus. Older clouds can be approximated from retained topics. |
| `discussion_hours` | `48` | Hours to keep collected posts. Each digest covers the preceding 24 hours. |
| `digest_days` | `30` | Days to keep saved editions and their executive summaries. Shortening this deletes older editions. |
| `retention_days` | `30` | Delete legacy PNG and JSON files after this many days. Database snapshots are unaffected. |

### Advanced settings (`advanced`)

| Option | Default | Meaning |
| --- | --- | --- |
| `max_threads` | `200` | Sample up to this many threads per board, most recently updated first. |
| `request_delay_ms` | `1100` | Minimum delay between requests in milliseconds. Lurker enforces a minimum of 1,100 ms. |
| `scrape_timeout_seconds` | `10800` | Time allowed for each board, including analysis. The default is three hours. |
| `history_max_topics` | `1500` | Maximum topics saved per focus in each new snapshot. Use 0 for all topics. Lower limits can leave gaps in charts for less frequent terms. |
| `nlp_cache_max_mib` | `256` | Soft disk budget in MiB for text analysis shared across boards. A larger cache can reduce repeated work. |
| `log_level` | `info` | Choose `debug` for troubleshooting, `info` for progress, or `warning` or `error` for fewer messages. |

Under **Network**, leave `8099/tcp` disabled for normal Home Assistant Ingress access. Set a host port only for direct dashboard access.

Lurker removes the retired workers option from saved Supervisor settings at startup.

In **Configuration**, choose boards by code and name, for example `b - Random`.
Lurker converts saved board lists to labels on first start after upgrading.
Reload Configuration to see the converted choices. The dashboard displays
the short codes. Clear both lists to pause collection.

In the YAML editor, use `selected_boards` for the list of labels. If migration
reports an invalid saved entry, select the intended boards in Configuration,
save, and restart Lurker.

### Reading and listening to digests

Expand **Source threads** under a topic to see the original links. The
number in parentheses shows how many links are available. **Other source
threads** lists the remaining threads included in the digest.

Lurker saves the opening of each playable section to disk and prepares
later passages as you listen. Updates and restarts reuse saved audio.
Shortening **Audio retention (hours)** leaves written digests intact.
Older passages play on demand. **Storage and backups** shows the disk
space used by Piper audio. App backups exclude these recordings.

## Morning brief and phone delivery

Configure discussion boards and a trusted Ollama server first. After generating
the board digests, choose **Morning brief → Create today’s brief** to try it
with the schedule off. Check the available boards first. The first successful
brief is final for that date, even if you later regenerate a board digest.
Use **Edition** to revisit it. Open **Full briefing and sources** to read
the stories. Expand **Source threads** under a story to see its links.

In Home Assistant, open **Morning brief → Edit prompt** to set the tone and
focus of future manual and scheduled reports. For example, try “Use dry humor.
Lead with technology and explain why posters disagree.” Clear the field and
save to restore the default. You can also set **Morning brief prompt** in
Configuration. Keep secrets out of this text. It goes to the configured model.
Existing editions stay unchanged. Source requirements and neutral phone
previews still apply. Board executive prompts remain separate.

For daily delivery, find your phone in **Developer tools → Actions**. In
Lurker’s **Configuration**, open **Morning brief** and enable **Schedule morning brief**.
Then open **Phone notifications** and enter the action under **Morning brief phones**.
Save and restart. In YAML, update the corresponding fields in both sections.

```yaml
morning_brief:
  briefing_enabled: true
  briefing_time: "08:00"
  briefing_language: English
  briefing_length: standard
  briefing_prompt: ""
notifications:
  notification_targets: []
  briefing_targets:
    - notify.mobile_app_my_iphone
  briefing_quiet_start: "22:00"
  briefing_quiet_end: "07:00"
```

Leave `briefing_targets` empty for in-app use only. Word cloud notifications
use their own `notification_targets`. The preview may appear on the lock
screen and travel through push services. Only add consenting devices.
Generated text can be inaccurate or offensive even with filtering enabled.
Tapping opens that date through Home Assistant Ingress. Expired links show
an unavailable message.

Choose a time after the overnight digests. The same sequential worker uses
today's available board themes and, where available, yesterday's for comparison.
It can report top stories, shifts, cross-board themes and disagreements.
No extra scraping is needed. Input is limited to about 48 KB of theme data.
The app flags shortened or omitted material. Invalid citations trigger one
more model attempt. Keep Ollama awake for the brief.

Missing and stale boards are excluded and partial samples are labelled.
If no board is usable, no brief is published. Lurker retries missing board
jobs hourly during the window and retries synthesis after 15 minutes on
failure. The window closes after three hours or at midnight, whichever comes
first. Yesterday’s briefing is never sent as today’s. After the window you
can still generate an in-app edition manually.

Quiet hours defer delivery within the window. An early manual edition is
eligible at the scheduled time. Changed board selections or an included
sample at least 24 hours old block delivery. Each phone gets at most one
attempt per edition, even across restarts. If a request times out or the app
stops during delivery, look for an unconfirmed attempt on the saved brief.
Home Assistant accepting the request does not confirm receipt on the phone.
Briefings, source links and delivery records expire with `digest_days`.
Upgrades retain existing digests and leave scheduled briefings off.

## Running a discussion digest

Choose **Discussion boards** independently of **Analytics boards**. Scheduled scrapes and
**Run now** fetch shared boards once. Extra discussion boards collect posts
only and can lengthen the cycle.

Choose a board in **Discussion digest**. **Refresh view** reloads the selected
edition and progress without starting a scrape or calling Ollama.

- **Generate /biz/** makes today's digest from posts collected for that board.
- **Collect & generate /fit/** appears when posts are missing or stale. It
  scrapes only the selected board, then queues its digest. During a scrape,
  additional boards wait in request order. Each board can be queued once.
  Collection continues while earlier digests generate. Restarting Lurker clears
  waiting requests.
- **Collect & generate all** scrapes every configured digest board, even
  when recent posts are available. Each board enters the generation queue
  after its own collection succeeds. If collection fails, its previous
  edition stays intact.
- **Generate saved** skips collection and counts only boards with usable
  recent samples.

Each board digest covers all available text posts from up to 12 highly
engaged threads. Longer discussions are processed in batches. Open a topic
to follow links to the original discussions. Source threads can expire.

Generation replaces today's edition only on success. **Rewrite summary**
updates only the executive summary of the selected edition.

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
  A background worker expires up to 32 exact inputs per batch while the scraper
  is idle. It waits five seconds between active batches, checks again after a
  minute when caught up and resumes after restart. It always preserves the latest
  exact image for each board and focus while its scrape remains in history.
  After expiry, the gallery and image links show **Drawn from topic history**
  when stored terms are available. These images use the saved display label and
  distinct-post frequency for each retained topic. Reducing the setting
  permanently releases expired inputs. Increasing it affects future retention.

  **Storage and backups** shows the estimated backlog, expired inputs and space
  reclaimed since startup. The estimate can include protected or legacy entries
  until the worker finishes checking them. SQLite can reuse free pages immediately.
  Where incremental reclamation is available, the worker also trims up to 256
  pages per pass. Disk and backup sizes may take longer to fall.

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
