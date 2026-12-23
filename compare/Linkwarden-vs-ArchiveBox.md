| Linkwarden dashboard | ArchiveBox snapshot grid |
| :---: | :---: |
| <img src="https://linkwarden.app/app/home.jpeg" alt="Linkwarden dashboard" width="420"> | <img src="https://archivebox.io/screenshots/snapshots-grid-desktop.png" alt="ArchiveBox snapshot grid" width="420"> |

<details open><summary>📂 <strong>Organize bookmarks</strong></summary>

| Feature | [Link&#8203;warden](https://linkwarden.app/) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox) |
| :--- | :---: | :---: |
| 📂 Nested folders | Col&shy;lections | Folders |
| 🏷️ Tags | ✅ | ✅ |
| ⭐ Favorites | Dashboard pins | ⭐ tag |
| 🔁 Skip existing URLs | Across col&shy;lections | While crawling |

</details>

<details><summary>🗂️ <strong>Browse the library</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/web/components/ViewDropdown.tsx#L50-L138) | [Archive&#8203;Box](https://archivebox.io/screenshots/#snapshots-grid) |
| :--- | :---: | :---: |
| 🗂️ Grid & list | ✅ | ✅ |
| 🧱 Masonry view | ✅ | — |
| 📌 Arrange dashboard | ✅ | — |
| 🎞️ Media views | — | PDFs, video, audio |
| 🕸️ Link graph | — | ✅ |
| ↕️ Custom order | ✅ | — |

</details>

<details><summary>🗃️ <strong>Bulk actions</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/web/components/ModalContent/BulkEditLinksModal.tsx#L83-L106) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/admin_snapshots.py#L881-L893) |
| :--- | :---: | :---: |
| 📂 File book&#8203;marks | ✅ | ✅ |
| 🏷️ Edit & merge tags | ✅ | ✅ |
| 🔄 Refresh captures | ✅ | ✅ |
| 🗑️ Delete | ✅ | ✅ |
| 🔐 Change visi&shy;bility | — | ✅ |

</details>

<details><summary>👥 <strong>Grant edit access</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/web/components/ModalContent/EditCollectionSharingModal.tsx#L300-L334) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/2cb19c5a7a5d5be7f38bceb6a90c51f584d437ea/archivebox/core/admin_users.py#L23-L34) |
| :--- | :---: | :---: |
| 👥 Assign roles | Per col&shy;lection | Per record type |
| ✏️ Editing rights | Add, edit, delete | Snapshots, folders, tags |
| 📂 Apply roles to sub&#8203;collections | ✅ | — |

</details>

<details open><summary>📑 <strong>Save browser tabs</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/extension/src/pages/Background/index.ts#L214-L276) | [Archive&#8203;Box](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/src/lib/actionMenu.ts#L51-L89) |
| :--- | :---: | :---: |
| 📑 Current tab | [✅](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/extension/src/pages/Background/index.ts#L214-L276) | [✅](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/src/lib/actionMenu.ts#L51-L89) |
| 🪟 All tabs | [✅](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/extension/src/pages/Background/index.ts#L214-L276) | [✅](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/src/lib/actionMenu.ts#L51-L89) |
| ⚡ Auto-save by URL | — | [Domain, path, regex](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/entrypoints/background.ts#L808-L892) |
| 🎛️ URL presets | — | [Posts & videos](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/src/lib/urlPresets.ts#L44-L76) |

</details>

<details open><summary>🔐 <strong>Save signed-in pages</strong></summary>

| Feature | [Link&#8203;warden](https://docs.linkwarden.app/usage/preserve-from-your-browser) | [Archive&#8203;Box](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/entrypoints/background.ts#L635-L663) |
| :--- | :---: | :---: |
| 📄 Single&#8203;File upload | [✅](https://docs.linkwarden.app/usage/preserve-from-your-browser) | [✅](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/entrypoints/background.ts#L635-L663) |
| 📸 Full-page PNG | [✅](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/extension/src/@/lib/actions/links.ts#L15-L34) | [✅](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/entrypoints/background.ts#L404-L454) |
| 🖼️ Visible area PNG | [Fallback](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/extension/src/@/lib/screenshot.ts#L283-L302) | [Before scrolling](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/entrypoints/popup/main.tsx#L883-L965) |
| 📦 MHTML capture | — | [Chrome & Edge](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/entrypoints/background.ts#L514-L550) |
| 🔄 Sync browser storage | — | [✅](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/src/lib/personaSync.ts) |
| 💾 Per-format retention | — | [✅](https://raw.githubusercontent.com/ArchiveBox/docs/master/screenshots/browser-extension/capture.png) |

</details>

<details><summary>💾 <strong>Keep a page copy</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/worker/lib/archiveHandler.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/singlefile/on_Snapshot__50_singlefile.py) |
| :--- | :---: | :---: |
| 📄 Self-contained HTML | Monolith | Single&#8203;File |
| 🔁 Capture again | Refresh saved copy | Keep another version |
| 🛡️ Sandboxed HTML | ✅ | — |
| ▶️ Replay | — | WARC & WACZ |
| 📦 Preview ZIP files | — | ✅ |
| 🧾 Timestamp proof | ❌ | [Open&#8203;Time&#8203;stamps](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/opentimestamps/on_Snapshot__99_opentimestamps.py#L75-L165) |

</details>

<details><summary>📖 <strong>Reader view</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/web/components/TextStyleDropdown.tsx#L92-L269) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/defuddle/templates/full.html) |
| :--- | :---: | :---: |
| 📖 Article text | ✅ | ✅ |
| 🔠 Font & line spacing | ✅ | — |
| ↔️ Column width | ✅ | — |
| 📄 Save article files | — | HTML, TXT, Markdown |

</details>

<details><summary>📸 <strong>Save PDFs &amp; screenshots</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/worker/lib/preservationScheme/handleScreenshotAndPdf.ts#L25-L76) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/pdf/on_Snapshot__52_pdf.js) |
| :--- | :---: | :---: |
| 📄 Generate PDF | ✅ | ✅ |
| 📸 Full-page screen&#8203;shot | JPEG | PNG |
| 📤 Upload browser screen&#8203;shots | ✅ | ✅ |

</details>

<details><summary>📖 <strong>Read offline</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/mobile/lib/offlineSync.ts#L399-L418) | [Archive&#8203;Box](https://github.com/ArchiveBox/archivebox-browser-extension/blob/966e6c81eb9a148f3c53e1ea2e30919a5214db53/src/options/OptionsApp.tsx#L532-L620) |
| :--- | :---: | :---: |
| 📱 Offline mobile sync | Saved copies | — |
| 🌐 Offline browser copies | — | HTML & MHTML |
| 📦 Offline website | — | Static HTML ZIP |

</details>

<details><summary>📝 <strong>Add notes</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/web/components/Preservation/ReadableView.tsx#L546-L573) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/2cb19c5a7a5d5be7f38bceb6a90c51f584d437ea/archivebox/core/views.py#L2696-L2767) |
| :--- | :---: | :---: |
| 📝 Notes on saved pages | Link de&shy;scriptions | Snapshot API |
| 🖍️ High&#8203;light passages | Four colors | — |
| 💬 Comment on high&#8203;lights | ✅ | — |
| 📆 Schedule notes | — | ✅ |

</details>

<details><summary>🔎 <strong>Search saved pages</strong></summary>

| Feature | [Link&#8203;warden](https://docs.linkwarden.app/usage/advanced-search) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/search/interpreter.py) |
| :--- | :---: | :---: |
| 🔍 Title, URL & full text | Meili&#8203;search | SQLite, Sonic, ripgrep |
| 🔤 OCR | — | ✅ |
| 🧠 Semantic search | — | <details><summary>✅ Word2Vec</summary>[MiniLM, Browser&#8203;Vec or custom](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/search_backend_word2vec/config.json#L86-L109)</details> |
| 🌐 Address bar search | ✅ | — |
| ⚡ Search 1.5 TB on S3 | — | &lt;100 ms |
| 📝 Typo tolerance | ✅ | — |

</details>

<details><summary>🎛️ <strong>Narrow results</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/web/lib/api/searchQueryBuilder.ts#L441-L510) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/search/language.py#L114-L234) |
| :--- | :---: | :---: |
| 🎛️ Nested filters | AND, OR, ! | AND, OR, ~ |
| 🏷️ Tags & dates | ✅ | ✅ |
| 📂 Search within | Col&shy;lection, pin, tag | Folder, owner, site |
| 🔎 Filter by field | De&shy;scription, type, visi&shy;bility | Size, type, links |
| 🧩 Django lookups | — | <details><summary>✅</summary>[Related fields](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/search/language.py#L114-L234)<br>JSON keys<br>Plugin results</details> |

</details>

<details><summary>🏷️ <strong>Custom AI tagging prompts</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/worker/lib/autoTagLink.ts#L87-L167) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/autotag/on_Snapshot__85_autotag.py#L75-L103) |
| :--- | :---: | :---: |
| 🏷️ Custom tagging prompts | ✅ | ✅ |
| 📚 Tag vo&shy;cabulary | Existing or predefined | Preferred tag names |
| ✨ Generate new tags | ✅ | ✅ |

</details>

<details><summary>🤖 <strong>Ask AI to manage captures</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/ni-c/linkwarden-mcp/blob/cfde3cb940bbc7895bbb274a75c11240b00aa142/src/tools/links-write.ts#L672-L742) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/mcp/server.py#L420-L451) |
| :--- | :---: | :---: |
| 🔌 Manage links via MCP | Community server | ✅ |
| 🔄 Request recapture | Community MCP | Agent & MCP |
| 💬 Save links from chat | — | ✅ |
| 📱 iOS share sheet tasks | — | ✅ |

</details>

<details><summary>🧠 <strong>Choose AI models</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/worker/lib/autoTagLink.ts#L26-L66) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/opencode_providers/config.json) |
| :--- | :---: | :---: |
| 🧠 Select AI provider | Ollama, OpenAI, Anthropic | Agent or plugin |
| 🏷️ Tagging model | ✅ | ✅ |
| ♻️ Tag existing links | ✅ | ✅ |
| 🤖 Agent & importer models | — | ✅ |

</details>

<details><summary>📥 <strong>Import in bulk</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/web/components/ImportDropdown.tsx#L28-L55) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/templates/core/library_import_menu.html) |
| :--- | :---: | :---: |
| 🔖 Browser book&#8203;mark HTML | ✅ | ✅ |
| 📥 CSV & JSON imports | ✅ | JSONL too |
| 🗂️ Other imports | Omnivore ZIP, Wallabag JSON | Safari history, Reading List |
| 👤 Import social accounts | — | Signed-in browser |
| 🤖 Custom importers | — | AI scripts |

</details>

<details><summary>📰 <strong>Subscribe &amp; publish via RSS</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/packages/lib/rssHandler.ts#L68-L115) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L112) |
| :--- | :---: | :---: |
| 📥 Subscribe to feeds | ✅ | ✅ |
| 📂 File new entries | Col&shy;lection | Folder rules |
| 📤 Publish RSS | Public col&shy;lection | Search or crawl |

</details>

<details><summary>⚡ <strong>Automate new saves</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/web/pages/settings/preference.tsx#L475-L546) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/api/webhook_actions.py#L26-L43) |
| :--- | :---: | :---: |
| 🏷️ Match tags | ✅ | ✅ |
| 📥 Select capture formats | Defaults & tags | Choose plugins |
| ⚡ Rule triggers | Archival tags | <details><summary>✅ Any event</summary>[Any regis&shy;tered model](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/api/webhook_events.py#L246-L266)</details> |
| 🔗 Send web&#8203;hooks | — | ✅ |
| ⌨️ Custom actions | — | [Python, shell, CLI](https://github.com/ArchiveBox/ArchiveBox/wiki/Rules-Engine) |

</details>

<details><summary>🕸️ <strong>Follow links on a crawl</strong></summary>

| Feature | Link&#8203;warden | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/admin_snapshots.py#L2126-L2187) |
| :--- | :---: | :---: |
| 🕸️ Crawl linked pages | ❌ | Up to 4 hops |
| ⏱️ Crawl limits | — | Pages, time, size |
| 🎯 Allow & deny URLs | — | Domain, path, regex |
| 🗂️ Presets & URL tests | — | ✅ |
| ✏️ Edit ex&shy;clusions mid-crawl | — | [✅](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/crawls/admin.py#L663-L679) |

</details>

<details><summary>📡 <strong>Monitor captures</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/web/lib/api/controllers/worker/getWorkerStats.ts#L6-L58) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/progressmonitor/frames.py#L26-L84) |
| :--- | :---: | :---: |
| 📊 Queue counts | ✅ | ✅ |
| ♻️ Retry failures | Failed copies | Failed plugins |
| 🔎 Search indexing queue | ✅ | — |
| 📡 Live browser frames | — | ✅ |
| 📜 Capture logs | — | ✅ |

</details>

<details><summary>🧩 <strong>AI &amp; capture plugins</strong></summary>

| Feature | Link&#8203;warden | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/stagehand/README.md) |
| :--- | :---: | :---: |
| 🗣️ Plain English prompts | ❌ | <details><summary>✅</summary>[Stagehand](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/stagehand/README.md)<br>[browser-harness](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/browserharness/README.md)</details> |
| 🧩 Capture plugins | ❌ | [100+ plugins](https://plugins.archivebox.io/) |
| ⚙️ Choose per crawl | — | ✅ |

</details>

<details><summary>💻 <strong>Browser automation</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/worker/lib/archiveHandler.ts#L207-L240) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/infiniscroll/on_Snapshot__45_infiniscroll.js) |
| :--- | :---: | :---: |
| 🍪 Handle cookie banners | ✅ | ✅ |
| 🚫 Block ads | ✅ | ✅ |
| ↕️ Auto-scroll | ✅ | ✅ |
| 💻 Custom scripts | — | Play&#8203;wright & Puppeteer |
| 🧩 Browser&#8203;trix behaviors | — | [✅](https://github.com/webrecorder/browsertrix-behaviors/blob/v0.16.0/README.md#use-puppeteer) |

</details>

<details><summary>💽 <strong>Store files on disk or S3</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/v2.18.0/packages/filesystem/s3Client.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/wiki/Setting-Up-Storage) |
| :--- | :---: | :---: |
| 💽 Local storage | ✅ | ✅ |
| ☁️ S3 storage | ✅ | ✅ |
| 📤 Back&#8203;ground uploads | — | ✅ |
| 📥 Restore remote files | — | ✅ |

</details>

<details><summary>🌎 <strong>Share saved pages</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/v2.18.0/apps/web/pages/public/collections/%5Bid%5D/rss.tsx) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/permissions.py) |
| :--- | :---: | :---: |
| 🌐 Public access | Col&shy;lection | Page or crawl |
| 📰 RSS feed | ✅ | ✅ |
| 🔗 Unlisted pages | — | ✅ |
| 📄 File & preview links | — | ✅ |
| 🌍 Static site | — | ✅ |

</details>

<details><summary>📤 <strong>Export a collection</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/v2.18.0/apps/web/lib/api/controllers/migration/exportData.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/exports.py#L355-L434) |
| :--- | :---: | :---: |
| 📤 Book&#8203;mark export | JSON | CSV, JSONL, TXT |
| 📦 Download captures | In&shy;dividual files | Files or ZIP |
| 🌐 Static HTML ZIP | — | ✅ |
| ▶️ WACZ col&shy;lection | — | ✅ |

</details>

<details><summary>📱 <strong>Save on iOS &amp; Android</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/mobile/app/incoming.tsx#L29-L62) | [Archive&#8203;Box](https://github.com/ArchiveBox/ios-archivebox/blob/81c1ae1cad018113a3504ffdc0451fc2d04db61e/ShareExtension/ShareModel.swift#L46-L142) |
| :--- | :---: | :---: |
| 📱 iOS & Android sharing | ✅ | ✅ |
| 🏷️ Tag links | ✅ | ✅ |
| 🔄 Recapture a URL | Refresh saved copies | New snapshot |
| 🎛️ iOS capture settings | — | Server, depth, login |
| 🍎 Apple Shortcuts | — | ✅ |

</details>

<details><summary>🔌 <strong>Connect other apps</strong></summary>

| Feature | [Link&#8203;warden](https://docs.linkwarden.app/api/api-introduction) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/api/v1_api.py) |
| :--- | :---: | :---: |
| 🔌 REST API | ✅ | ✅ |
| ⌨️ CLI | ✅ | ✅ |
| 🤖 MCP | Community server | ✅ |
| 💬 Add from chat & email | — | ✅ |
| 🔄 JSONL pipelines | — | ✅ |

</details>

<details><summary>🔐 <strong>Sign-in &amp; access</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/web/lib/api/authProviders.ts#L1850-L1867) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/cf444adfa4d333a89410a6ab817f879b9f7c01f9/archivebox/core/settings.py#L138-L175) |
| :--- | :---: | :---: |
| 🔐 OAuth | ✅ | ✅ |
| 🪪 OpenID Connect | ✅ | ✅ |
| 🏢 LDAP & SAML | — | ✅ |

</details>

<details><summary>🖥️ <strong>Hosting</strong></summary>

| Feature | [Link&#8203;warden](https://github.com/linkwarden/linkwarden) | [Archive&#8203;Box](https://github.com/ArchiveBox/ArchiveBox/blob/2cb19c5a7a5d5be7f38bceb6a90c51f584d437ea/docker-compose.yml) |
| :--- | :---: | :---: |
| 🏠 Self-host | ✅ | ✅ |
| ☁️ Managed hosting | ✅ | — |

</details>

| Linkwarden search results | ArchiveBox Smart Folder rules |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/ce545b1a-de81-4b37-8bf7-e2569baf6397" alt="Linkwarden search results" width="420"> | <img src="https://archivebox.io/screenshots/smart-folder-rule-editor-desktop.png" alt="ArchiveBox Smart Folder rules" width="420"> |

<details><summary>🌐 <strong>Linkwarden RSS</strong></summary>

| Action | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/v2.18.0/apps/web/pages/public/collections/%5Bid%5D/rss.tsx) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L56-L108) |
| :--- | :---: | :---: |
| 📡 Col&shy;lection RSS | Publish & follow | Follow |

</details>

<details><summary>🌐 <strong>Pocket</strong></summary>

| Action | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/v2.18.0/apps/web/lib/api/controllers/migration/importFromPocket.ts) | [Archive&#8203;Box](https://plugins.archivebox.io/#parse_netscape_urls) |
| :--- | :---: | :---: |
| 📥 Import CSV | ✅ | ✅ |
| 📄 Import HTML | — | ✅ |
| ⭐ JSON favorites | — | ✅ |

</details>

<details><summary>🌐 <strong>Omnivore &amp; Wallabag</strong></summary>

| Action | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/web/lib/client/importBookmarks.ts#L5-L45) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/parse_jsonl_urls/bookmarks.py#L54-L158) |
| :--- | :---: | :---: |
| 📥 Omnivore import | ZIP | Extracted JSON |
| 📥 Wallabag import | JSON | JSON |

</details>

<details><summary>🌐 <strong>Internet Archive</strong></summary>

| Action | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/v2.18.0/apps/worker/lib/preservationScheme/sendToWayback.ts) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/archiveimport/on_Snapshot__34_archiveimport.py#L159-L264) |
| :--- | :---: | :---: |
| 🕸️ Submit to Wayback | ✅ | ✅ |
| 🗓️ Read dated copies | — | ✅ |
| 🎧 Audio & video | — | ✅ |
| 📦 Download item files | — | ✅ |

</details>

<details><summary>🌐 <strong>Ghostarchive &amp; Perma.cc</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/archiveimport/on_Snapshot__34_archiveimport.py#L209-L315) |
| :--- | :---: | :---: |
| 📦 Ghostarchive | — | WARC |
| 📦 Perma.cc | — | WACZ via API |

</details>

<details><summary>🌐 <strong>GitHub, GitLab, Bitbucket, Gitea, Codeberg &amp; SourceHut</strong></summary>

| Action | [Link&#8203;warden](https://github.com/rtuszik/starwarden) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/git/on_Snapshot__34_git.finite.bg.py#L309-L355) |
| :--- | :---: | :---: |
| 🗃️ Clone repos | — | ZIP + submodules |
| 💬 Git&#8203;Hub issues & PRs | — | With comments |
| 📡 Git&#8203;Hub releases | RSS | RSS |
| ⭐ Import stars | Starwarden | — |

</details>

<details><summary>🌐 <strong>Substack</strong></summary>

| Action | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/worker/workers/rssPolling.ts#L48-L62) | [Archive&#8203;Box](https://plugins.archivebox.io/#importer_rss) |
| :--- | :---: | :---: |
| 📡 New posts | RSS | RSS |
| 📝 Substack Notes | — | ✅ |
| 🎧 Podcasts & videos | — | ✅ |

</details>

<details open><summary>🌐 <strong>YouTube</strong></summary>

| Action | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/worker/workers/rssPolling.ts#L48-L62) | [Archive&#8203;Box](https://plugins.archivebox.io/#importer_rss) |
| :--- | :---: | :---: |
| 📺 Follow channels | RSS | [RSS](https://plugins.archivebox.io/#importer_rss) |
| 📁 Save playlists | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/ytdlp/config.json#L140-L155) |
| 🕒 Watch Later | — | [Signed in](https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/extractor/youtube/_redirect.py) |
| 👍 Liked videos | — | [Signed in](https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/extractor/youtube/_redirect.py) |
| 🎬 Download videos | — | [Video & audio](https://plugins.archivebox.io/#ytdlp) |
| 💬 Trans&#8203;cripts | — | [✅](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/youtube.ts#L403-L425) |
| ⏱️ Jump to playback | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/ytdlp/templates/full.html#L165-L184) |

</details>

<details><summary>🌐 <strong>X (Twitter)</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 🔖 Import book&#8203;marks | — | ✅ |
| 📥 Import posts & replies | — | ✅ |
| ❤️ Import likes | — | ✅ |
| 🧵 Read threads | — | ✅ |
| 💬 Expand quoted posts | — | ✅ |
| 🎞️ Save post media | — | Photos & video |
| 🔎 Save search results | — | Media |

</details>

<details><summary>🌐 <strong>Instagram</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 📥 Import account activity | — | Posts, likes, follows |
| 📸 Save carousels | — | ✅ |
| 🎞️ Download Reels | — | ✅ |
| 🕑 Stories & High&#8203;lights | — | ✅ |
| 💬 Expand comments | — | ✅ |

</details>

<details><summary>🌐 <strong>Facebook</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 📥 Import account activity | — | Posts, photos, likes |
| 💬 Expand comments | — | ✅ |
| 📷 Save photos | — | ✅ |
| 🎬 Download videos | — | ✅ |

</details>

<details><summary>🌐 <strong>Bluesky</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/bluesky.ts) |
| :--- | :---: | :---: |
| 🧵 Read threads | — | ✅ |
| 🎞️ Download videos | — | ✅ |
| 📸 Save post media | — | Feeds, lists, likes |
| 🌐 Multilingual replay | — | ✅ |

</details>

<details><summary>🌐 <strong>Reddit</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 🔖 Import saved posts | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| 💬 Import saved comments | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| 📥 Your posts & replies | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| 🧵 Read replies | — | [✅](https://plugins.archivebox.io/#mercury) |
| 🎥 Download video | — | [✅](https://plugins.archivebox.io/#ytdlp) |
| 🖼️ Download galleries | — | [✅](https://plugins.archivebox.io/#gallerydl) |
| 📡 Subreddit feeds | RSS | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L108) |

</details>

<details><summary>🌐 <strong>Pinterest, Flickr &amp; Imgur</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/mikf/gallery-dl/blob/v1.32.22/gallery_dl/extractor/pinterest.py#L260-L359) |
| :--- | :---: | :---: |
| 📌 Pinterest pins | — | [Board sections](https://github.com/mikf/gallery-dl/blob/v1.32.22/gallery_dl/extractor/pinterest.py#L260-L359) |
| ⭐ Flickr favorites | — | [✅](https://github.com/mikf/gallery-dl/blob/v1.32.22/gallery_dl/extractor/flickr.py#L214-L224) |
| 🖼️ Imgur albums | — | [✅](https://github.com/mikf/gallery-dl/blob/v1.32.22/gallery_dl/extractor/imgur.py#L90-L125) |
| 📽️ Download videos | — | [✅](https://github.com/yt-dlp/yt-dlp/blob/2026.12.12/yt_dlp/extractor/pinterest.py) |

</details>

<details><summary>🌐 <strong>Telegram &amp; WhatsApp</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://plugins.archivebox.io/#telegram) |
| :--- | :---: | :---: |
| 📜 Scroll public channels | — | ✅ |
| 💬 Posts & comments | — | ✅ |
| 🎥 Telegram videos | — | ✅ |
| 📣 WhatsApp updates | — | ✅ |

</details>

<details><summary>🌐 <strong>TikTok, Vimeo, Twitch &amp; SoundCloud</strong></summary>

| Action | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/worker/workers/rssPolling.ts#L48-L62) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/ytdlp/on_Snapshot__31_ytdlp.finite.bg.py#L235-L291) |
| :--- | :---: | :---: |
| ❤️ TikTok favorites | — | ✅ |
| 🎥 TikTok videos | — | ✅ |
| 📡 Vimeo feeds | ✅ | ✅ |
| 🎮 Twitch downloads | — | ✅ |
| 🎧 Sound&#8203;Cloud downloads | — | ✅ |

</details>

<details><summary>🌐 <strong>Hacker News, Discourse &amp; phpBB</strong></summary>

| Action | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/worker/workers/rssPolling.ts#L48-L62) | [Archive&#8203;Box](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/hackernews.ts) |
| :--- | :---: | :---: |
| 📰 Hacker News posts | RSS | Threads & RSS |
| 💬 Discourse posts | RSS | Threads & RSS |
| 📥 phpBB threads | — | ✅ |
| 📦 Export discussions | — | WARC, JSONL, mbox |

</details>

<details><summary>🌐 <strong>Google Docs, Slides &amp; Drawings</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 📥 Import your Docs | — | ✅ |
| 📝 Google Docs | — | DOCX, PDF, EPUB |
| 🖥️ Google Slides | — | PPTX & PDF |
| 🎨 Google Drawings | — | SVG & PDF |

</details>

<details><summary>🌐 <strong>Google Sheets</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importers_browser/config.json) |
| :--- | :---: | :---: |
| 🔗 Import sheet URLs | — | ✅ |
| 🧮 Links in formulas | — | ✅ |
| 📊 Workbook | — | XLSX, PDF, ODS |
| 📄 In&shy;dividual tabs | — | CSV & TSV |

</details>

<details><summary>🌐 <strong>Google Alerts</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L69-L103) |
| :--- | :---: | :---: |
| 🔔 Follow alerts | — | Publisher URLs |

</details>

<details><summary>🌐 <strong>Gmail &amp; email</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/gmail.ts#L20-L87) |
| :--- | :---: | :---: |
| 📩 Read Gmail threads | — | [✅](https://github.com/kepano/defuddle/blob/0.19.13/src/extractors/gmail.ts#L20-L87) |
| 📎 Read EML files | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/email/on_Snapshot__66_email.js#L52-L209) |
| 🔗 Save links by email | — | [Chat Bot](https://github.com/ArchiveBox/archivebox-chat-bot/blob/9aafa316d44974430b4efae2ca28cac370d62d51/archivebox_chat_bot/transports/email.py) |

</details>

<details><summary>🌐 <strong>Google Drive, Dropbox &amp; OneDrive</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://plugins.archivebox.io/#googledrive) |
| :--- | :---: | :---: |
| 📁 Google Drive | — | Folder ZIP |
| 📂 Dropbox | — | Folder ZIP |
| 📄 One&#8203;Drive files | — | ✅ |

</details>

<details><summary>🌐 <strong>Microsoft 365, iCloud, Box &amp; Proton Drive</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://plugins.archivebox.io/#microsoft365) |
| :--- | :---: | :---: |
| 📝 Office files | — | ✅ |
| 📄 Share&#8203;Point previews | — | ✅ |
| ☁️ iCloud files | — | ✅ |
| 📂 Box & Proton folders | — | ✅ |

</details>

<details><summary>🌐 <strong>Notion &amp; Proton Docs</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://plugins.archivebox.io/#notion) |
| :--- | :---: | :---: |
| 📄 Save Notion pages | — | Public HTML |
| 📥 Proton Docs exports | — | ✅ |

</details>

<details><summary>🌐 <strong>Figma, Canva &amp; Miro</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://plugins.archivebox.io/#figma) |
| :--- | :---: | :---: |
| 🎨 Figma | — | [FIG](https://plugins.archivebox.io/#figma) |
| 🖥️ Canva | — | [Office files](https://plugins.archivebox.io/#canva) |
| 📋 Miro | — | [Board backup](https://plugins.archivebox.io/#miro) |
| 📄 PDF export | — | ✅ |

</details>

<details><summary>🌐 <strong>Excalidraw, draw.io &amp; tldraw</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/excalidraw/on_Snapshot__53_excalidraw.js#L230-L251) |
| :--- | :---: | :---: |
| 🖍️ Excalidraw | — | [Editable & SVG](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/excalidraw/on_Snapshot__53_excalidraw.js#L230-L251) |
| 📐 draw.io | — | [SVG](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/drawio/on_Snapshot__53_drawio.js#L221-L258) |
| ✏️ tldraw | — | [Editable & SVG](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/tldraw/on_Snapshot__53_tldraw.js#L120-L147) |

</details>

<details><summary>🌐 <strong>npm, PyPI, crates.io &amp; Docker Hub</strong></summary>

| Action | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/worker/workers/rssPolling.ts#L48-L62) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L108) |
| :--- | :---: | :---: |
| 📡 PyPI feeds | ✅ | ✅ |
| 📦 Package releases | — | npm, PyPI, crates.io |
| 🐳 Docker image layers | — | ✅ |

</details>

<details><summary>🌐 <strong>arXiv, DOI, OpenAlex &amp; ORCID</strong></summary>

| Action | [Link&#8203;warden](https://github.com/linkwarden/linkwarden/blob/df7b309f7459cc996e2df457135634b36b39262a/apps/worker/workers/rssPolling.ts#L48-L62) | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_rss/importer.py#L55-L108) |
| :--- | :---: | :---: |
| 📡 arXiv feeds | ✅ | ✅ |
| 📄 arXiv PDFs | — | ✅ |
| 🔗 Find PDFs by DOI | — | ✅ |
| 📚 OpenAlex citations | — | ✅ |
| 👤 ORCID links | — | ✅ |

</details>

<details><summary>🌐 <strong>Readwise Reader</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_readwise/importer.py#L33-L63) |
| :--- | :---: | :---: |
| 📥 Import Reader CSV | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_readwise/importer.py#L137-L201) |
| 🔁 Scheduled API import | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_readwise/importer.py#L91-L112) |
| 🏷️ Keep tags & dates | — | [✅](https://github.com/ArchiveBox/abx-plugins/blob/v1.14.275/abx_plugins/plugins/importer_readwise/importer.py#L33-L63) |

</details>

<details><summary>🌐 <strong>Kagi, Brave, Exa &amp; DuckDuckGo</strong></summary>

| Action | Link&#8203;warden | [Archive&#8203;Box](https://plugins.archivebox.io/#importer_search) |
| :--- | :---: | :---: |
| 🔍 Track search results | — | ✅ |

</details>
