| Karakeep bookmarks | ArchiveBox snapshot grid |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/karakeep-app/karakeep/8c52a34b7b415dfd507bbb099fd817ca2f9ca709/screenshots/homepage.png" alt="Karakeep bookmarks" width="420"> | <img src="https://archivebox.io/screenshots/snapshots-grid-desktop.png" alt="ArchiveBox snapshot grid" width="420"> |

<details open><summary>📂 <strong>Organize bookmarks</strong></summary>

| Feature | [Karakeep](https://karakeep.com/) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox) |
| :--- | :---: | :---: |
| 📂 Nested folders | Lists | Folders |
| 🏷️ Tags | ✅ | ✅ |
| ⭐ Favorites | Favorites | ⭐ tag |
| 🔎 Saved searches | Smart lists | Smart Folders |

</details>

<details><summary>🗂️ <strong>Browse the library</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/web/components/dashboard/ViewOptions.tsx#L39-L111) | [Archive&#8203;Box](https://archivebox.io/screenshots/#snapshots-grid) |
| :--- | :---: | :---: |
| 🗂️ Grid & list | ✅ | ✅ |
| 🧱 Masonry view | ✅ | — |
| 🎛️ Toggle notes & tags | ✅ | — |
| 🎞️ Media views | — | PDFs, video, audio |
| 🕸️ Link graph | — | ✅ |

</details>

<details><summary>🗃️ <strong>Bulk actions</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/web/components/dashboard/BulkBookmarksAction.tsx#L174-L249) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/admin_snapshots.py#L881-L893) |
| :--- | :---: | :---: |
| 📂 File book&#8203;marks | ✅ | ✅ |
| 🏷️ Edit & merge tags | ✅ | ✅ |
| 🔄 Refresh captures | ✅ | ✅ |
| 🗑️ Delete | ✅ | ✅ |
| 🔐 Change visi&shy;bility | — | ✅ |

</details>

<details><summary>👥 <strong>Share editing access</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/0e30d2c5876185b0331fb84aefad07a83624715b/apps/web/components/dashboard/lists/ManageCollaboratorsModal.tsx#L228-L263) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/2cb19c5a7a5d5be7f38bceb6a90c51f584d437ea/archivebox/core/admin_users.py#L23-L34) |
| :--- | :---: | :---: |
| 👥 Assign roles | Per list | Per record type |
| ✏️ Editing rights | Add & remove entries | Snapshots, folders, tags |
| 👤 See who added links | ✅ | — |

</details>

<details open><summary>📑 <strong>Save browser tabs</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/browser-extension/src/SavePage.tsx#L79-L174) | [Archive&#8203;Box](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/src/lib/actionMenu.ts#L51-L89) |
| :--- | :---: | :---: |
| 📑 Current tab | Auto-save or confirm | ✅ |
| 🪟 All tabs | — | ✅ |
| 🖱️ Right-click to save | Page, link, selection, image | Page |
| ⚡ Auto-save by URL | — | Domain, path, regex |
| 🎛️ URL presets | — | Posts & videos |

</details>

<details open><summary>🔐 <strong>Save signed-in pages</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/main/apps/browser-extension/src/SavePage.tsx) | [Archive&#8203;Box](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/entrypoints/background.ts#L635-L663) |
| :--- | :---: | :---: |
| 📄 Single&#8203;File upload | ✅ | ✅ |
| 🍪 Server-side cookies | Saved cookies | Browser sync |
| 📸 Visible & full-page PNG | — | ✅ |
| 📦 MHTML capture | — | Chrome & Edge |
| 🔄 Sync browser storage | — | ✅ |
| 💾 Per-format retention | — | ✅ |

</details>

<details><summary>💾 <strong>Keep a page copy</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/main/apps/browser-extension/src/SavePage.tsx) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/singlefile/on_Snapshot__50_singlefile.py) |
| :--- | :---: | :---: |
| 📄 Self-contained HTML | Monolith | Single&#8203;File |
| 🔁 Capture again | Refresh book&#8203;mark | Keep another version |
| ▶️ Replay | — | WARC & WACZ |
| 📦 Preview ZIP files | — | ✅ |
| 🧾 Timestamp proof | ❌ | [Open&#8203;Time&#8203;stamps](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/opentimestamps/on_Snapshot__99_opentimestamps.py#L75-L165) |

</details>

<details><summary>📖 <strong>Reader view</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/web/components/dashboard/preview/ReadingProgressBanner.tsx#L20-L35) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/defuddle/templates/full.html) |
| :--- | :---: | :---: |
| 📖 Article text | ✅ | ✅ |
| 🔠 Font & line spacing | ✅ | — |
| 📍 Resume reading | ✅ | — |
| 📄 Save article files | — | HTML, TXT, Markdown |

</details>

<details><summary>📸 <strong>Save PDFs &amp; screenshots</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/workers/workers/crawler/localCrawler.ts#L769-L815) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/pdf/on_Snapshot__52_pdf.js) |
| :--- | :---: | :---: |
| 📄 Generate PDF | ✅ | ✅ |
| 📸 Full-page screen&#8203;shot | JPEG | PNG |

</details>

<details><summary>📖 <strong>Read offline</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/mobile/lib/offlineDownloadPrefs.ts#L5-L16) | [Archive&#8203;Box](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/src/options/OptionsApp.tsx#L532-L620) |
| :--- | :---: | :---: |
| 📱 Offline mobile sync | Articles & lists | — |
| 📶 Wi-Fi only downloads | ✅ | — |
| 💽 Offline storage limit | ✅ | — |
| 🌐 Offline browser copies | — | HTML & MHTML |
| 📦 Offline website | — | Static HTML ZIP |

</details>

<details><summary>📝 <strong>Add notes</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/packages/shared/types/highlights.ts#L10-L42) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/2cb19c5a7a5d5be7f38bceb6a90c51f584d437ea/archivebox/core/views.py#L2696-L2767) |
| :--- | :---: | :---: |
| 📝 Notes on saved pages | Book&#8203;mark notes | Snapshot API |
| 🖍️ High&#8203;light passages | ✅ | — |
| 💬 Comment on high&#8203;lights | ✅ | — |
| 📆 Schedule notes | — | ✅ |
| 📝 Stand&shy;alone notes | Markdown | ❌ |

</details>

<details><summary>🎬 <strong>Download videos with yt-dlp</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/0e30d2c5876185b0331fb84aefad07a83624715b/apps/workers/workers/videoWorker.ts#L80-L98) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/ytdlp/config.json#L132-L150) |
| :--- | :---: | :---: |
| 🎬 Download videos | ✅ | ✅ |
| 🖱️ On-demand download | Preserve video | Run yt-dlp |
| 💬 Save captions | — | ✅ |
| 📺 Side-by-side playback | — | ✅ |

</details>

<details><summary>🔎 <strong>Search saved pages</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/0e30d2c5876185b0331fb84aefad07a83624715b/apps/web/components/dashboard/search/SearchModeSelector.tsx#L19-L36) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/search/interpreter.py) |
| :--- | :---: | :---: |
| 🔍 Title, URL & full text | ✅ | ✅ |
| 🔤 OCR | ✅ | ✅ |
| 🧠 Semantic search | Hybrid search | <details><summary>✅ Word2Vec</summary>[MiniLM, Browser&#8203;Vec or custom](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/search_backend_word2vec/config.json#L86-L109)</details> |
| ⚙️ Search engines | DB, Meili&#8203;search, turbopuffer | SQLite, Sonic, ripgrep |
| ⚡ Search 1.5 TB on S3 | — | &lt;100 ms |

</details>

<details><summary>🎛️ <strong>Narrow results</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/0e30d2c5876185b0331fb84aefad07a83624715b/apps/web/components/dashboard/search/SearchInput.tsx#L49-L119) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/search/language.py#L114-L234) |
| :--- | :---: | :---: |
| 🎛️ Nested filters | AND, OR, - | AND, OR, ~ |
| 🏷️ Tags & dates | ✅ | ✅ |
| 📂 Search within | List, feed, tag | Folder, owner, site |
| 🔎 Filter by field | Source, notes, broken links | Size, type, links |
| 🧩 Django lookups | — | <details><summary>✅</summary>[Related fields](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/search/language.py#L114-L234)<br>JSON keys<br>Plugin results</details> |

</details>

<details><summary>🏷️ <strong>Custom AI tagging prompts</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/web/components/settings/AISettings.tsx#L540-L565) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/autotag/on_Snapshot__85_autotag.py#L75-L103) |
| :--- | :---: | :---: |
| 🏷️ Custom tagging prompts | ✅ | ✅ |
| 📚 Tag vo&shy;cabulary | Curated tags | Preferred tag names |
| 🌐 Tag language & style | ✅ | ✅ |
| 🖼️ Separate image prompts | ✅ | — |

</details>

<details><summary>✨ <strong>Custom AI summary prompts</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/main/apps/workers/workers/inference/summarize.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/autosummary/config.json) |
| :--- | :---: | :---: |
| ✍️ Custom summary prompt | ✅ | ✅ |
| 🌐 Summary language | ✅ | ✅ |
| 🧠 Select model | ✅ | ✅ |
| 📂 Select source files | — | ✅ |

</details>

<details><summary>🤖 <strong>Ask AI to manage captures</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/skills/SKILL.md) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/mcp/server.py#L420-L451) |
| :--- | :---: | :---: |
| 🔌 Manage links via MCP | Official MCP server | ✅ |
| 🔄 Request recapture | CLI skill | Agent & MCP |
| 💬 Save links from chat | — | ✅ |
| 📱 iOS share sheet tasks | — | ✅ |

</details>

<details><summary>🧠 <strong>Choose AI models</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/packages/shared-server/src/inference.ts#L218-L252) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/opencode_providers/config.json) |
| :--- | :---: | :---: |
| 🧠 Select AI provider | OpenAI & Ollama | Agent or plugin |
| 🏷️ Tagging model | ✅ | ✅ |
| 📑 Summary model | ✅ | ✅ |
| 🔍 Embedding model | ✅ | ✅ |
| 🤖 Agent & importer models | — | ✅ |

</details>

<details><summary>📥 <strong>Import in bulk</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/web/components/settings/ImportExport.tsx#L42-L68) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/templates/core/library_import_menu.html) |
| :--- | :---: | :---: |
| 🔖 Browser book&#8203;mark HTML | ✅ | ✅ |
| 📥 CSV & JSON imports | ✅ | JSONL too |
| 🗂️ Other imports | Markdown, PDFs, images | Safari history, Reading List |
| 👤 Import social accounts | Instagram & TikTok exports | Signed-in browser |
| 🤖 Custom importers | — | AI scripts |

</details>

<details><summary>📰 <strong>RSS &amp; Atom</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/workers/workers/feedWorker.ts#L263-L309) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L112) |
| :--- | :---: | :---: |
| 📥 Subscribe to feeds | ✅ | ✅ |
| 📂 File new entries | List rules | Folder rules |
| 🏷️ Cate&shy;gories to tags | ✅ | ✅ |
| 📤 Publish RSS | Public list | Search or crawl |

</details>

<details><summary>⚡ <strong>Automate new saves</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/packages/shared/types/rules.ts#L72-L165) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/api/webhook_actions.py#L26-L43) |
| :--- | :---: | :---: |
| 🏷️ Match tags | ✅ | ✅ |
| 📥 Select capture formats | Full HTML | Choose plugins |
| ⚡ Rule triggers | Book&#8203;marks, tags, lists | <details><summary>✅ Any event</summary>[Any regis&shy;tered model](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/api/webhook_events.py#L246-L266)</details> |
| 🔗 Send web&#8203;hooks | ✅ | ✅ |
| ⌨️ Custom actions | — | [Python, shell, CLI](https://github.com/ArchiveBox/ArchiveBox/wiki/Rules-Engine) |

</details>

<details><summary>🕸️ <strong>Follow links on a crawl</strong></summary>

| Feature | Karakeep | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/admin_snapshots.py#L2126-L2187) |
| :--- | :---: | :---: |
| 🕸️ Crawl linked pages | ❌ | Up to 4 hops |
| ⏱️ Crawl limits | — | Pages, time, size |
| 🎯 Allow & deny URLs | — | Domain, path, regex |
| 🗂️ Presets & URL tests | — | ✅ |
| ✏️ Edit ex&shy;clusions mid-crawl | — | [✅](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/crawls/admin.py#L663-L679) |

</details>

<details><summary>📡 <strong>Monitor captures</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/web/components/admin/BackgroundJobs.tsx#L59-L106) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/progressmonitor/frames.py#L26-L84) |
| :--- | :---: | :---: |
| 📊 Queue counts | ✅ | ✅ |
| ♻️ Retry failures | Failed crawls | Failed plugins |
| 🔌 Check service con&shy;nections | ✅ | — |
| 📡 Live browser frames | — | ✅ |
| 📜 Capture logs | — | ✅ |

</details>

<details><summary>🧩 <strong>AI &amp; capture plugins</strong></summary>

| Feature | Karakeep | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/stagehand/README.md) |
| :--- | :---: | :---: |
| 🗣️ Plain English prompts | ❌ | <details><summary>✅</summary>[Stagehand](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/stagehand/README.md)<br>[browser-harness](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/browserharness/README.md)</details> |
| 🧩 Capture plugins | ❌ | [100+ plugins](https://plugins.archivebox.io/) |
| ⚙️ Choose per crawl | — | ✅ |

</details>

<details><summary>💻 <strong>Browser automation</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/workers/workers/utils/autoconsent.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/infiniscroll/on_Snapshot__45_infiniscroll.js) |
| :--- | :---: | :---: |
| 🍪 Handle cookie banners | ✅ | ✅ |
| 🚫 Block ads | ✅ | ✅ |
| 💻 Custom scripts | — | Play&#8203;wright & Puppeteer |
| 🧩 Browser&#8203;trix behaviors | — | [✅](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/README.md#use-puppeteer) |

</details>

<details><summary>💽 <strong>Store files on disk or S3</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/0e30d2c5876185b0331fb84aefad07a83624715b/packages/shared/config.ts#L625-L641) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/wiki/Setting-Up-Storage) |
| :--- | :---: | :---: |
| 💽 Local storage | ✅ | ✅ |
| ☁️ S3 storage | ✅ | ✅ |
| 🔗 Expiring S3 downloads | ✅ | — |
| 📤 Back&#8203;ground uploads | — | ✅ |
| 📥 Restore remote files | — | ✅ |

</details>

<details><summary>🌎 <strong>Share saved pages</strong></summary>

| Feature | [Karakeep](https://docs.karakeep.com/help/lists/) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/permissions.py) |
| :--- | :---: | :---: |
| 🌐 Public access | List | Page or crawl |
| 📰 RSS feed | ✅ | ✅ |
| 🔗 Unlisted pages | — | ✅ |
| 📄 File & preview links | — | ✅ |
| 🌍 Static site | — | ✅ |

</details>

<details><summary>📤 <strong>Export a collection</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/main/apps/web/app/api/bookmarks/export/route.tsx) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/exports.py#L355-L434) |
| :--- | :---: | :---: |
| 📤 Book&#8203;mark export | HTML & JSON | CSV, JSONL, TXT |
| 📦 Download captures | tar.gz with metadata | Files or ZIP |
| 🌐 Static HTML ZIP | — | ✅ |
| ▶️ WACZ col&shy;lection | — | ✅ |

</details>

<details><summary>💽 <strong>Back up &amp; restore</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/workers/workers/backupWorker.ts#L374-L430) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/wiki/Upgrading) |
| :--- | :---: | :---: |
| 💾 Backup contents | Lists & book&#8203;marks | Database & files |
| 📅 Backup schedule | Daily or weekly | — |
| 🗑️ Backup retention | ✅ | — |
| ☁️ Restore remote captures | — | ✅ |

</details>

<details><summary>📱 <strong>Save on iOS &amp; Android</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/0e30d2c5876185b0331fb84aefad07a83624715b/apps/mobile/lib/pendingBookmarks.ts#L13-L32) | [Archive&#8203;Box](https://github.com/ArchiveBox/ios-archivebox/blob/81c1ae1cad018113a3504ffdc0451fc2d04db61e/ShareExtension/ShareModel.swift#L46-L142) |
| :--- | :---: | :---: |
| 📱 iOS & Android sharing | ✅ | ✅ |
| 📥 Queue offline saves | Links & notes | — |
| 🔄 Recapture a URL | Recrawl | New snapshot |
| 🎛️ iOS capture settings | — | Server, depth, login |
| 🍎 Apple Shortcuts | — | ✅ |

</details>

<details><summary>🔌 <strong>Connect other apps</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/0e30d2c5876185b0331fb84aefad07a83624715b/packages/api/routes/bookmarks.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/api/v1_api.py) |
| :--- | :---: | :---: |
| 🔌 REST API | ✅ | ✅ |
| ⌨️ CLI | ✅ | ✅ |
| 🤖 MCP | OAuth | ✅ |
| 💬 Add from chat & email | — | ✅ |
| 🔄 JSONL pipelines | — | ✅ |

</details>

<details><summary>🔐 <strong>Sign-in &amp; access</strong></summary>

| Feature | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/web/server/auth.ts#L372-L415) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/settings.py#L138-L175) |
| :--- | :---: | :---: |
| 🔐 OAuth | ✅ | ✅ |
| 🪪 OpenID Connect | ✅ | ✅ |
| 📩 Email invitations | ✅ | — |
| 🏢 LDAP & SAML | — | ✅ |

</details>

<details><summary>🖥️ <strong>Hosting</strong></summary>

| Feature | [Karakeep](https://karakeep.com/) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/2cb19c5a7a5d5be7f38bceb6a90c51f584d437ea/docker-compose.yml) |
| :--- | :---: | :---: |
| 🏠 Self-host | ✅ | ✅ |
| ☁️ Managed hosting | ✅ | — |

</details>

| ArchiveBox rule triggers | Python & shell actions |
| :---: | :---: |
| <img src="https://archivebox.io/screenshots/rule-events-desktop.png" alt="ArchiveBox rule triggers" width="420"> | <img src="https://archivebox.io/screenshots/rule-scripts-desktop.png" alt="Python & shell actions" width="420"> |

<details><summary>🌐 <strong>Reddit</strong></summary>

| Action | [Karakeep](https://github.com/karakeep-app/karakeep/blob/main/apps/workers/workers/utils/html/sites/reddit/metadata.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 🔖 Import saved posts | — | ✅ |
| 💬 Import saved comments | — | ✅ |
| 📥 Your posts & replies | — | ✅ |
| 🧵 Read replies | ✅ | ✅ |
| 🎥 Download video | ✅ | ✅ |
| 🖼️ Download galleries | — | ✅ |
| 📡 Subreddit feeds | RSS | ✅ |

</details>

<details><summary>🌐 <strong>X (Twitter)</strong></summary>

| Action | [Karakeep](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/twitter.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 🔖 Import book&#8203;marks | — | ✅ |
| 📥 Import posts & replies | — | ✅ |
| ❤️ Import likes | — | ✅ |
| 🧵 Read threads | ✅ | ✅ |
| 💬 Expand quoted posts | — | ✅ |
| 🎞️ Save post media | Video | Photos & video |
| 🔎 Save search results | — | Media |

</details>

<details open><summary>🌐 <strong>YouTube</strong></summary>

| Action | [Karakeep](https://github.com/karakeep-app/karakeep/blob/main/apps/web/components/dashboard/preview/content-renderers/YouTubeRenderer.tsx) | [Archive&#8203;Box](https://plugins.archivebox.io/#importer_rss) |
| :--- | :---: | :---: |
| 📺 Follow channels | RSS | [RSS](https://plugins.archivebox.io/#importer_rss) |
| 📁 Save playlists | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/ytdlp/config.json#L140-L155) |
| 🕒 Watch Later | — | [Signed in](https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/extractor/youtube/_redirect.py) |
| 👍 Liked videos | — | [Signed in](https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/extractor/youtube/_redirect.py) |
| 🎬 Download videos | ✅ | [Video & audio](https://plugins.archivebox.io/#ytdlp) |
| 💬 Trans&#8203;cripts | — | [✅](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/youtube.ts#L403-L425) |
| ⏱️ Jump to playback | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/ytdlp/templates/full.html#L165-L184) |

</details>

<details><summary>🌐 <strong>Instagram</strong></summary>

| Action | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/packages/shared/import-export/parsers.ts#L617-L681) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 📥 Import account activity | Saved posts | Posts, likes, follows |
| 📸 Save carousels | — | ✅ |
| 🎞️ Download Reels | ✅ | ✅ |
| 🕑 Stories & High&#8203;lights | — | ✅ |
| 💬 Expand comments | — | ✅ |

</details>

<details><summary>🌐 <strong>Facebook</strong></summary>

| Action | [Karakeep](https://github.com/karakeep-app/karakeep/blob/main/apps/workers/workers/utils/html/sites/meta.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 📥 Import account activity | — | Posts, photos, likes |
| 💬 Expand comments | — | ✅ |
| 📷 Save photos | — | ✅ |
| 🎬 Download videos | ✅ | ✅ |
| 📰 Read posts | ✅ | ✅ |

</details>

<details><summary>🌐 <strong>Bluesky</strong></summary>

| Action | [Karakeep](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/bluesky.ts) | [Archive&#8203;Box](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/bluesky.ts) |
| :--- | :---: | :---: |
| 🧵 Read threads | ✅ | ✅ |
| 🎞️ Download videos | ✅ | ✅ |
| 📸 Save post media | — | Feeds, lists, likes |
| 🌐 Multilingual replay | — | ✅ |

</details>

<details><summary>🌐 <strong>TikTok, Vimeo, Twitch &amp; SoundCloud</strong></summary>

| Action | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/packages/shared/import-export/parsers.ts#L682-L725) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/ytdlp/on_Snapshot__31_ytdlp.finite.bg.py#L235-L291) |
| :--- | :---: | :---: |
| ❤️ TikTok favorites | JSON | ✅ |
| 🎥 TikTok videos | ✅ | ✅ |
| 📡 Vimeo feeds | ✅ | ✅ |
| 🎮 Twitch downloads | ✅ | ✅ |
| 🎧 Sound&#8203;Cloud downloads | ✅ | ✅ |

</details>

<details><summary>🌐 <strong>Substack</strong></summary>

| Action | [Karakeep](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/substack.ts) | [Archive&#8203;Box](https://plugins.archivebox.io/#importer_rss) |
| :--- | :---: | :---: |
| 📡 New posts | RSS | RSS |
| 📝 Substack Notes | ✅ | ✅ |
| 🎧 Podcasts & videos | ✅ | ✅ |

</details>

<details><summary>🌐 <strong>Amazon</strong></summary>

| Action | [Karakeep](https://github.com/karakeep-app/karakeep/blob/main/apps/web/components/dashboard/preview/content-renderers/AmazonRenderer.tsx) | [Archive&#8203;Box](https://github.com/yt-dlp/yt-dlp/blob/2026.12.12/yt_dlp/extractor/amazon.py#L17-L86) |
| :--- | :---: | :---: |
| 🎥 Product videos | ✅ | ✅ |
| 🛒 Product cards | Preview | — |

</details>

<details><summary>🌐 <strong>Readwise Reader</strong></summary>

| Action | [Karakeep](https://github.com/karakeep-app/karakeep/blob/main/apps/web/components/settings/ImportExport.tsx) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_readwise/importer.py#L33-L63) |
| :--- | :---: | :---: |
| 📥 Import Reader CSV | ✅ | ✅ |
| 🔁 Scheduled API import | — | ✅ |
| 🏷️ Keep tags & dates | — | ✅ |

</details>

<details><summary>🌐 <strong>Pocket</strong></summary>

| Action | [Karakeep](https://github.com/karakeep-app/karakeep/blob/main/apps/web/components/settings/ImportExport.tsx) | [Archive&#8203;Box](https://plugins.archivebox.io/#parse_netscape_urls) |
| :--- | :---: | :---: |
| 📥 Import CSV | ✅ | ✅ |
| 📄 Import HTML | — | ✅ |
| ⭐ JSON favorites | — | ✅ |

</details>

<details><summary>🌐 <strong>Linkwarden, Matter, mymind, Instapaper &amp; OneTab</strong></summary>

| Action | [Karakeep](https://github.com/karakeep-app/karakeep/blob/0e30d2c5876185b0331fb84aefad07a83624715b/packages/shared/import-export/parsers.ts#L272-L324) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/parse_jsonl_urls/bookmarks.py#L129-L161) |
| :--- | :---: | :---: |
| 📥 mymind CSV | ✅ | ✅ |
| 🔗 OneTab URLs | ✅ | ✅ |
| 📁 Link&#8203;warden col&shy;lections | ✅ | — |
| 📑 Matter & Instapaper CSV | ✅ | — |

</details>

<details><summary>🌐 <strong>Pinterest, Flickr &amp; Imgur</strong></summary>

| Action | [Karakeep](https://github.com/yt-dlp/yt-dlp/blob/2026.10.26/yt_dlp/extractor/pinterest.py) | [Archive&#8203;Box](https://github.com/mikf/gallery-dl/blob/v1.32.22/gallery_dl/extractor/pinterest.py#L260-L359) |
| :--- | :---: | :---: |
| 📌 Pinterest pins | — | Board sections |
| ⭐ Flickr favorites | — | ✅ |
| 🖼️ Imgur albums | — | ✅ |
| 📽️ Download videos | ✅ | ✅ |

</details>

<details><summary>🌐 <strong>Telegram &amp; WhatsApp</strong></summary>

| Action | [Karakeep](https://github.com/yt-dlp/yt-dlp/blob/2026.10.26/yt_dlp/extractor/telegram.py) | [Archive&#8203;Box](https://plugins.archivebox.io/#telegram) |
| :--- | :---: | :---: |
| 📜 Scroll public channels | — | ✅ |
| 💬 Posts & comments | — | ✅ |
| 🎥 Telegram videos | ✅ | ✅ |
| 📣 WhatsApp updates | — | ✅ |

</details>

<details><summary>🌐 <strong>Hacker News, Discourse &amp; phpBB</strong></summary>

| Action | [Karakeep](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/hackernews.ts) | [Archive&#8203;Box](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/hackernews.ts) |
| :--- | :---: | :---: |
| 📰 Hacker News posts | Threads | Threads & RSS |
| 💬 Discourse posts | Threads | Threads & RSS |
| 📥 phpBB threads | — | ✅ |
| 📦 Export discussions | — | WARC, JSONL, mbox |

</details>

<details><summary>🌐 <strong>IMDb, Rotten Tomatoes &amp; TheTVDB</strong></summary>

| Action | [Karakeep](https://github.com/yt-dlp/yt-dlp/blob/2026.10.26/yt_dlp/extractor/rottentomatoes.py) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/imdb/on_Snapshot__53_imdb.js#L6-L98) |
| :--- | :---: | :---: |
| 🎥 Film trailers | ✅ | ✅ |
| 🎬 Film & TV details | — | ✅ |

</details>

<details><summary>🌐 <strong>Google Docs, Slides &amp; Drawings</strong></summary>

| Action | Karakeep | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 📥 Import your Docs | — | ✅ |
| 📝 Google Docs | — | DOCX, PDF, EPUB |
| 🖥️ Google Slides | — | PPTX & PDF |
| 🎨 Google Drawings | — | SVG & PDF |

</details>

<details><summary>🌐 <strong>Google Sheets</strong></summary>

| Action | Karakeep | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 🔗 Import sheet URLs | — | ✅ |
| 🧮 Links in formulas | — | ✅ |
| 📊 Workbook | — | XLSX, PDF, ODS |
| 📄 In&shy;dividual tabs | — | CSV & TSV |

</details>

<details><summary>🌐 <strong>Google Alerts</strong></summary>

| Action | Karakeep | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L69-L103) |
| :--- | :---: | :---: |
| 🔔 Follow alerts | — | Publisher URLs |

</details>

<details><summary>🌐 <strong>Gmail &amp; email</strong></summary>

| Action | [Karakeep](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/gmail.ts) | [Archive&#8203;Box](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/gmail.ts#L20-L87) |
| :--- | :---: | :---: |
| 📩 Read Gmail threads | ✅ | [✅](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/gmail.ts#L20-L87) |
| 📎 Read EML files | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/email/on_Snapshot__66_email.js#L52-L209) |
| 🔗 Save links by email | — | [Chat Bot](https://github.com/ArchiveBox/archivebox-chat-bot/blob/9aafa316d44974430b4efae2ca28cac370d62d51/archivebox_chat_bot/transports/email.py) |

</details>

<details><summary>🌐 <strong>Google Drive, Dropbox &amp; OneDrive</strong></summary>

| Action | [Karakeep](https://github.com/yt-dlp/yt-dlp/blob/2026.10.26/yt_dlp/extractor/googledrive.py) | [Archive&#8203;Box](https://plugins.archivebox.io/#googledrive) |
| :--- | :---: | :---: |
| 📁 Google Drive | Videos | Folder ZIP |
| 📂 Dropbox | Videos | Folder ZIP |
| 📄 One&#8203;Drive files | — | ✅ |

</details>

<details><summary>🌐 <strong>Microsoft 365, iCloud &amp; iWork</strong></summary>

| Action | [Karakeep](https://github.com/yt-dlp/yt-dlp/blob/2026.10.26/yt_dlp/extractor/sharepoint.py) | [Archive&#8203;Box](https://plugins.archivebox.io/#microsoft365) |
| :--- | :---: | :---: |
| 📝 Office files | — | ✅ |
| 📄 Share&#8203;Point previews | — | ✅ |
| ☁️ iCloud files | — | ✅ |
| 📑 iWork PDFs | — | ✅ |
| 🎥 Share&#8203;Point videos | ✅ | ✅ |

</details>

<details><summary>🌐 <strong>Box, Nextcloud, ownCloud &amp; Proton Drive</strong></summary>

| Action | [Karakeep](https://github.com/yt-dlp/yt-dlp/blob/2026.10.26/yt_dlp/extractor/box.py) | [Archive&#8203;Box](https://plugins.archivebox.io/#box) |
| :--- | :---: | :---: |
| 📁 Shared folders | — | ✅ |
| 🎞️ Box videos | ✅ | ✅ |

</details>

<details><summary>🌐 <strong>MEGA &amp; WeTransfer</strong></summary>

| Action | Karakeep | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/mega/on_Snapshot__53_mega.js#L83-L134) |
| :--- | :---: | :---: |
| 📁 MEGA files & folders | — | Opt-in |
| 📦 WeTransfer downloads | — | ✅ |

</details>

<details><summary>🌐 <strong>Notion &amp; Proton Docs</strong></summary>

| Action | Karakeep | [Archive&#8203;Box](https://plugins.archivebox.io/#notion) |
| :--- | :---: | :---: |
| 📄 Save Notion pages | — | Public HTML |
| 📥 Proton Docs exports | — | ✅ |

</details>

<details><summary>🌐 <strong>Figma, Canva &amp; Miro</strong></summary>

| Action | Karakeep | [Archive&#8203;Box](https://plugins.archivebox.io/#figma) |
| :--- | :---: | :---: |
| 🎨 Figma | — | [FIG](https://plugins.archivebox.io/#figma) |
| 🖥️ Canva | — | [Office files](https://plugins.archivebox.io/#canva) |
| 📋 Miro | — | [Board backup](https://plugins.archivebox.io/#miro) |
| 📄 PDF export | — | ✅ |

</details>

<details><summary>🌐 <strong>Excalidraw, draw.io &amp; tldraw</strong></summary>

| Action | Karakeep | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/excalidraw/on_Snapshot__53_excalidraw.js#L230-L251) |
| :--- | :---: | :---: |
| 🖍️ Excalidraw | — | [Editable & SVG](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/excalidraw/on_Snapshot__53_excalidraw.js#L230-L251) |
| 📐 draw.io | — | [SVG](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/drawio/on_Snapshot__53_drawio.js#L221-L258) |
| ✏️ tldraw | — | [Editable & SVG](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/tldraw/on_Snapshot__53_tldraw.js#L120-L147) |

</details>

<details><summary>🌐 <strong>GitHub, GitLab, Bitbucket, Gitea, Codeberg &amp; SourceHut</strong></summary>

| Action | [Karakeep](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/github.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/git/on_Snapshot__34_git.finite.bg.py#L309-L355) |
| :--- | :---: | :---: |
| 🗃️ Clone repos | — | ZIP + submodules |
| 💬 Git&#8203;Hub issues & PRs | ✅ | With comments |
| 📡 Git&#8203;Hub releases | RSS | RSS |

</details>

<details><summary>🌐 <strong>npm, PyPI, crates.io &amp; Docker Hub</strong></summary>

| Action | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/workers/workers/feedWorker.ts#L264-L301) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L108) |
| :--- | :---: | :---: |
| 📡 PyPI feeds | ✅ | ✅ |
| 📦 Package releases | — | npm, PyPI, crates.io |
| 🐳 Docker image layers | — | ✅ |

</details>

<details><summary>🌐 <strong>arXiv, DOI, OpenAlex &amp; ORCID</strong></summary>

| Action | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/workers/workers/feedWorker.ts#L264-L301) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L108) |
| :--- | :---: | :---: |
| 📡 arXiv feeds | ✅ | ✅ |
| 📄 arXiv PDFs | — | ✅ |
| 🔗 Find PDFs by DOI | — | ✅ |
| 📚 OpenAlex citations | — | ✅ |
| 👤 ORCID links | — | ✅ |

</details>

<details><summary>🌐 <strong>Internet Archive</strong></summary>

| Action | [Karakeep](https://github.com/yt-dlp/yt-dlp/blob/2026.10.26/yt_dlp/extractor/archiveorg.py) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/archiveimport/on_Snapshot__34_archiveimport.py#L159-L264) |
| :--- | :---: | :---: |
| 🕸️ Submit to Wayback | — | ✅ |
| 🗓️ Read dated copies | — | ✅ |
| 🎧 Audio & video | ✅ | ✅ |
| 📦 Download item files | — | ✅ |

</details>

<details><summary>🌐 <strong>Ghostarchive &amp; Perma.cc</strong></summary>

| Action | Karakeep | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/archiveimport/on_Snapshot__34_archiveimport.py#L209-L315) |
| :--- | :---: | :---: |
| 📦 Ghostarchive | — | WARC |
| 📦 Perma.cc | — | WACZ via API |

</details>

<details><summary>🌐 <strong>Kagi, Brave, Exa &amp; DuckDuckGo</strong></summary>

| Action | Karakeep | [Archive&#8203;Box](https://plugins.archivebox.io/#importer_search) |
| :--- | :---: | :---: |
| 🔍 Track search results | — | ✅ |

</details>

<details><summary>🌐 <strong>ChatGPT, Claude, Gemini &amp; Grok</strong></summary>

| Action | [Karakeep](https://github.com/karakeep-app/karakeep/blob/a61baa9b97e172e403c82c91893649ae27b78257/apps/workers/workers/utils/html/readableContent.ts#L239-L251) | [Archive&#8203;Box](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/_conversation.ts#L13-L41) |
| :--- | :---: | :---: |
| 💬 Save conversations | ✅ | ✅ |
| 🔍 Match chat URLs | — | AI chats preset |

</details>
