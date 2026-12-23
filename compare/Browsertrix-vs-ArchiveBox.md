| Browsertrix live crawl | ArchiveBox crawl details |
| :---: | :---: |
| <img src="https://webrecorder.net/_astro/browsertrix-watch-crawl.SsDr3xzL_ZwaTgn.avif" alt="Browsertrix live crawl" width="420"> | <img src="https://archivebox.io/screenshots/crawl-detail-desktop.png" alt="ArchiveBox crawl details" width="420"> |

<details open><summary>🕸️ <strong>Schedule crawls</strong></summary>

| Feature | [Browser&#8203;trix](https://webrecorder.net/browsertrix/) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox) |
| :--- | :---: | :---: |
| 🗓️ Daily, weekly & monthly | ✅ | ✅ |
| ⏰ Custom cron schedules | ✅ | ✅ |
| ▶️ Rerun on demand | ✅ | ✅ |
| 🔐 Reuse login & limits | ✅ | ✅ |

</details>

<details open><summary>🎯 <strong>URL allowlists &amp; denylists</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/frontend/src/features/crawl-workflows/workflow-editor.ts#L3878-L3947) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/config/rule_views.py#L18-L51) |
| :--- | :---: | :---: |
| 🔣 Regex | [✅](https://github.com/webrecorder/browsertrix-crawler/blob/v1.15.6/src/util/seeds.ts#L190-L250) | [✅](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/config/rule_views.py#L18-L51) |
| 🗂️ Common presets | [✅](https://github.com/webrecorder/browsertrix/blob/v1.27.3/frontend/src/features/crawl-workflows/workflow-editor.ts#L3878-L3947) | [✅](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/templates/config/url_rules_control.html#L5-L39) |
| 🔍 Preview matches | [✅](https://github.com/webrecorder/browsertrix/blob/v1.27.3/frontend/src/features/crawl-workflows/exclusion-editor.ts#L73-L97) | [✅](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/config/rule_views.py#L91-L141) |
| ✏️ Edit ex&shy;clusions mid-crawl | [✅](https://github.com/webrecorder/browsertrix/blob/v1.27.3/backend/btrixcloud/crawls.py#L644-L684) | [✅](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/crawls/admin.py#L663-L679) |

</details>

<details open><summary>⏱️ <strong>Crawl limits</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/frontend/src/features/crawl-workflows/workflow-editor.ts#L1945-L1992) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/domains/forms.py#L26-L53) |
| :--- | :---: | :---: |
| 📏 Page & depth limits | ✅ | ✅ |
| ⏱️ Time & size limits | ✅ | ✅ |
| 🪟 Parallel captures | Browser windows | Tabs |
| 🚦 Throttling | Page delays | Domain & IP limits |

</details>

<details><summary>🔐 <strong>Reuse a login</strong></summary>

| Feature | [Browser&#8203;trix](https://docs.browsertrix.com/user-guide/browser-profiles/configure-sites/) | [Archive&#8203;Box](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/src/lib/cookieSync.ts) |
| :--- | :---: | :---: |
| 🔑 Saved logins | Browser profiles | Personas |
| 🗓️ Reuse on scheduled crawls | ✅ | ✅ |
| 🍪 Import browser cookies | — | Selected sites |
| 🔍 Check login status | X, Facebook, Instagram | — |

</details>

<details><summary>🌐 <strong>Browser settings</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/frontend/src/features/crawl-workflows/workflow-editor.ts#L2295-L2398) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/chrome/config.json#L347-L398) |
| :--- | :---: | :---: |
| 🌐 Language & user agent | ✅ | ✅ |
| 📱 Mobile layout | Crawler CLI | ✅ |
| 🛡️ Ad blocking | ✅ | ✅ |
| 🔀 Per-site proxies | Crawler CLI | — |
| 🕰️ Time zone & pixel ratio | — | ✅ |

</details>

<details><summary>🖱️ <strong>Scroll &amp; click</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/autoscroll.ts#L185-L229) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/infiniscroll/on_Snapshot__45_infiniscroll.js#L591-L686) |
| :--- | :---: | :---: |
| 🖱️ Infinite scroll | ✅ | ✅ |
| ➕ Click “show more” | ✅ | ✅ |
| 🎯 Click by CSS selector | Autoclick | Browser script |

</details>

<details><summary>🎞️ <strong>Load media</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/autoplay.ts#L121-L162) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/playwright/on_Snapshot__31_playwright.js#L32-L66) |
| :--- | :---: | :---: |
| ▶️ Start playback | Built in | Browser script |
| 🎬 Download media | Direct media URLs | Video, audio & subtitles |
| 🖼️ Lazy-loaded images | ✅ | Infinite scroll |
| 🛑 Block requests | URL & iframe | Ads |

</details>

<details><summary>🧩 <strong>Browsertrix behaviors</strong></summary>

| Feature | [Browser&#8203;trix](https://docs.browsertrix.com/user-guide/behaviors/) | [Archive&#8203;Box](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/README.md#use-puppeteer) |
| :--- | :---: | :---: |
| 🧩 Browser&#8203;trix behaviors | Built in | [Puppeteer script](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/README.md#use-puppeteer) |
| 🎥 During WACZ recording | Built in | Optional Autopilot |

</details>

<details><summary>🎬 <strong>Replay clicks &amp; forms</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-crawler/blob/v1.15.6/src/util/flowbehavior.ts#L361-L467) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/stagehand/on_Snapshot__31_stagehand.js#L67-L128) |
| :--- | :---: | :---: |
| 🖱️ Replay clicks & forms | Recorded steps | Scripts or prompts |
| ⏳ Wait for page conditions | Recorded steps | Browser script |

</details>

<details><summary>💻 <strong>Browser scripts</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-crawler/blob/v1.15.6/src/crawler.ts#L1387-L1395) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/playwright/on_Snapshot__31_playwright.js#L32-L66) |
| :--- | :---: | :---: |
| 🧑‍💻 Puppeteer | Custom driver | Plugin hook |
| 🎭 Play&#8203;wright | — | Plugin hook |
| 🪟 Control the open tab | ✅ | ✅ |

</details>

<details><summary>🤖 <strong>AI automation</strong></summary>

| Feature | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/stagehand/README.md) |
| :--- | :---: | :---: |
| 🗣️ Plain English prompts | ❌ | <details><summary>✅</summary>[Stagehand](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/stagehand/README.md)<br>[browser-harness](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/browserharness/README.md)</details> |
| 🤖 Built-in agent | ❌ | [Archive&#8203;Box Agent](https://archivebox.io/screenshots/#ai-agent) |

</details>

<details><summary>📥 <strong>Collect URLs in bulk</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/frontend/src/features/crawl-workflows/workflow-editor.ts#L3878-L3945) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/2cb19c5a7a5d5be7f38bceb6a90c51f584d437ea/archivebox/domains/forms.py#L127-L156) |
| :--- | :---: | :---: |
| 📋 Paste or upload URL lists | ✅ | ✅ |
| 🗺️ Sitemaps | Optional date filters | ✅ |
| 📚 Import book&#8203;marks & history | — | HTML, CSV, Safari |
| 🔄 Scheduled imports | — | Feeds, accounts & Sheets |
| 🤖 Generate & repair importers | — | Archive&#8203;Box Agent |

</details>

<details><summary>📡 <strong>Control a running crawl</strong></summary>

| Feature | [Browser&#8203;trix](https://docs.browsertrix.com/user-guide/running-crawl/) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/crawls/admin.py#L959-L1028) |
| :--- | :---: | :---: |
| ⏯️ Pause & resume | ✅ | ✅ |
| 🧹 Remove queued URLs | ✅ | ✅ |
| 🪟 Change browser count | ✅ | — |
| ⏹️ Stop an active crawl | Keep or discard | Seal crawl |

</details>

<details><summary>📊 <strong>Monitor captures</strong></summary>

| Feature | [Browser&#8203;trix](https://docs.browsertrix.com/user-guide/running-crawl/) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/progressmonitor/frames.py#L26-L84) |
| :--- | :---: | :---: |
| 📺 Watch live browsers | ✅ | ✅ |
| 📋 Queue progress | Queued URLs | Queue counts |
| 📜 Logs & errors | Per page & behavior | Per capture & plugin |
| 🔁 Retry failed plugins | — | ✅ |

</details>

<details><summary>📸 <strong>Screenshots, text &amp; PDFs</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-crawler/blob/v1.15.6/src/crawler.ts#L1426-L1459) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/screenshot/on_Snapshot__51_screenshot.js) |
| :--- | :---: | :---: |
| 📸 Viewport screen&#8203;shots | ✅ | ✅ |
| 📜 Full-page screen&#8203;shots | ✅ | ✅ |
| 📄 Extract page text | Before or after scripts | Article text |
| 📄 Print page to PDF | Custom driver | PDF plugin |

</details>

<details><summary>🧱 <strong>Save rendered HTML</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-crawler/commit/43bc6cb5fabe8f5fad7bf244d8c7e0dd912e1a2f) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/dom/on_Snapshot__53_dom.js) |
| :--- | :---: | :---: |
| 🧱 Rendered DOM | WARC (Crawler beta) | HTML |
| 📄 Single-file copies | — | Single&#8203;File & MHTML |

</details>

<details><summary>📦 <strong>Save WARC &amp; WACZ</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-crawler/blob/v1.15.6/src/crawler.ts#L2259-L2288) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/wget/on_Snapshot__35_wget.finite.bg.py#L159-L187) |
| :--- | :---: | :---: |
| 📦 WARC files | ✅ | ✅ |
| 📼 WACZ recording | ✅ | ✅ |
| 🗃️ Combine WARCs | ✅ | — |
| 📇 Stand&shy;alone CDX index | ✅ | — |

</details>

<details><summary>🗓️ <strong>Revisit older captures</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/frontend/src/pages/org/collection-detail/collection-detail.ts#L309-L325) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/2cb19c5a7a5d5be7f38bceb6a90c51f584d437ea/archivebox/core/models.py#L4993-L5033) |
| :--- | :---: | :---: |
| 📅 Replay by date | ✅ | ✅ |
| ⏳ Nearest capture via Memento | — | ✅ |

</details>

<details><summary>📊 <strong>Check capture quality</strong></summary>

| Feature | [Browser&#8203;trix](https://docs.browsertrix.com/user-guide/qa-review/) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/archivewebpage/on_Snapshot__65_archivewebpage_stop.js#L435-L471) |
| :--- | :---: | :---: |
| 🔎 Recording checks | Replay vs. original | Size & URL count |
| 🚨 Find failures | Missing requests | Failed plugins |
| 📊 Score text & screen&#8203;shots | ✅ | — |
| 🎲 Sample pages | Random or filtered | — |

</details>

<details><summary>🔎 <strong>Search saved pages</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/backend/btrixcloud/pages.py) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/search/interpreter.py) |
| :--- | :---: | :---: |
| 🔎 Titles & URLs | ✅ | ✅ |
| 📰 Full text | Replay&#8203;Web.&#8203;page | ✅ |
| 🔡 OCR | — | ✅ |
| 🧠 Semantic search | — | <details><summary>✅ Word2Vec</summary>[MiniLM, Browser&#8203;Vec or custom](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/search_backend_word2vec/config.json#L86-L109)</details> |
| ⚡ Search 1.5 TB on S3 | — | &lt;100 ms |

</details>

<details><summary>🎛️ <strong>Narrow results</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/backend/btrixcloud/pages.py#L684-L736) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/search/language.py#L114-L234) |
| :--- | :---: | :---: |
| 📆 URL & date filters | ✅ | ✅ |
| 📊 Filter by capture results | QA scores & notes | Plugin results |
| 🧮 Nested logic | — | AND, OR, ~ |
| 🔗 Django lookups | — | <details><summary>✅</summary>[Related fields](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/search/language.py#L114-L234)<br>JSON keys<br>Plugin results</details> |
| 📂 Saved searches | — | Smart Folders |
| 🔗 Incoming & outgoing links | — | ✅ |

</details>

<details><summary>⚡ <strong>Rules &amp; webhooks</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/backend/btrixcloud/crawlconfigs.py#L2185-L2194) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/api/webhook_events.py#L246-L266) |
| :--- | :---: | :---: |
| ▶️ Start crawls via API | ✅ | ✅ |
| 🔔 Event web&#8203;hooks | Crawls, QA & col&shy;lections | <details><summary>✅ Any event</summary>[Any regis&shy;tered model](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/api/webhook_events.py#L246-L266)</details> |
| 🐍 Python, shell & CLI actions | — | [✅](https://github.com/ArchiveBox/ArchiveBox/wiki/Rules-Engine) |
| 🎯 Preview matching records | — | ✅ |

</details>

<details><summary>🔔 <strong>Send updates</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/backend/btrixcloud/crawls.py#L1288-L1316) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/api/webhook_actions.py#L26-L43) |
| :--- | :---: | :---: |
| 📬 HTTP no&shy;tifications | Retry delivery | Events or schedules |
| ✉️ Email on auto-pause | ✅ | — |
| 💬 Send captures to chat | — | Chat Bot |

</details>

<details><summary>🛠️ <strong>Extend the crawler</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-crawler/blob/v1.15.6/src/util/argParser.ts#L668-L675) | [Archive&#8203;Box](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/README.md#use-puppeteer) |
| :--- | :---: | :---: |
| 🧩 Java&#8203;Script behaviors | ✅ | ✅ |
| 🧩 Custom extensions | Files, URLs, Git | 100+ plugins |
| 🎯 Choose per crawl | ✅ | ✅ |

</details>

<details><summary>👥 <strong>Publish a collection</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/frontend/src/features/collections/collection-items-dialog.ts#L438-L545) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/permissions.py) |
| :--- | :---: | :---: |
| 🌍 Public & unlisted links | ✅ | ✅ |
| 📚 Publish a col&shy;lection | Replay gallery | Static website |
| 📦 Add manual captures | WACZ uploads | Browser uploads |

</details>

<details><summary>🗂️ <strong>Browse the library</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/frontend/src/features/archived-items/replay-page-list.ts#L236-L257) | [Archive&#8203;Box](https://archivebox.io/screenshots/#snapshots-grid) |
| :--- | :---: | :---: |
| 📋 Browse saved pages | Titles, URLs & dates | Grid or list |
| 🖼️ Col&shy;lection covers | Choose a page | — |
| 🎬 Media views | — | PDFs, videos & podcasts |
| 🕸️ Link graph | — | ✅ |

</details>

<details><summary>🗃️ <strong>Bulk actions</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/frontend/src/features/collections/collection-items-dialog.ts#L983-L1066) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/admin_snapshots.py#L881-L893) |
| :--- | :---: | :---: |
| 📂 Organize selections | Add to col&shy;lections | Move & tag |
| 🗑️ Bulk delete | Dependency checks | ✅ |
| 🔁 Retry failed captures | — | ✅ |

</details>

<details><summary>📤 <strong>Download an archive</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/frontend/src/features/crawl-workflows/workflow-action-menu/workflow-action-menu.ts#L220-L241) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/2cb19c5a7a5d5be7f38bceb6a90c51f584d437ea/archivebox/domains/exports.py#L261-L308) |
| :--- | :---: | :---: |
| 📦 Col&shy;lection WACZ | ✅ | ✅ |
| 📋 Export filtered records | — | CSV, JSONL, RSS, TXT |
| 🌍 Static HTML ZIP | — | Local links |
| 📜 Download crawl logs | ✅ | — |

</details>

<details><summary>💽 <strong>Back up &amp; restore</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/backend/btrixcloud/background_jobs.py#L292-L339) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/wiki/Upgrading) |
| :--- | :---: | :---: |
| 💾 Back up metadata | Or&shy;ganization JSON | Database |
| 📂 Back up files | Bucket replicas | Data folder |
| ♻️ Restore | Import or&shy;ganization JSON | Rescan or restore files |

</details>

<details><summary>🧾 <strong>File integrity</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-crawler/blob/v1.15.6/src/util/wacz.ts) | [Archive&#8203;Box](https://plugins.archivebox.io/#hashes) |
| :--- | :---: | :---: |
| 🔐 Integrity checks | WACZ signatures | File hashes |
| 🕰️ Timestamp proofs | — | [Open&#8203;Time&#8203;stamps](https://plugins.archivebox.io/#opentimestamps) |
| 🧾 Server response proofs | — | TLSNotary |

</details>

<details><summary>💽 <strong>Store files in S3</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/backend/btrixcloud/storages.py) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/wiki/Setting-Up-Storage) |
| :--- | :---: | :---: |
| ☁️ S3 storage | ✅ | ✅ |
| 🖥️ Local files | Crawler CLI | ✅ |
| 📡 Replay from remote storage | ✅ | ✅ |

</details>

<details><summary>♻️ <strong>Avoid duplicate storage</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-crawler/blob/v1.15.6/src/util/recorder.ts#L2020-L2059) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/2cb19c5a7a5d5be7f38bceb6a90c51f584d437ea/archivebox/core/collection_dedupe.py#L205-L227) |
| :--- | :---: | :---: |
| ♻️ Duplicate detection | Web responses | Identical files |
| 🗂️ Reuse across crawls | By col&shy;lection | Owner, persona & access |

</details>

<details><summary>🔌 <strong>Connect other apps</strong></summary>

| Feature | [Browser&#8203;trix](https://docs.browsertrix.com/api/) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/2cb19c5a7a5d5be7f38bceb6a90c51f584d437ea/archivebox/mcp/server.py#L433-L521) |
| :--- | :---: | :---: |
| 🔌 REST API | ✅ | ✅ |
| ⌨️ CLI | ✅ | ✅ |
| 🤖 MCP | — | ✅ |

</details>

<details><summary>🔐 <strong>Access &amp; sharing</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix/blob/v1.27.3/backend/btrixcloud/models.py#L145-L151) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/settings.py#L138-L175) |
| :--- | :---: | :---: |
| 🔒 Private, unlisted & public | Per col&shy;lection | Per page or crawl |
| 🔑 LDAP, OIDC & SAML | — | ✅ |

</details>

<details><summary>🖥️ <strong>Hosting</strong></summary>

| Feature | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-crawler/blob/v1.15.6/src/main.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/cli/archivebox_add.py#L400-L423) |
| :--- | :---: | :---: |
| 💻 Local crawl | Crawler CLI | Archive&#8203;Box CLI |
| 🖥️ Self-hosting | Kubernetes | Docker or native |

</details>

| Browsertrix replay comparison | ArchiveBox site replay |
| :---: | :---: |
| <img src="https://webrecorder.net/_astro/browsertrix-screenshot-review-crawl.CcfJd4aI_ZQBWMF.avif" alt="Browsertrix replay comparison" width="420"> | <img src="https://archivebox.io/screenshots/saved-site-replay-desktop.png" alt="ArchiveBox site replay" width="420"> |

<details><summary>🌐 <strong>ArchiveWeb.page</strong></summary>

| Action | [Browser&#8203;trix](https://github.com/webrecorder/archiveweb.page/blob/2241bc794c616ed2c8ccf8a841455ba02654da65/src/ui/upload.ts#L386-L432) | [Archive&#8203;Box](https://plugins.archivebox.io/#archivewebpage) |
| :--- | :---: | :---: |
| 📦 WACZ recording | Upload session | Record per page |

</details>

<details><summary>🌐 <strong>ReplayWeb.page</strong></summary>

| Action | [Browser&#8203;trix](https://app.browsertrix.com/explore/webrecorder/collections/webrecorder-websites) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/2cb19c5a7a5d5be7f38bceb6a90c51f584d437ea/archivebox/domains/wacz.py#L1-L46) |
| :--- | :---: | :---: |
| ▶️ Replay col&shy;lections | ✅ | ✅ |

</details>

<details><summary>🌐 <strong>X (Twitter)</strong></summary>

| Action | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/site/twitter.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 🔖 Import book&#8203;marks | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| 📥 Import posts & replies | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| ❤️ Import likes | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| 🧵 Read threads | — | [✅](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/twitter.ts) |
| 💬 Expand quoted posts | ✅ | [✅](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/site/twitter.ts) |
| 🎞️ Save post media | ✅ | [Photos & video](https://plugins.archivebox.io/#gallerydl) |
| 🔎 Save search results | — | Media |

</details>

<details open><summary>🌐 <strong>YouTube</strong></summary>

| Action | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/site/youtube.ts) | [Archive&#8203;Box](https://plugins.archivebox.io/#importer_rss) |
| :--- | :---: | :---: |
| 📺 Follow channels | Crawl | [RSS](https://plugins.archivebox.io/#importer_rss) |
| 📁 Save playlists | ✅ | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/ytdlp/config.json#L140-L155) |
| 🕒 Watch Later | — | [Signed in](https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/extractor/youtube/_redirect.py) |
| 👍 Liked videos | — | [Signed in](https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/extractor/youtube/_redirect.py) |
| 🎬 Download videos | — | [Video & audio](https://plugins.archivebox.io/#ytdlp) |
| 💬 Trans&#8203;cripts | — | [✅](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/youtube.ts#L403-L425) |
| ⏱️ Jump to playback | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/ytdlp/templates/full.html#L165-L184) |

</details>

<details><summary>🌐 <strong>Instagram</strong></summary>

| Action | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/site/instagram.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 📥 Import account activity | — | [Posts, likes, follows](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| 📸 Save carousels | ✅ | [✅](https://plugins.archivebox.io/#gallerydl) |
| 🎞️ Download Reels | — | [✅](https://plugins.archivebox.io/#gallerydl) |
| 🕑 Stories & High&#8203;lights | ✅ | [✅](https://plugins.archivebox.io/#gallerydl) |
| 💬 Expand comments | ✅ | [✅](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/site/instagram.ts) |

</details>

<details><summary>🌐 <strong>Facebook</strong></summary>

| Action | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/site/facebook.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 📥 Import account activity | — | [Posts, photos, likes](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| 💬 Expand comments | ✅ | [✅](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/site/facebook.ts) |
| 📷 Save photos | ✅ | [✅](https://plugins.archivebox.io/#gallerydl) |
| 🎬 Download videos | — | [✅](https://plugins.archivebox.io/#ytdlp) |
| 👥 Crawl groups | ✅ | — |

</details>

<details><summary>🌐 <strong>Bluesky</strong></summary>

| Action | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/site/bsky.ts) | [Archive&#8203;Box](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/site/bsky.ts#L44-L63) |
| :--- | :---: | :---: |
| 🧵 Read threads | — | [✅](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/bluesky.ts) |
| 🎞️ Download videos | — | [✅](https://github.com/yt-dlp/yt-dlp/blob/2026.12.12/yt_dlp/extractor/bluesky.py) |
| 📸 Save post media | — | [Feeds, lists, likes](https://github.com/mikf/gallery-dl/blob/v1.32.22/gallery_dl/extractor/bluesky.py#L243-L280) |
| 🌐 Multilingual replay | ✅ | [✅](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/site/bsky.ts#L44-L63) |

</details>

<details><summary>🌐 <strong>Telegram</strong></summary>

| Action | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/site/telegram.ts) | [Archive&#8203;Box](https://plugins.archivebox.io/#telegram) |
| :--- | :---: | :---: |
| 📜 Scroll public channels | ✅ | ✅ |
| 💬 Posts & comments | — | ✅ |

</details>

<details><summary>🌐 <strong>TikTok</strong></summary>

| Action | [Browser&#8203;trix](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/src/site/tiktok.ts) | [Archive&#8203;Box](https://plugins.archivebox.io/#ytdlp) |
| :--- | :---: | :---: |
| 🎥 Open profile videos | ✅ | ✅ |
| 💬 Expand comments | ✅ | ✅ |
| 📥 Download video & audio | — | ✅ |
| 🕑 Stories & saved posts | — | ✅ |

</details>

<details><summary>🌐 <strong>Reddit</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 🔖 Import saved posts | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| 💬 Import saved comments | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| 📥 Your posts & replies | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| 🧵 Read replies | — | [✅](https://plugins.archivebox.io/#mercury) |
| 🎥 Download video | — | [✅](https://plugins.archivebox.io/#ytdlp) |
| 🖼️ Download galleries | — | [✅](https://plugins.archivebox.io/#gallerydl) |
| 📡 Subreddit feeds | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L108) |

</details>

<details><summary>🌐 <strong>Pinterest, Flickr &amp; Imgur</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/mikf/gallery-dl/blob/v1.32.22/gallery_dl/extractor/pinterest.py#L260-L359) |
| :--- | :---: | :---: |
| 📌 Pinterest pins | — | [Board sections](https://github.com/mikf/gallery-dl/blob/v1.32.22/gallery_dl/extractor/pinterest.py#L260-L359) |
| ⭐ Flickr favorites | — | [✅](https://github.com/mikf/gallery-dl/blob/v1.32.22/gallery_dl/extractor/flickr.py#L214-L224) |
| 🖼️ Imgur albums | — | [✅](https://github.com/mikf/gallery-dl/blob/v1.32.22/gallery_dl/extractor/imgur.py#L90-L125) |
| 📽️ Download videos | — | [✅](https://github.com/yt-dlp/yt-dlp/blob/2026.12.12/yt_dlp/extractor/pinterest.py) |

</details>

<details><summary>🌐 <strong>WhatsApp</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/whatsapp/on_Snapshot__53_whatsapp.js#L7-L51) |
| :--- | :---: | :---: |
| 📣 Channel updates | — | ✅ |

</details>

<details><summary>🌐 <strong>Vimeo, Twitch &amp; SoundCloud</strong></summary>

| Action | [Browser&#8203;trix](https://github.com/webrecorder/wabac.js/blob/v2.28.0/src/rewrite/dsruleset.ts#L44-L49) | [Archive&#8203;Box](https://github.com/webrecorder/wabac.js/blob/v2.27.2/src/rewrite/dsruleset.ts#L338-L394) |
| :--- | :---: | :---: |
| ▶️ Replay Vimeo | ✅ | ✅ |
| 📼 Download Vimeo videos | Crawler beta | ✅ |
| 📥 Twitch & Sound&#8203;Cloud | — | ✅ |

</details>

<details><summary>🌐 <strong>Substack</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://plugins.archivebox.io/#importer_rss) |
| :--- | :---: | :---: |
| 📡 New posts | — | RSS |
| 📝 Substack Notes | — | ✅ |
| 🎧 Podcasts & videos | — | ✅ |

</details>

<details><summary>🌐 <strong>Hacker News, Discourse &amp; phpBB</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/hackernews.ts) |
| :--- | :---: | :---: |
| 📰 Hacker News posts | — | [Threads & RSS](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/hackernews.ts) |
| 💬 Discourse posts | — | [Threads & RSS](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/discourse.ts) |
| 📥 phpBB threads | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L108) |
| 📦 Export discussions | — | [WARC, JSONL, mbox](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/forumdl/on_Snapshot__33_forumdl.finite.bg.py#L82-L109) |

</details>

<details><summary>🌐 <strong>Google Docs, Slides &amp; Drawings</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 📥 Import your Docs | — | ✅ |
| 📝 Google Docs | — | DOCX, PDF, EPUB |
| 🖥️ Google Slides | — | PPTX & PDF |
| 🎨 Google Drawings | — | SVG & PDF |

</details>

<details><summary>🌐 <strong>Google Sheets</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 🔗 Import sheet URLs | — | ✅ |
| 🧮 Links in formulas | — | ✅ |
| 📊 Workbook | — | XLSX, PDF, ODS |
| 📄 In&shy;dividual tabs | — | CSV & TSV |

</details>

<details><summary>🌐 <strong>Google Alerts</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L69-L103) |
| :--- | :---: | :---: |
| 🔔 Follow alerts | — | Publisher URLs |

</details>

<details><summary>🌐 <strong>Gmail &amp; email</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/gmail.ts#L20-L87) |
| :--- | :---: | :---: |
| 📩 Read Gmail threads | — | [✅](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/gmail.ts#L20-L87) |
| 📎 Read EML files | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/email/on_Snapshot__66_email.js#L52-L209) |
| 🔗 Save links by email | — | [Chat Bot](https://github.com/ArchiveBox/archivebox-chat-bot/blob/9aafa316d44974430b4efae2ca28cac370d62d51/archivebox_chat_bot/transports/email.py) |

</details>

<details><summary>🌐 <strong>Google Drive, Dropbox &amp; OneDrive</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://plugins.archivebox.io/#googledrive) |
| :--- | :---: | :---: |
| 📁 Google Drive | — | Folder ZIP |
| 📂 Dropbox | — | Folder ZIP |
| 📄 One&#8203;Drive files | — | ✅ |

</details>

<details><summary>🌐 <strong>Microsoft 365, iCloud, Box &amp; Proton Drive</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://plugins.archivebox.io/#microsoft365) |
| :--- | :---: | :---: |
| 📝 Office files | — | ✅ |
| 📄 Share&#8203;Point previews | — | ✅ |
| ☁️ iCloud files | — | ✅ |
| 📂 Box & Proton folders | — | ✅ |

</details>

<details><summary>🌐 <strong>Notion &amp; Proton Docs</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://plugins.archivebox.io/#notion) |
| :--- | :---: | :---: |
| 📄 Save Notion pages | — | Public HTML |
| 📥 Proton Docs exports | — | ✅ |

</details>

<details><summary>🌐 <strong>Figma, Canva &amp; Miro</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://plugins.archivebox.io/#figma) |
| :--- | :---: | :---: |
| 🎨 Figma | — | [FIG](https://plugins.archivebox.io/#figma) |
| 🖥️ Canva | — | [Office files](https://plugins.archivebox.io/#canva) |
| 📋 Miro | — | [Board backup](https://plugins.archivebox.io/#miro) |
| 📄 PDF export | — | ✅ |

</details>

<details><summary>🌐 <strong>Excalidraw, draw.io &amp; tldraw</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/excalidraw/on_Snapshot__53_excalidraw.js#L230-L251) |
| :--- | :---: | :---: |
| 🖍️ Excalidraw | — | [Editable & SVG](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/excalidraw/on_Snapshot__53_excalidraw.js#L230-L251) |
| 📐 draw.io | — | [SVG](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/drawio/on_Snapshot__53_drawio.js#L221-L258) |
| ✏️ tldraw | — | [Editable & SVG](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/tldraw/on_Snapshot__53_tldraw.js#L120-L147) |

</details>

<details><summary>🌐 <strong>GitHub, GitLab, Bitbucket, Gitea, Codeberg &amp; SourceHut</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/git/on_Snapshot__34_git.finite.bg.py#L309-L355) |
| :--- | :---: | :---: |
| 🗃️ Clone repos | — | [ZIP + submodules](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/git/on_Snapshot__34_git.finite.bg.py#L309-L355) |
| 💬 Git&#8203;Hub issues & PRs | — | [With comments](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/github.ts#L16-L66) |
| 📡 Git&#8203;Hub releases | — | [RSS](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L108) |

</details>

<details><summary>🌐 <strong>npm, PyPI, crates.io &amp; Docker Hub</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L108) |
| :--- | :---: | :---: |
| 📡 PyPI feeds | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L108) |
| 📦 Package releases | — | [npm, PyPI, crates.io](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/packageregistry/on_Snapshot__34_packageregistry.py#L245-L296) |
| 🐳 Docker image layers | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/packageregistry/on_Snapshot__34_packageregistry.py#L145-L225) |

</details>

<details><summary>🌐 <strong>arXiv, DOI, OpenAlex &amp; ORCID</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L108) |
| :--- | :---: | :---: |
| 📡 arXiv feeds | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L108) |
| 📄 arXiv PDFs | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/papersdl/on_Snapshot__54_papersdl.finite.bg.py#L290-L355) |
| 🔗 Find PDFs by DOI | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/papersdl/on_Snapshot__54_papersdl.finite.bg.py#L290-L355) |
| 📚 OpenAlex citations | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/citationgraph/on_Snapshot__75_citationgraph.py#L161-L238) |
| 👤 ORCID links | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/citationgraph/on_Snapshot__75_citationgraph.py#L161-L238) |

</details>

<details><summary>🌐 <strong>Internet Archive</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/archiveimport/on_Snapshot__34_archiveimport.py#L159-L264) |
| :--- | :---: | :---: |
| 🕸️ Submit to Wayback | — | [✅](https://plugins.archivebox.io/#archivedotorg) |
| 🗓️ Read dated copies | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/archiveimport/on_Snapshot__34_archiveimport.py#L159-L264) |
| 🎧 Audio & video | — | [✅](https://github.com/yt-dlp/yt-dlp/blob/2026.12.12/yt_dlp/extractor/archiveorg.py) |
| 📦 Download item files | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/archiveimport/on_Snapshot__34_archiveimport.py#L159-L264) |

</details>

<details><summary>🌐 <strong>Ghostarchive &amp; Perma.cc</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/archiveimport/on_Snapshot__34_archiveimport.py#L209-L315) |
| :--- | :---: | :---: |
| 📦 Ghostarchive | — | WARC |
| 📦 Perma.cc | — | WACZ via API |

</details>

<details><summary>🌐 <strong>Readwise Reader</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_readwise/importer.py#L33-L63) |
| :--- | :---: | :---: |
| 📥 Import Reader CSV | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_readwise/importer.py#L137-L201) |
| 🔁 Scheduled API import | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_readwise/importer.py#L91-L112) |
| 🏷️ Keep tags & dates | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_readwise/importer.py#L33-L63) |

</details>

<details><summary>🌐 <strong>Pocket</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://plugins.archivebox.io/#parse_netscape_urls) |
| :--- | :---: | :---: |
| 📥 Import CSV | — | ✅ |
| 📄 Import HTML | — | ✅ |
| ⭐ JSON favorites | — | ✅ |

</details>

<details><summary>🌐 <strong>Kagi, Brave, Exa &amp; DuckDuckGo</strong></summary>

| Action | Browser&#8203;trix | [Archive&#8203;Box](https://plugins.archivebox.io/#importer_search) |
| :--- | :---: | :---: |
| 🔍 Track search results | — | ✅ |

</details>
