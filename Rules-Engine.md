# ⚡ Rules Engine

Saved a paper and got “Just a moment…” instead of the article? Even a page that returned `200 OK` can be a CAPTCHA. Use **Rules** to tag block pages automatically, find older copies with the same problem, and [retry failed captures](#what-can-i-automate).

A `Crawl` collects URLs. Each saved page is a `Snapshot`. Each [plugin](https://github.com/ArchiveBox/abx-plugins) reports its work on that page as an `ArchiveResult`.

Open [the Web UI](Usage#ui-usage) → **Admin → Rules** (`/admin/rules/`). Pick an existing rule to edit, or click **New rule**.

![Rules and the Snapshot search for HTTP 429 responses](screenshots/rules/429.png)

## What can I automate?

- 🏷️ **Find block pages** — `Tag-blocked-snapshots` adds `blocked` when a capture ends on an HTTP error, a login redirect, or a recognizable challenge page. A solved CAPTCHA followed by the article is a successful capture.
- ↻ **Retry failed captures** — `Auto-retry-failed-snapshots` checks for failures periodically and starts a new crawl after a delay. Each attempt gets its own snapshot.
- 🚫 **Skip unwanted links** — `Exclude-Amazon-ads` and `Exclude-GitHub-Actions-job-logs` append URL patterns to [`DISCOVERED_URL_DENYLIST`](Configuration) before a crawl starts. Follow links to products and source code while skipping ad clicks and build logs.
- 🔗 **Save the links on a page** — Tag a conference program `depth=1`. `Set-depth-via-tags` starts a new crawl that follows links one level deep, e.g. from the program to each paper. [`ONLY_NEW`](Configuration#only_new) skips links you've already saved.

## How a rule works

    Object type    Event                 Snapshot search    Actions
    Snapshot ----> Capture completed --> HTTP 429? -- yes -> Add tags
                                            |                blocked
                                            no
                                            |
                                           Stop

**🏷️ Tag pages that returned HTTP 429 (Too Many Requests)**

1. Choose `Snapshot` → `Capture completed`.
2. Paste this into [`Snapshot search`](Setting-up-Search). Both conditions check Chrome’s response for the page itself, so a missing image won’t count.

       archiveresult__chrome__on_snapshot__30_chrome_navigate__failed__output_json__status__iregex:"^429$" OR
       archiveresult__chrome__on_snapshot__30_chrome_navigate__failed__output_str__iregex:"^HTTP 429"

3. Choose `Add tags` and enter `blocked`. Click **Preview** to inspect the matching pages, then **Save rule**.

**🔗 Follow links only on GitHub issue lists**

1. Choose `Snapshot` → `Capture completed`.
2. Search for `domain:github.com url__iendswith:/issues crawl__max_depth__exact:0`.
3. Choose `Start a new crawl` → `Depth 1` → `Only new URLs`.

ArchiveBox follows links from [the issue list](https://github.com/ArchiveBox/ArchiveBox/issues) to individual issues. Checking `max_depth` keeps the new copy of the list from starting another crawl.

## When do rules run?

    New event -----------+
    Check periodically --+--> Match --> Event input --> Run actions in order
    Run now -------------+       |           |
                                 |           +--> Preview (up to 5)
                                 +--------------> Dry run (count all)

| Choose | What happens |
| --- | --- |
| `Enabled` | Apply the rule as events happen, e.g. when you add a tag. |
| `Check periodically` | Recheck a saved `Snapshot search` over time, e.g. find a capture that's been running for two days. |
| `Preview` | See the first five matches, their `Event input` and `Planned actions`. |
| `Dry run` | Count all matches without running any actions. |
| `Run now` | Apply the saved rule to existing records in batches. Follow progress in `Activity`, pause, resume or cancel. |

To tag past captures, open `Tag-blocked-snapshots` → **Preview** → **Dry run**. Check the count in **Activity**, then open the rule and click **Run now**. You can run a saved rule once with `Enabled` off.

![Preview of matching pages and actions in the Rules editor](screenshots/rules/preview.png)

## Which records match?

| Object type | Event | As it happens | `Run now` |
| --- | --- | --- | --- |
| `Snapshot` | `Capture completed` | A page finishes capturing | Finished snapshots with no pending retry |
| `Snapshot` | `Tagged` | You add a tag | Each matching tag on each snapshot |
| `Snapshot` | `Added to folder` | A page enters a folder | Current members, including Smart Folders |
| `Snapshot` | `Before capture` | Just before plugins run | Pages still waiting for capture |
| `Crawl` | `Before queuing` | Before links are queued | Queued crawls |
| `Crawl` | `Completed` | The crawl finishes | Finished crawls, including [scheduled crawls](Scheduled-Archiving) |
| `ArchiveResult` | `Capture completed` | One plugin finishes | Finished plugin results, including failures |
| `Process` | `Exited` | A command exits | Commands that have exited |
| `ImporterRun` | `Completed` | An import ends | Finished imports, including failures |
| `Snapshot` | `Relationship added` | A relationship changes, e.g. a tag is added | One match per populated relationship |
| Any object | `Created`, `Updated` | A record is saved | Existing records with their current fields |

Open **Events** for the full list. Plugins can supply matches for custom events. `Run now` uses current records. `Deleted`, `Untagged` and `Removed from folder` need the original change and run when it happens.

## What does each action receive?

New events and `Run now` pass the same fields to the same actions. Expand `Event input` in **Preview** to see the JSON for a match. For example, `Any tag` on a paper tagged `research` and `physics` gives two matches, each with its own `tag_name`.

- **Add tags**, **Move to folder** and **Set visibility** act on the matching snapshot.
- **Send HTTP request** fills in fields like `{{url}}`, `{{tag_name}}` and `{{event}}` in the URL, headers and JSON body. Send `{"paper": "{{url}}", "topic": "{{tag_name}}"}` to your reading list.
- **Run a Python snippet** and **Run a shell command** receive the full JSON on stdin. The first three arguments are `id`, `object_type` and `event`. Folder events add `folder_id` as the fourth.

If an action fails or times out, **Stop the sequence if any fail** skips the remaining actions for that match. The next match still runs. **Stop processing other rules** ends the list of rules for that event after a successful match.
