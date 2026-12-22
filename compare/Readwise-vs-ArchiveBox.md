| Readwise Reader search | Reader documents imported into ArchiveBox |
| :---: | :---: |
| <img src="https://storage.ghost.io/c/8c/e4/8ce43dd8-e2b5-4b8d-9574-910942360f60/content/images/2026/08/PBU-Better-Search-1.jpg" alt="Readwise Reader search" width="420"> | <img src="https://archivebox.io/screenshots/readwise-import-snapshots-desktop.png" alt="Reader documents imported into ArchiveBox" width="420"> |

| Feature | [Readwise](https://readwise.io/read) | [ArchiveBox](https://github.com/ArchiveBox/ArchiveBox) |
| :--- | :---: | :---: |
| 📚 **Saved articles** | Text, highlights & notes | HTML, text, PDF & screenshot |
| 🎙️ **Podcasts** | [Read the transcript](https://docs.readwise.io/reader/docs/faqs/adding-new-content) | [Save audio files & metadata](https://plugins.archivebox.io/#podcast_archiver) |
| 🔍 **Search** | [Full text in Reader](https://docs.readwise.io/reader/docs/faqs/searching) & [semantic search via MCP](https://docs.readwise.io/tools/mcp) | Full text & local semantic search with [Word2Vec](https://github.com/ArchiveBox/abx-plugins/tree/main/abx_plugins/plugins/search_backend_word2vec) |
| 🎛️ **Filters** | [Filtered Views](https://docs.readwise.io/reader/guides/filtering/syntax-guide) · Nested `AND` & `OR` | [Smart Folders](https://archivebox.io/screenshots/#smart-folder-rule-editor) · Nested `AND`, `OR`, `~` & [Django lookups](https://github.com/ArchiveBox/ArchiveBox/blob/HEAD/archivebox/core/smart_folders.py) across related models |
| 💽 **Storage** | Readwise cloud | [Disk, NAS, S3, Azure, GCS & SFTP](https://github.com/ArchiveBox/ArchiveBox/wiki/Setting-Up-Storage)<br>**&lt;100 ms** searches on 1.5 TB in S3 |
| 📤 **Export** | [CSV, OPML, Markdown & ZIPs of articles and uploads](https://docs.readwise.io/reader/docs/faqs/exporting) | [RSS, CSV, JSONL & TXT](https://archivebox.io/screenshots/#current-view-export-menu) · [WACZ](https://archivebox.io/screenshots/#wacz-site-export) · [Static HTML ZIP](https://archivebox.io/screenshots/#static-site-export) |
| 🧩 **Choose plugins per site** | ❌ | ✅ [100+ plugins](https://plugins.archivebox.io/) |
| 🤖 [AI-powered importers](https://plugins.archivebox.io/#importers_browser) | ❌ | ✅ OpenCode writes & repairs import scripts |
| 📑 Crawl [links in DOCX, PPTX & XLSX](https://plugins.archivebox.io/#parse_txt_urls) | ❌ | ✅ Even in formulas |
| 🔎 Find [social links in saved HTML & text](https://plugins.archivebox.io/#parse_social_urls) | ❌ | ✅ |
| 📅 Browse [calendar feeds & invites](https://plugins.archivebox.io/#calendar) offline | ❌ | ✅ ICS |
| 🥘 Save [recipes & cook times](https://plugins.archivebox.io/#recipes) | ❌ | ✅ |
| 🖍️ Highlight passages in [PDFs](https://docs.readwise.io/reader/docs/faqs/pdfs) & EPUBs | ✅ | ❌ |
| 🎧 Built-in text-to-speech | ✅ | ❌ |
| 🧠 [Spaced repetition](https://docs.readwise.io/highlights/docs/faqs/reviewing-highlights) & [flashcards](https://docs.readwise.io/highlights/guides/mastery) | ✅ | ❌ |
| 📰 Save new posts from RSS feeds | ✅ | ✅ |
| ✨ **AI tools** | [Ghost&#8203;reader](https://docs.readwise.io/reader/guides/ghostreader/overview) for reading & notes | [OpenCode](https://archivebox.io/screenshots/#ai-agent) for imports, tags & summaries |
| 🧰 **MCP** | [Search notes & articles](https://docs.readwise.io/tools/mcp) | [Crawls, imports & search](https://github.com/ArchiveBox/ArchiveBox/tree/HEAD/archivebox/mcp) |
| 🔔 **Webhooks** | [New highlights & finished articles](https://docs.readwise.io/highlights/docs/webhooks) | [Any event on any registered model](https://archivebox.io/screenshots/#rule-events) |
| ⚙️ **Actions** | [Webhooks](https://docs.readwise.io/highlights/docs/webhooks) | [Run Python, shell scripts & the CLI](https://archivebox.io/screenshots/#rule-scripts), call APIs & send webhooks |
| 🏷️ Crawl an article’s links when tagged | ❌ | ✅ [Rules Engine](https://archivebox.io/screenshots/#rule-actions) |
| 📤 Send a webhook when a PDF enters a [Smart Folder](https://archivebox.io/screenshots/#smart-folder-rule-editor) | ❌ | ✅ |
| 👤 [Capture articles while signed in](https://github.com/ArchiveBox/archivebox-browser-extension) | ✅ [Reader extension](https://docs.readwise.io/reader/docs/faqs/parsing) | ✅ [Personas](https://archivebox.io/screenshots/#persona-browser-state) |
| ✨ [Ask an AI agent to crawl from the open tab](https://github.com/ArchiveBox/archivebox-browser-extension) | ❌ | ✅ |
| 🕷️ [Crawl linked pages on a schedule](https://github.com/ArchiveBox/ArchiveBox/wiki/Scheduled-Archiving) | ❌ | ✅ |
| 💬 Save [forum threads](https://plugins.archivebox.io/#forumdl) as WARC or JSONL | ❌ | ✅ |
| 📸 Save full-page PNGs & PDFs | ❌ | ✅ |
| 🗓️ Open the copy closest to a citation date | ❌ | ✅ [Memento](https://github.com/ArchiveBox/ArchiveBox/tree/HEAD/archivebox/memento) |
| 🌐 Export a [filtered view](https://archivebox.io/screenshots/#filtered-snapshot-exports) as a static site | ❌ | ✅ [Local links, CSS & images](https://archivebox.io/screenshots/#static-export-internal-navigation) |
| 📦 Replay multiple pages offline in one file | ❌ | ✅ [WACZ](https://archivebox.io/screenshots/#wacz-site-export) |
| 🔁 Retry only failed plugins | ❌ | ✅ |
| 🗄️ Dedupe files across captures | ❌ | ✅ |
| 🕒 Time-stamp [file hashes](https://plugins.archivebox.io/#hashes) | ❌ | ✅ [Open&#8203;Time&#8203;stamps](https://plugins.archivebox.io/#opentimestamps) |
| 🧾 Save proof of a site’s response | ❌ | ✅ [TLSNotary](https://plugins.archivebox.io/#tlsnotary) |
| 🖥️ Self-hosting | ❌ | ✅ |

| ArchiveBox web search imports | PDF saved from a citation |
| :---: | :---: |
| <img src="https://archivebox.io/screenshots/search-importer-settings-desktop.png" alt="ArchiveBox web search imports" width="420"> | <img src="https://archivebox.io/screenshots/snapshot-view-papersdl-desktop.png" alt="PDF saved from a citation" width="420"> |

| Site | [Readwise](https://readwise.io/read) | ArchiveBox<br>📥 Importers · 🔗 Plugins |
| :--- | :---: | :--- |
| Reddit | — | [📥](https://plugins.archivebox.io/#importers_browser "importers_browser") Your posts, replies, saved posts & saved comments<br>[🔗](https://plugins.archivebox.io/#mercury "mercury") Post, author, nested replies, [galleries](https://plugins.archivebox.io/#gallerydl) & [video](https://plugins.archivebox.io/#ytdlp) |
| X (Twitter) | [Bookmarks & threads](https://docs.readwise.io/highlights/docs/importing-highlights/twitter) | [📥](https://plugins.archivebox.io/#importers_browser "importers_browser") Your posts, replies, bookmarks, likes & accounts you follow<br>[🔗](https://plugins.archivebox.io/#gallerydl "gallerydl") Photos, lists & media timelines, [videos & media in link previews](https://plugins.archivebox.io/#ytdlp) |
| YouTube | [Channel feeds & highlights synced to playback](https://docs.readwise.io/reader/docs/faqs/videos) | [📥](https://plugins.archivebox.io/#importer_rss "importer_rss") New videos from channel feeds<br>[🔗](https://plugins.archivebox.io/#ytdlp "ytdlp") Playlists, [Liked videos & Watch Later](https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/extractor/youtube/_redirect.py) when signed in<br>[🔗](https://plugins.archivebox.io/#ytdlp "ytdlp") Video, audio, SRT captions & thumbnails |
| Instagram | — | [📥](https://plugins.archivebox.io/#importers_browser "importers_browser") Your posts, photos, comments, likes & accounts you follow<br>[🔗](https://plugins.archivebox.io/#gallerydl "gallerydl") Carousels, Reels, Stories & saved collections |
| Facebook | — | [📥](https://plugins.archivebox.io/#importers_browser "importers_browser") Your posts, comments, photos, likes, reactions & accounts you follow<br>[🔗](https://plugins.archivebox.io/#gallerydl "gallerydl") Albums & [videos](https://plugins.archivebox.io/#ytdlp) |
| Bluesky | — | [🔗](https://plugins.archivebox.io/#gallerydl "gallerydl") Posts, replies, likes, bookmarks, feeds & media |
| TikTok | — | [🔗](https://plugins.archivebox.io/#ytdlp "ytdlp") Video, audio & metadata |
| Pinterest | — | [🔗](https://plugins.archivebox.io/#pinterest "pinterest") Pin, image, creator, source link & comments · [All Pins on a profile](https://plugins.archivebox.io/#gallerydl) |
| Telegram | — | [🔗](https://plugins.archivebox.io/#telegram "telegram") Public posts, link previews & comments |
| WhatsApp | — | [🔗](https://plugins.archivebox.io/#whatsapp "whatsapp") Channel updates, timestamps & reactions |
| Vimeo | — | [🔗](https://plugins.archivebox.io/#ytdlp "ytdlp") Video, subtitles & metadata |
| Twitch | — | [🔗](https://plugins.archivebox.io/#ytdlp "ytdlp") Broadcasts & clips |
| Sound&#8203;Cloud | — | [🔗](https://plugins.archivebox.io/#ytdlp "ytdlp") Audio, cover art & track metadata |
| Flickr & Imgur | — | [🔗](https://plugins.archivebox.io/#gallerydl "gallerydl") Albums, galleries, favorites & image metadata |
| Substack | [RSS or email](https://docs.readwise.io/reader/docs/faqs/email-newsletters) | [📥](https://plugins.archivebox.io/#importer_rss "importer_rss") New posts via RSS<br>[🔗](https://plugins.archivebox.io/#readability "readability") Articles & [embedded audio & video](https://plugins.archivebox.io/#ytdlp) |
| Hacker News, Discourse & phpBB | — | [🔗](https://plugins.archivebox.io/#forumdl "forumdl") Threads as JSONL, WARC or mailboxes |
| Amazon | — | [🔗](https://plugins.archivebox.io/#ytdlp "ytdlp") Product videos |
| IMDb, Rotten Tomatoes & TheTVDB | — | [🔗](https://plugins.archivebox.io/#imdb "imdb") Ratings, credits & episodes |
| Google Docs | — | [📥](https://plugins.archivebox.io/#importers_browser "importers_browser") Your docs & docs you commented on<br>[🔗](https://plugins.archivebox.io/#googledocs "googledocs") DOCX, PDF, EPUB, Markdown, HTML ZIP, ODT, RTF & TXT |
| Google Sheets | — | [📥](https://plugins.archivebox.io/#importers_browser "importers_browser") URLs from private sheets & [CSV feeds](https://plugins.archivebox.io/#importer_sheets)<br>[🔗](https://plugins.archivebox.io/#googledocs "googledocs") XLSX, ODS & PDF, plus CSV or TSV per tab · [Links in formulas](https://plugins.archivebox.io/#parse_txt_urls) |
| Google Slides | — | [🔗](https://plugins.archivebox.io/#googledocs "googledocs") PPTX, PDF, ODP & TXT |
| Google Drawings | — | [🔗](https://plugins.archivebox.io/#googledocs "googledocs") SVG, PDF, PNG & JPG |
| Gmail | — | [🔗](https://plugins.archivebox.io/#email "email") Full threads & .eml files |
| Google Drive | — | [🔗](https://plugins.archivebox.io/#googledrive "googledrive") Shared folders as ZIP files |
| Dropbox | — | [🔗](https://plugins.archivebox.io/#dropbox "dropbox") Shared folders as ZIP files |
| OneDrive | — | [🔗](https://plugins.archivebox.io/#onedrive "onedrive") Original files from public shares |
| Microsoft 365 | — | [🔗](https://plugins.archivebox.io/#microsoft365 "microsoft365") Original Office files & SharePoint previews |
| iCloud Drive | — | [🔗](https://plugins.archivebox.io/#iclouddrive "iclouddrive") Original files from public shares |
| Pages, Numbers & Keynote | — | [🔗](https://plugins.archivebox.io/#iwork "iwork") PDFs of shared files |
| Box, Nextcloud & ownCloud | — | [🔗](https://plugins.archivebox.io/#box "box") Original files & [unpacked folders](https://plugins.archivebox.io/#nextcloud) |
| Proton Drive | — | [🔗](https://plugins.archivebox.io/#protondrive "protondrive") Decrypted files & unpacked folders |
| Proton Docs | — | [🔗](https://plugins.archivebox.io/#protondocs "protondocs") Word, HTML & Markdown |
| MEGA | — | [🔗](https://plugins.archivebox.io/#mega "mega") Files & folders |
| We&#8203;Transfer | — | [🔗](https://plugins.archivebox.io/#wetransfer "wetransfer") Files & delivery ZIPs |
| Notion | [Sync highlights](https://docs.readwise.io/highlights/docs/all-integrations) | [🔗](https://plugins.archivebox.io/#notion "notion") Public pages as rendered HTML |
| Figma | — | [🔗](https://plugins.archivebox.io/#figma "figma") Editable FIG files & PDFs |
| Canva | — | [🔗](https://plugins.archivebox.io/#canva "canva") PDFs & editable Office files |
| Excali&#8203;draw | — | [🔗](https://plugins.archivebox.io/#excalidraw "excalidraw") Editable scenes & SVG previews |
| draw.io | — | [🔗](https://plugins.archivebox.io/#drawio "drawio") Editable SVG diagrams |
| tldraw | — | [🔗](https://plugins.archivebox.io/#tldraw "tldraw") Editable drawings & SVG previews |
| Miro | — | [🔗](https://plugins.archivebox.io/#miro "miro") Board backups & PDFs |
| GitHub | — | [🔗](https://plugins.archivebox.io/#git "git") Repos & Gists as ZIPs including `.git` |
| GitLab, Bit&#8203;bucket, Gitea, Codeberg & Source&#8203;Hut | — | [🔗](https://plugins.archivebox.io/#git "git") Git checkout & `.git` in one ZIP |
| npm, PyPI, crates.io & Docker Hub | — | [🔗](https://plugins.archivebox.io/#packageregistry "packageregistry") Release files & metadata from 15 registries |
| arXiv & DOI | — | [🔗](https://plugins.archivebox.io/#papersdl "papersdl") Papers linked or cited in the text of a page |
| OpenAlex & ORCID | — | [🔗](https://plugins.archivebox.io/#citationgraph "citationgraph") Author profiles from paper citations |
| Internet Archive | — | [🔗](https://plugins.archivebox.io/#archiveimport "archiveimport") Download items & original web archives<br>[🔗](https://plugins.archivebox.io/#archivedotorg "archivedotorg") Send pages to the Wayback Machine |
| Readwise Reader | [Export CSV](https://docs.readwise.io/reader/docs/faqs/exporting) | [📥](https://plugins.archivebox.io/#importer_readwise "importer_readwise") URLs, titles, tags & dates via API or CSV |
| Kindle | [Sync book highlights](https://docs.readwise.io/highlights/docs/importing-highlights/kindle) | — |
| Obsidian | [Sync highlights](https://docs.readwise.io/highlights/docs/all-integrations) | — |
| Pocket | [Import ZIP](https://docs.readwise.io/reader/docs/migrating-content) | [📥](https://plugins.archivebox.io/#parse_netscape_urls "parse_netscape_urls") Bookmark HTML & [CSV or JSON with tags & dates](https://plugins.archivebox.io/#parse_jsonl_urls) |
| Kagi, Brave, Exa & Duck&#8203;DuckGo | — | [📥](https://plugins.archivebox.io/#importer_search "importer_search") New search results on a schedule |
| Zapier | [Highlight & reading events](https://docs.readwise.io/highlights/docs/webhooks) | [Rules Engine webhooks](https://archivebox.io/screenshots/#rule-scripts) |
