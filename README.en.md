
<!-- app:skip -->
<p align="center"><img src="docs/images/gndoc-icon.png" width="112" alt="gnDoc icon"></p>
<!-- /app:skip -->

# gnDoc (mdView)

[日本語](README.md) | **English**

> ## Research with AI, write in Markdown
>
> **A Markdown viewer and editor for Windows, with many kinds of charts and a built-in AI-connected browser.**
> **Simple presentations, read-aloud, single-HTML export, printing, quick editing, and offline use are built in.**
> Write a language name on a code block, and a diagram is drawn right there.

<!-- app:skip -->
[![gnDoc: the Markdown text on the left is drawn as diagrams, charts, and KPI cards on the right](docs/images/gndoc-7-intro-dark-en.png)](docs/images/gndoc-7-intro-dark-en.png)

What you see on the left is **only Markdown text**. The flow diagram, donut chart, and KPI cards on the right are drawn by gnDoc on the spot, without pasting any images. More examples are in the [English samples](docs/gnDocSamples.en.md).
<!-- /app:skip -->

**[⬇ Download (latest release)](https://github.com/take4-commits/gnDoc/releases/latest)**

### ⚠️ Please read first

* **Windows only.** There is no Mac or Linux version.
* **Personal, non-commercial use only.** You can use and modify it freely for yourself. Redistribution must be free and only to people you know; **uploading it to public places or publishing mirrors is prohibited.** Adopting it as a standard tool in an organization or using it for profit needs prior permission. See [LICENSE.en.md](LICENSE.en.md) (a reference translation; the Japanese [LICENSE.md](LICENSE.md) is the official text).
* **No support.** This is a hobby project by one person. There is no support, no handling of requests, and no guarantee of bug fixes (the author cannot reply to inquiries). Use it at your own risk.
* **On the first start, you need to generate the offline libraries with `LibGen.html`** ([2. Getting started](#2-getting-started)).
* **The four notations `plantuml` / `dbml` / `d2` / `graphviz` send the diagram source code to an external server (`kroki.io`) by default.** For content that must not leave your network, change the server to your own in ⚙️ Settings → "🔗 Integration", or do not use these notations. All other rendering works without any network access.

---

## 1. What is gnDoc

**gnDoc (mdView)** is a Markdown viewer and editor for Windows (`gnDoc.exe`).

**It is designed not to depend on the network.** The rendering libraries are saved on your PC in advance, so what you see does not depend on the speed of your connection, a blocked network, or a CDN. It works the same way on networks with no Internet access. It has the diagrams that technical documents need: electronic circuit design, sequence control, safety specifications, and so on.

**How it works**: gnDoc itself is a single HTML app (`gnDoc.html`), packaged as a Windows exe with [Tauri](https://tauri.app/). The screen is drawn by WebView2, which comes with Windows. The exe side takes care of reading images and neighboring documents in the document's folder, saving, keeping a backup before overwriting, and watching for changes made outside gnDoc. The page can read only the folder of the document you opened and the folders under it.

| Language name | What is drawn | Rendering |
| --- | --- | --- |
| `flow` | Procedures and flow diagrams (just write boxes and arrows line by line; grids and frames too) | Offline |
| `decoBd` / `cols` | Colored decorated boxes and cards / columns side by side (Markdown inside) | Offline |
| `timeline` / `kpi` / `gantt-lite` | Timelines, KPI cards, simple schedules (one item per line) | Offline |
| `steps` / `faq` / `progress` / `matrix` | Steps, FAQs, progress bars, 2×2 matrices | Offline |
| `seq` / `org` | Simple sequence diagrams, org charts | Offline |
| `memmap` | Memory maps (write the addresses and sizes) | Offline |
| `mermaid` | Flowcharts, sequences, Gantt charts, state diagrams, and more | Offline |
| `chartjs` / `csv-chart` | Statistical charts such as bar, line, pie, and radar | Offline |
| `wavedrom` / `markmap` / `cytoscape` | Timing waveforms, mind maps, network diagrams | Offline |
| `$…$` / `$$…$$` | Math and chemical equations (KaTeX + mhchem) | Offline |
| `.pdf` / `.drawio.svg` | Viewing and reading aloud PDFs / draw.io diagrams | Offline |
| `plantuml` / `dbml` / `d2` / `graphviz` | UML, DB schemas, declarative diagrams, DOT | External server (kroki.io by default) |

### Three ways to use it

| Use | What you can do |
| --- | --- |
| **Markdown viewer and editor** | Draws the diagrams and math above as you write. You can open `.md` files with gnDoc from File Explorer |
| **Everyday browser** | View web pages on the same screen as your documents (tabs, back, search, downloads). In the exe, you can also read pages aloud and quote them with the source |
| **AI-connected browser** (exe, off at first) | Pass the page you are viewing, or the part you selected, to AI apps such as Claude Code. Translation, summaries, and fact checks; if you ask, the AI opens pages and operates them |

The AI receives only the pages you show with the button and the documents you allow. The pages the AI opens by itself are in InPrivate tabs that do not use your sign-in information, and it does not open addresses on this PC or in your internal network. Before sending, posting, deleting, and similar operations, it asks you every time. It does not make payments or sign in.

### For reviews: check AI edits one by one, and compare with a diff

Take in the edits an AI made to your document only after a person has checked each one, then compare with the previous version in red and blue. You can do this whole loop inside gnDoc.

* **Take in AI edits one by one (exe)**: edits from AI apps such as Claude Code are shown one at a time, with deletions in red strikethrough and additions in blue double underline. Answer [✓ Accept] or [✕ Reject], and only the accepted edit goes in, unsaved
* **Redline diff**: compare with the saved content, an earlier version, or a Git commit. Deletions are shown in red and additions in blue. Jump to each change from the list on the right, and hand it out as PDF or single HTML as it is

**Main features**

* **Read**: table of contents, links within the document, automatic heading numbers, zooming diagrams and tables to full screen, switching between several documents, viewing PDF and HTML, **Quick Open** (`Ctrl+E`; recent documents, ★, pinned folders), resuming where you left off, and reading Shift_JIS and UTF-16 documents without garbled text (saved in the original encoding)
* **Write**: editor (insert from the right-click menu, 94 templates, converting pasted tables, searching all documents), **syntax check** (points out `#heading` without a space, `**` that has no effect, misaligned table columns, errors in diagrams and math, and so on, in a list and with marks on the lines)
* **Tables**: pick a look from 8 styles × 6 palettes with one line just above the table (`{style=…  palette=…}`). Press `Ctrl+Alt+Y` in a table to pick from samples
* **Listen and speak**: read-aloud (Windows voices offline, up to 5× speed; natural voices of Azure), dictation, and meeting minutes
* **Show and hand out**: slideshows, printing (watermarks, PDF with bookmarks), single-HTML export
* **Review**: comments on text (recorded at the end of the document; the body is not rewritten), exporting and importing review sheets
* **Use with AI**: automatically reloads documents changed outside gnDoc (you can watch a document that an AI is writing), and copies "location and lines" (`doc.md:12-18`) or the original Markdown from the right-click menu (to ask an AI for a fix)
* **Protect**: keeps the previous version before overwriting (10 generations), detects changes made outside, works offline

---

## 2. Getting started

> [!WARNING]
> **When you start it for the first time, Windows may warn "Windows protected your PC" (SmartScreen).** This is because gnDoc.exe is not code-signed. After making sure you got it from the Release of the official repository, click "**More info**" → "**Run anyway**". You can also check that the SHA-256 in the Release notes matches the value of the downloaded file (`Get-FileHash gnDoc.exe` in PowerShell).

1. Download `gnDoc.exe` from the **Release** of the official repository, and put it in a folder you can write to (avoid folders under `Program Files`)
2. Start it and agree to the "gnDoc terms of use"
3. Click **"🦉 Open LibGen.html"** in the notice at the top of the screen → "Generate". The rendering libraries (`gnDocRd-libs.js` and `gnDoc-app-libs.js`) are saved next to the exe (this is the only time an Internet connection is needed)
4. Reload with 🔄 (`F5`), and diagrams and charts can be drawn

**New versions**: once a day after it starts, gnDoc reads the version information of the official repository, and tells you in the bar at the bottom if there is a new version (it only receives; it sends nothing). Press [Update] to download it, replace the exe, and restart with the documents you had open. If you turn off 🆕 in ⚙️ → "General", it never connects.

```text
any folder/
├── gnDoc.exe             # The app (contains the manual, cheat sheet, samples, and LibGen.html)
├── gnDocRd-libs.js       # Rendering libraries  ★ generate it yourself on the first start
└── gnDoc-app-libs.js     # Editor and PDF libraries  ★ same as above
```

> [!NOTE]
> The two libraries combine third-party open-source libraries, so they are not included in the download. You fetch and generate them yourself with `LibGen.html` from each distributor. The versions fetched are fixed to the ones gnDoc was tested with. **The download is just `gnDoc.exe`.**

---

## 3. Language and documents

* **Screen language**: the screen is in Japanese when Windows is set to Japanese, and in English otherwise. You can choose it in ⚙️ Settings → "General" → "Language" (reload to switch). The ❓ help panel can switch its language on its own
* **Documents**: this page is the English guide. The [English samples](docs/gnDocSamples.en.md) show the main diagrams and charts written with English syntax words. The full [manual](docs/gnDocManual.md), the [cheat sheet](docs/gnDocCheatSheet.md), and the Japanese sample collection are in Japanese for now
* **Syntax words**: most of gnDoc's own syntax words can be written in English (for example, `caution:` and `done:` in `steps`, `milestone` in `timeline`, `dir=tb` in `flow`, and `{theme=blue}` for tables). In the English screen, the insert templates (right-click → 📄 / 📐 …) are written with English words
* **Writing with AI**: before asking an AI (ChatGPT, Claude, Gemini, and so on) to write a document for gnDoc, give it the Markdown made with ❓ → "🤖 Summary spec". The AI writes the document in your language

---

## 4. License, support, and reports

* **License**: personal, non-commercial license ([LICENSE.en.md](LICENSE.en.md) is a reference translation; the Japanese [LICENSE.md](LICENSE.md) is the official text. It is not an open-source license). `gnDocRd.js` and `gnDocRdLibGen.html` are under the MIT License. The licenses of the Rust parts built into the exe are in `THIRD-PARTY-NOTICES.txt`
* **To introduce gnDoc**, please link to the official repository (<https://github.com/take4-commits/gnDoc>) instead of placing the files (to keep one source of distribution)
* **Support**: the author develops it as a hobby alongside their main job, and has no obligation to provide individual support, bug fixes, or new features. It is provided "as is"
* **Security vulnerabilities**: do not write them in public Issues. Send them as described in [SECURITY.md](https://github.com/take4-commits/gnDoc/blob/main/SECURITY.md)

Copyright (c) 2026 take4
