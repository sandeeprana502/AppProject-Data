# In-Brief backend (AppProject)

GitHub Actions schedules this every 3 hours and can also be started on demand. The cron uses UTC and is set away from the top of the hour to reduce queue delays; in India, its nominal times are 02:47, 05:47, 08:47, 11:47, 14:47, 17:47, 20:47 and 23:47 IST. GitHub Actions scheduling is best-effort: runs can still be delayed or dropped during high load. It collects science news, adds AI summaries, and saves JSON files that the Flutter app downloads. No server, no hosting bill.

```
sources.json --> fetch_news.py --> data/news.json ------> summarize_news.py --> data/summarized_news.json --> app
                                                              |        ^
                                                              v        |
                                            Ollama (Llama 3.2)   data/ai_summaries.json (cache)
```

`AppProject` is the private backend. After a successful **Fetch News** run, its **Sync Public JSON** workflow publishes only `data/summarized_news.json` and this README to the public `AppProject-Data` repository.

## Files

| File | Purpose |
|---|---|
| `sources.json` | Source list and settings. Edit this to add, remove or fix a source or category |
| `fetch_news.py` | Fetch, clean, tag, remove near-duplicate stories, keep up to 7 days, mark new IDs |
| `summarize_news.py` | Read article text, ask the AI, validate, cache, build the app feed |
| `requirements.txt` | Python libraries (`requests`, `feedparser`, `trafilatura`) |
| `.github/workflows/*.yml` | Schedule (`17 */3 * * *`, UTC) and the manual **Run workflow** button |
| `data/news.json` | Original news and `new_item_ids` from the latest fetch |
| `data/ai_summaries.json` | Cache of accepted AI results. Do not delete it |
| `data/summarized_news.json` | **What the app reads first** |
| `data/run_log.json` | Each source `ok` or `failed`, with the error |
| `.github/workflows/sync-json.yml` | Publishes the app feed and this README to `AppProject-Data` |
| `merge_sources.py`, `sources_additions.json` | Optional: add a prepared batch of sources safely |

## Sources and categories

Each entry in `sources.json` has `name`, `category`, `type`, `url`, `licence` (`open` or `check`) and `full_summary`. Optional: `enabled`, `max_age_days`, `article_text`, `og_image`, `note`.

- **Categories are free text.** The fetcher copies the `category` to each article. The app builds its chips from the categories in the downloaded news, so a new category appears after the next refresh. Keep the spelling consistent, because `Health` and `health` count as two topics.
- **Types the fetcher knows:** `feed`, `usgs`, `eonet`, `apod`, `europepmc`, `biorxiv`, `guardian`, `sportsdb`. A new kind of API needs a new function in `fetch_news.py`.
- Published stories must have at least 40 complete, useful words; newly generated descriptions target 40-50 words. Short, incomplete, or visibly truncated source text is excluded. Similar stories in the same category are conservatively deduplicated; separate Disaster & Weather events are preserved.
- **`open` sources** get a 40-50 word summary when enough readable article text is available. **`check` sources** are excluded from the app feed until their terms are confirmed.
- A broken source never stops the others. Its address is the first thing to check in `run_log.json`.
- **PIB currently returns HTTP 403** for its configured RSS endpoint, including from the GitHub runner. This is a denial by PIB's server, not a feed parsing error. The workflow keeps prior PIB stories and reports the failure; a reliable fix requires PIB to permit access or provide an authorized feed endpoint. Do not substitute Google News RSS: its feed terms restrict use to personal, non-commercial feed readers.

### Add or fix a source
1. Edit `sources.json`.
2. **Actions → Fetch News → Run workflow**.
3. Open `data/run_log.json`. Fix any `failed` source (usually the `url`) and run again.

## AI summaries

| Setting | Name |
|---|---|
| Runtime | Ollama on the GitHub Actions runner (no AI API key) |
| Model | `llama3.2:3b` |

Each workflow fetch marks newly added or source-updated open-license stories in `data/news.json`. The workflow commits the fetched baseline before starting Ollama, so a failed or canceled summarization run does not cause the same stories to be queued again; the next run summarizes only stories newly fetched or changed in that run. If `news.json` is missing, the first run creates a baseline without queueing all existing feed entries; subsequent runs queue only new or changed stories. Articles are retained for up to 7 days in `news.json`, `ai_summaries.json`, and `summarized_news.json` (a shorter source-specific limit still applies). Eligible stories are summarized in batches of 10; failed model calls are split into smaller batches and retried. Previously fetched stories are skipped and their cached summaries are reused. Existing Gemini summaries are not regenerated. Accepted results are saved in `data/ai_summaries.json`. If the source text is insufficient or the answer is rejected, a complete 40-50 word source description may be used (`summary_by: extract`); otherwise the article is omitted.

To check what you got, look at `summary_by` on each article, not at `provider` at the top of the file.

The workflow caches the model files between jobs and skips model setup when no new stories are found. The first run with new stories downloads about 2 GB; cache eviction or a changed model tag requires another download. To use the smaller 1B model, change `OLLAMA_MODEL` to `llama3.2:1b` in `.github/workflows/fetch.yml` (about 1.3 GB); 3B is the default for better instruction following and summaries. The runner uses CPU inference, and the workflow allows up to 360 minutes (6 hours) per job.

Stories stay in the feed for up to 7 days. A source may have a shorter `max_age_days` value in `sources.json`; longer source overrides are capped at 7 days. Older stories and their cached summaries are pruned on the next successful fetch.

## Article fields

`id, title, summary, category, source, author, url, published, image`, plus after AI processing (some may be missing):
`original_title`, `original_summary`, `summary_by` (`ollama` or `extract`), `content_source` (`article` or `rss`), `flow` (3 to 5 short steps).

## Rules to keep

1. Keep API keys in GitHub secrets, never in the code.
2. Do not delete `ai_summaries.json` without accepting the cost of re-summarising everything.
3. Show a summary and a link, never a full article. Show pictures only from open sources.
4. After a big change, read the Actions log and `run_log.json`.

## Public feed address used by the app

`https://raw.githubusercontent.com/sandeeprana502/AppProject-Data/main/data/summarized_news.json`

The app falls back to the copy saved on the phone if it cannot reach this public feed. GitHub caches the file for a few minutes.

## Next checks

- Run the fetch workflow and open `data/run_log.json`.
- Confirm new categories appear in `summarized_news.json` or `news.json`.
- `flutter analyze`, test on a phone, then `flutter build apk --release`.
