<!-- Generated from data/catalog.json by npm run build. -->
<!-- lint disable awesome-toc -->
<!-- Task navigation intentionally precedes the full contents; internal links and anchors are checked by scripts/check.mjs. -->
<!-- lint disable double-link -->
<!-- Repeated navigation links are intentional; catalog URL uniqueness is checked separately. -->
# Awesome Markdown [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

![Awesome Markdown: connecting writing, notes, development and publishing](imgs/awesome-markdown-banner.jpg)

**English** | [简体中文](README.zh-CN.md)

Markdown tools for writing, knowledge management, development, collaboration, conversion and publishing.

Find editors, libraries, extensions, services, specifications and learning resources for working with Markdown—from personal notes to application development.

[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-blue.svg)](LICENSE) [![Catalog checks](https://github.com/mansucache/awesome-markdown/actions/workflows/lint.yml/badge.svg)](https://github.com/mansucache/awesome-markdown/actions/workflows/lint.yml)

## Find a tool for your task

| Your task                                    | Browse                                                                                                                                                                                                      |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Write and manage knowledge                   | [Markdown Editors and Readers](#markdown-editors-and-readers) · [Notes and Knowledge Management](#notes-and-knowledge-management) · [Long-form Writing](#long-form-writing)                                 |
| Collaborate, map ideas and manage tasks      | [Document Collaboration](#document-collaboration) · [Mind Mapping](#mind-mapping) · [Notes and Task Lists](#notes-and-task-lists)                                                                           |
| Maintain READMEs and technical documentation | [Programming Tools](#programming-tools) · [Checking and Assistance](#checking-and-assistance)                                                                                                               |
| Build a Markdown editor or renderer          | [Development Components](#development-components)                                                                                                                                                           |
| Handle AI output and extract source material | [AI-related Tools](#ai-related-tools) · [To Markdown](#to-markdown)                                                                                                                                         |
| Convert files or create images               | [Conversion Tools](#conversion-tools) · [Image Generation](#image-generation)                                                                                                                               |
| Publish a site, book or presentation         | [Static Site Generators](#static-site-generators) · [Books and Technical Publishing](#books-and-technical-publishing) · [Presentation](#presentation) · [WeChat Official Account](#wechat-official-account) |
| Render diagrams and math                     | [Diagrams and Math](#diagrams-and-math)                                                                                                                                                                     |
| Work in the terminal                         | [Command-line Tools](#command-line-tools)                                                                                                                                                                   |
| Learn syntax and find templates              | [Syntax Specifications and Extensions](#syntax-specifications-and-extensions) · [Templates](#templates) · [Learning Resources](#learning-resources)                                                         |

<a id="图标说明"></a>
<a id="平台支持"></a>
<a id="工具支持"></a>

## How to choose

**Writers and knowledge workers:** compare file storage, export, sync and the portability of links and attachments.

**Developers:** distinguish standalone apps, editor components, parsers and APIs; check framework and runtime requirements.

**Conversion and publishing:** test representative documents for tables, math, images and links before choosing a workflow.

Markdown files, Markdown typing shortcuts and Markdown import/export are different capabilities. Support for one does not imply the others.

Labels indicate platforms and integrations. “Free option” may mean a limited tier or personal use. “Cross-platform” does not mean feature parity. Open source applies to the linked project, not necessarily every related hosted service.

Descriptions are based on source material, not a claim that every app has been tested. See the [review log](docs/review-log.md) and [historical or pending entries](docs/catalog-history.md).

## Choose with an example

Start with the [scenario selection guide](guides/choosing-tools.md), then try [one Markdown file in three parser configurations](guides/markdown-compatibility.md). The example includes reproducible input, output and limitations. For implementation choices, see the [developer guide](guides/markdown-for-developers.md); for file extraction, see the [document conversion guide](guides/document-to-markdown.md).

## Contents

<!-- lint disable awesome-list-item -->

- [Find a tool for your task](#find-a-tool-for-your-task)
- [How to choose](#how-to-choose)
- [Choose with an example](#choose-with-an-example)
- [Syntax Specifications and Extensions](#syntax-specifications-and-extensions)
- [Writing and Editing](#writing-and-editing)
  - [Markdown Editors and Readers](#markdown-editors-and-readers)
  - [Notes and Knowledge Management](#notes-and-knowledge-management)
  - [Long-form Writing](#long-form-writing)
- [Office and Collaboration](#office-and-collaboration)
  - [Document Collaboration](#document-collaboration)
  - [Mind Mapping](#mind-mapping)
  - [Presentation](#presentation)
  - [Notes and Task Lists](#notes-and-task-lists)
- [Website Generation and Typesetting](#website-generation-and-typesetting)
  - [Static Site Generators](#static-site-generators)
  - [Books and Technical Publishing](#books-and-technical-publishing)
  - [Templates](#templates)
  - [WeChat Official Account](#wechat-official-account)
- [Coding and Development Tools](#coding-and-development-tools)
  - [Programming Tools](#programming-tools)
  - [Code Snippet Management](#code-snippet-management)
  - [Development Components](#development-components)
- [Conversion Tools](#conversion-tools)
  - [To Markdown](#to-markdown)
  - [Image Generation](#image-generation)
- [Miscellaneous](#miscellaneous)
  - [Command-line Tools](#command-line-tools)
  - [Checking and Assistance](#checking-and-assistance)
  - [AI-related Tools](#ai-related-tools)
  - [Diagrams and Math](#diagrams-and-math)
- [Learning Resources](#learning-resources)
- [Related collections](#related-collections)
- [Updates](#updates)

<!-- lint enable awesome-list-item -->

<a id="语法规范与扩展"></a>

## Syntax Specifications and Extensions

Check the syntax specification used by the target tool. Extensions may render differently across implementations.

- [CommonMark](https://commonmark.org/) - A Markdown specification with a shared test suite for checking parser and renderer behavior across implementations.<br>
  <span>`Specification`</span>

- [GFM (GitHub Flavored Markdown)](https://github.github.com/gfm/) - GitHub's Markdown dialect, extending CommonMark with tables, task lists, strikethrough and autolinks. Use it when writing READMEs and issues.<br>
  <span>`Documentation`</span>

- [Obsidian Flavored Markdown](https://help.obsidian.md/obsidian-flavored-markdown) - Obsidian's Markdown extensions, including wiki links, embeds, math and Mermaid. Check extension compatibility before moving notes to another renderer.<br>
  <span>`Documentation`</span>

- [Pandoc's Markdown](https://pandoc.org/MANUAL.html#pandocs-markdown) - A Markdown variant supporting tables, footnotes and definition lists for workflows that publish the same manuscript to Word, PDF and EPUB.<br>
  <span>`Documentation`</span>

- [R Markdown](https://github.com/rstudio/rmarkdown) - Combines R code, computed results and prose to produce reproducible reports, slides and websites for analysis and research.<br>
  <span>`Open source` · `R`</span>

- [Quarkdown](https://github.com/iamgio/quarkdown) - Adds functions, variables and scripting to Markdown typesetting to produce books, articles and presentations with programmable layouts.<br>
  <span>`Open source`</span>

- [MDX](https://github.com/mdx-js/mdx) - Combines Markdown with JSX components for interactive documentation. Compile trusted content; MDX can contain executable JavaScript.<br>
  <span>`Open source` · `JavaScript` · [Website](https://mdxjs.com/)</span>

<a id="写作与编辑环境"></a>

## Writing and Editing

<a id="markdown-编辑器与阅读器"></a>

<a id="dedicated-markdown-editors"></a>
<a id="专业-markdown-编辑器"></a>

### Markdown Editors and Readers

Choose source editing, WYSIWYG or a separate previewer first; then compare document organization and export.

- [Typora](https://typora.io/) - Combines Markdown editing and preview in one interface, with outlines, search and PDF, HTML and Word export for desktop writing.<br>
  <span>`macOS` · `Windows` · `Linux` · [awesome-typora resource guide](https://github.com/mansucache/awesome-typora)</span>

  - [Typora Plugin](https://github.com/obgnail/typora_plugin) - Adds tag management, file search, automatic numbering and diagrams to an existing Typora workflow.<br>
    <span>`Open source` · `Typora extension`</span>

  - [VLOOK](https://github.com/MadMaxChow/VLOOK) - A Typora theme and extension package for document layouts, navigation and presentation features.<br>
    <span>`Open source` · `Typora extension` · `macOS` · `Windows` · `Linux`</span>

- [mdedit.ai](https://mdedit.ai/) - A technical writing workspace with live preview, Mermaid, AI assistance, collaboration and publishing. Core editing is free; collaboration and AI depend on the plan.<br>
  <span>`Free option` · `macOS` · `Windows` · `Linux` · `Web`</span>

- [Markdown Monster](https://github.com/RickStrahl/MarkdownMonster) - A Windows Markdown editor with syntax highlighting, live preview, Git integration and blog publishing. Continued use requires a paid license.<br>
  <span>`Windows`</span>

- [Markor](https://github.com/gsantner/markor) - Edits Markdown, todo.txt and Zim text on Android, including offline notes and plain-text task lists.<br>
  <span>`Open source` · `Android`</span>

- [MarkEdit](https://github.com/MarkEdit-app/MarkEdit) - An open-source macOS Markdown editor that can be customized with scripts and CodeMirror extensions.<br>
  <span>`Open source` · `macOS`</span>

- [Quillite Markdown](https://github.com/liuhang798/quillite-markdown) - A reading-first desktop app for local Markdown files, with split-pane editing, diagrams, math and document export. Windows and macOS builds are unsigned; daily anonymous activity telemetry is independent of the product improvement opt-in.<br>
  <span>`Open source` · `Windows` · `macOS` · `Linux` · [Website](https://qm.ssssa.cn/)</span>

- [Cmd Markdown](https://www.zybuluo.com/mdeditor) - A browser Markdown editor with live preview, cloud storage, version history and diagram syntax for online writing.<br>
  <span>`Free option` · `Web`</span>

- [Effie](https://www.effie.co/) - Combines Markdown writing and mind maps with cross-platform sync for turning outlines into prose.

- [iA Writer](https://ia.net/writer) - A plain-text Markdown writing environment with a focus mode for working on continuous prose.<br>
  <span>`macOS` · `Windows` · `iOS`</span>

- [Ulysses](https://ulysses.app/) - An Apple-platform writing app with Markdown XL, library sync and document export. Check its extended syntax when moving work between tools.<br>
  <span>`macOS` · `iOS`</span>

- [MarkText](https://github.com/marktext/marktext) - A cross-platform open-source desktop Markdown editor with live preview and theme switching.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [StackEdit](https://github.com/benweet/stackedit) - A browser Markdown editor that syncs with services such as Google Drive and GitHub for cloud or repository-based writing.<br>
  <span>`Open source` · `Web`</span>

- [MacDown](https://github.com/MacDownApp/macdown) - An open-source macOS Markdown editor with live preview and customizable rendering.<br>
  <span>`Open source` · `macOS`</span>

- [Marked 2](https://marked2app.com/) - A macOS Markdown preview and export app with multiple rendering engines and custom styles, used alongside an existing editor.<br>
  <span>`macOS`</span>

- [MarkFlowy](https://github.com/drl990114/MarkFlowy) - Offers source and WYSIWYG editing with AI assistance for switching between direct text editing and visual writing.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [mkeditor](https://github.com/versyxdigital/mkeditor) - A Markdown editor with desktop and web versions, CommonMark support and light and dark themes.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux` · `Web`</span>

- [PanWriter](https://github.com/mb21/panwriter) - A desktop Markdown editor with Pandoc integration and paginated preview for checking page layout while writing.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [Ghostwriter](https://github.com/KDE/ghostwriter) - A Markdown editor with focus and Hemingway modes and document export. Official downloads emphasize Windows and Linux; macOS requires a separate build setup.<br>
  <span>`Open source` · `Windows` · `Linux`</span>

- [Windows Notepad](https://blogs.windows.com/windows-insider/2025/05/30/text-formatting-in-notepad-begin-rolling-out-to-windows-insiders/) - Supports basic Markdown formatting and switching between formatted and syntax views in newer Windows 11 versions, for quick notes and simple editing.<br>
  <span>`Windows`</span>

- [Markdific](https://markdific.com/) - Opens .md files directly, with WYSIWYG editing, a source view with live preview, and Word and HTML export; PDF export is limited to macOS and Windows. Reading is free; editing, saving and export require a one-time licence purchase after a 14-day trial.<br>
  <span>`macOS` · `Windows` · `Linux` · `Free option`</span>

- [MacMD Viewer](https://macmdviewer.com) - A read-only viewer for macOS 14+ with Mermaid, syntax highlighting, Finder Quick Look and live reload alongside an external editor. PDF export produces one continuous page; use Print for paper-sized pages. Direct purchase is $19.99 once for one active Mac, with no free trial.<br>
  <span>`macOS`</span>

- [TypeFire Markdown Editor](https://typefire.app/markdown-editor-online) - A free browser editor that formats Markdown in place, with document tabs and autosave in the current browser. Exports Markdown, HTML and Word (.docx), and copies rich text; PDF uses the browser print dialog. No account is required. Download backups, and clear saved documents after using a shared computer.<br>
  <span>`Free option` · `Web` · [Live preview with Mermaid](https://markdownlivepreview.app/)</span>

- [Ritemark](https://ritemark.app/en/) - A desktop WYSIWYG editor for local .md files, with a terminal and built-in Claude Code, Codex and OpenCode agents that edit the same files. Supports Mermaid and Word/PDF export; remote images are not embedded in exports. The app is free; AI uses your provider account or API keys, with separate costs, and sends agent-read content to that provider.<br>
  <span>`Open source` · `macOS` · `Windows`</span>

- [Glim](https://github.com/NeoPanic/Glim) - A free macOS file viewer for local Markdown with Mermaid diagrams, LaTeX formulas and basic source editing, alongside PDFs, images, JSON and CSV in workspace tabs. Apple Silicon and Intel installers are available; the app is not yet Apple-notarized.<br>
  <span>`Open source` · `Free option` · `macOS` · [Download for macOS](https://github.com/NeoPanic/Glim/releases/latest) · [Supported formats and limitations](https://github.com/NeoPanic/Glim/blob/main/docs/file-format-support.md)</span>

- [Markdown File Viewer](https://markdownfileviewer.com/) - A free browser-based reader for local or pasted Markdown and public raw URLs, with HTML export. No installation or account is required. The site describes file rendering as browser-local; fetching remote documents requires network access.<br>
  <span>`Free option` · `Web`</span>

- [MDA (Markdown Workbench)](https://github.com/ShuiYunYueKeeper/mda-l2) - Local editor with in-preview editing and paragraph or selection annotations stored in the Markdown file as link reference definitions. Exports to Word, PDF and WeChat. Windows x64 builds are available; macOS and Linux require building or running from source.<br>
  <span>`Open source` · `Windows` · `CLI`</span>

- [Markio](https://markio.korchasa.dev/) - Read local Markdown files on macOS 14 or later and compare two rendered revisions side by side, including diagrams and formulas. This read-only viewer reloads saved changes and exports PDF. One-time purchase.<br>
  <span>`macOS`</span>

- [Momo (momowrite.com)](https://momowrite.com) - Select a passage in a local Markdown file, leave a comment and send it to Claude Code or Codex over a local MCP server. Review edits in the same file. Requires Apple Silicon and macOS 14 or later. After the seven-day trial, reading and export stay free. Editing and comments require a one-time purchase.<br>
  <span>`macOS` · [Download for macOS](https://github.com/zhangtuansia/momo-releases/releases)</span>

- [Textida](https://github.com/nks-hub/textida) - Navigate long Markdown files with a headings panel that stays open as you switch between reading, editing and source views. The reader lays out only visible blocks. Windows packages are unsigned and Linux builds are in preview.<br>
  <span>`Open source` · `Windows` · `macOS` · `Linux`</span>

- [EazyReader](https://eazyreader.ai) - Free desktop Markdown reader and editor for macOS and Windows with a reading-first view and Reading Rooms to group plans, notes and specs by project. Reading does not modify files; Chrome, Firefox and Safari extensions need no account. Requires macOS 26 or later (notarized) or Windows 10/11 (may trigger a SmartScreen warning); proprietary freeware.<br>
  <span>`Free option` · `macOS` · `Windows` · [Download for Mac and Windows](https://eazyreader.ai/#download)</span>

- [Mardo](https://mardoapp.com/) - Free Markdown reader for iPhone and iPad (iOS/iPadOS 16.4+) that opens local .md files offline with a table of contents and no account required; optional sign-in adds sync and AI tool saving. Reading only without general text editing. Closed source; the developer notes footnotes and raw inline HTML render as literal text and fenced JSON has no syntax coloring.<br>
  <span>`Free option` · `iOS` · [App Store](https://apps.apple.com/us/app/mardo-markdown-reader/id6805788150)</span>

<a id="笔记与知识管理软件"></a>

### Notes and Knowledge Management

Check storage, linking and migration. Markdown typing shortcuts do not mean notes are saved as .md files.

- [Persona](https://github.com/jayamitkatariya/personacli) - A local workspace for notes, tasks and AI chat, storing content as Markdown files without requiring an account for note organization.<br>
  <span>`Open source` · `CLI`</span>

- [Obsidian](https://obsidian.md/) - Organizes local Markdown notes with links and a graph for building relationships across a long-lived collection of knowledge.<br>
  <span>`Free option` · `macOS` · `Windows` · `Linux` · `Android` · `iOS` · [awesome-obsidian resource guide](https://github.com/mansucache/awesome-obsidian)</span>

- [Notion](https://www.notion.com/) - Combines notes, tasks, databases and project management with Markdown typing shortcuts. Check file import and export separately from input syntax.<br>
  <span>`Free option` · `macOS` · `Windows` · `Android` · `iOS` · `Web`</span>

- [AFFiNE](https://github.com/toeverything/AFFiNE) - An open-source, local-first workspace combining documents, whiteboards and databases for written and visual knowledge work.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux` · `Web`</span>

- [Yuque](https://www.yuque.com/) - Organizes team documents in structured knowledge bases. Check the supported import and export paths before migrating Markdown documents.

- [Youdao Note](https://note.youdao.com/) - Cross-platform notes and Markdown writing with AI drafting, rewriting and summarization for capture and later organization.

- [Yinxiang Biji](https://www.yinxiang.com/) - Combines Markdown editing and preview with device sync and web clipping for collecting source material alongside notes.

- [Memos](https://github.com/usememos/memos) - An open-source, self-hosted app for short Markdown notes, tags and full-text search.<br>
  <span>`Open source` · `Web`</span>

- [Logseq](https://github.com/logseq/logseq) - An outliner with linked notes, PDF annotation and whiteboards for developing ideas from individual blocks. Check storage and migration behavior for the edition you use.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux` · `Android`</span>

- [SiYuan](https://github.com/siyuan-note/siyuan) - A block-based knowledge workspace with references, linked notes and WYSIWYG editing for reusing passages across documents.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [VNote](https://github.com/vnotex/vnote) - A Qt-based desktop Markdown notes app with syntax highlighting, live preview and full-text search.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [Zettlr](https://github.com/Zettlr/Zettlr) - A writing workbench for academic and Zettelkasten workflows, with citation management and multi-format export.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [NoteGen](https://github.com/codexu/note-gen) - Organizes captured material into Markdown notes with AI, GitHub sync and retrieval workflows for further writing.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux` · `Android` · `iOS`</span>

- [MiaoYan](https://github.com/tw93/MiaoYan) - A macOS Markdown notes app with dark mode, presentation mode, LaTeX and Mermaid for writing with formulas and diagrams.<br>
  <span>`Open source` · `macOS`</span>

- [Yank Note](https://github.com/purocean/yn) - A Monaco-based Markdown editor with executable code blocks and AI assistance for keeping code and explanations together.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [QOwnNotes](https://github.com/pbek/QOwnNotes) - Stores notes and tasks as Markdown files and integrates with Nextcloud and ownCloud for existing file-sync workflows.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [MindForger](https://github.com/dvorka/mindforger) - Combines Markdown editing with a knowledge graph for navigating relationships between personal notes.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [Joplin](https://github.com/laurent22/joplin) - An open-source Markdown notes app with end-to-end encryption and multiple sync options for cross-device use.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux` · `Android` · `iOS`</span>

- [Inkdrop](https://www.inkdrop.app/) - A Markdown notes app for developers with encryption and plugins for collecting technical knowledge and extending the editor.<br>
  <span>`macOS` · `Windows` · `Linux` · `Android` · `iOS`</span>

- [Tangent Notes](https://www.tangentnotes.com/) - Stores local Markdown files and visualizes branching paths through connected notes for exploratory reading and writing.<br>
  <span>`Open source` · `Free option` · `macOS` · `Windows` · `Linux`</span>

- [ima.copilot](https://ima.qq.com/) - An AI knowledge workspace that imports Markdown files as editable notes and uses collected material for questions and writing.<br>
  <span>`Web`</span>

- [Notable](https://github.com/notable/notable) - A Markdown-based notes app with a VS Code-style editor and nested tags. Only older versions are open source.<br>
  <span>`macOS` · `Windows` · `Linux`</span>

- [Khoj](https://github.com/khoj-ai/khoj) - Adds semantic search and AI answers to Markdown notes and other documents, with local or cloud model options.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux` · `Android` · `Obsidian plugin`</span>

- [AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) - An open-source workspace for notes, projects and databases, with Markdown document import and export; databases use CSV export.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux` · `Android` · `iOS`</span>

- [Apple Notes](https://support.apple.com/en-mide/guide/notes/not201900c07/mac) - Imports Markdown as rich-text notes and exports notes as Markdown on macOS Tahoe 26 and later, for moving content between Notes and other writing tools.<br>
  <span>`macOS`</span>

- [Bear](https://bear.app/) - An Apple-platform notes app that organizes Markdown notes with tags and syncs across devices for everyday notes and writing material.<br>
  <span>`macOS` · `iOS`</span>

- [LocArk](https://locark.com/) - Local-first personal workspace with free offline Markdown editing and preview, Markdown file import, and readable ZIP exports. You choose the workspace folder; new workspaces are encrypted locally. The ZIP is a portability copy, not a restorable workspace backup.<br>
  <span>`Free option` · `macOS` · `Windows` · `iOS` · `Android` · `Cross-platform`</span>

- [Quillpad](https://github.com/quillpad/quillpad) - An open-source Android notes app with Markdown, task lists and attachments for mobile notes and tasks.<br>
  <span>`Open source` · `Android`</span>

- [Tale](https://github.com/tale-project/tale) - A team and AI workspace with organization-wide Markdown knowledge entries and version history. Bodies are limited to 8,000 characters and stored as application records; images are omitted in the entry view. Editor access is needed to write, and retrieval waits for indexing. MIT-licensed self-hosting requires a configured deployment and account; infrastructure and model costs are separate.<br>
  <span>`Open source` · `Web` · [Knowledge entries guide](https://docs.tale.dev/platform/knowledge/knowledge-entries)</span>

- [Koru](https://github.com/koruworks/mono) - An open-source, local-first workspace for notes, docs and files that imports Markdown and TextBundle (as well as Evernote, Notion and OneNote) and exports to Markdown or TextBundle. Notes are stored as structured local workspace data rather than .md files, and the Linux build is a nightly preview.<br>
  <span>`Open source` · `Windows` · `Linux`</span>

- [Papyra](https://github.com/lyfie-org/papyra) - Self-hosted card-based notes app that stores notes as Markdown files you can edit with another editor. Run it in Docker and access it from a browser.<br>
  <span>`Open source` · `Web`</span>

- [Cloud Alter Ego](https://cloudalterego.cafeboon.com/) - Remote MCP connector that keeps AI rules, profiles and journals as Markdown files in your OneDrive, Google Drive, Dropbox, GitHub or Azure DevOps. Requires storage authorization and processes file content through its hosted service; the linked MIT template is separate from the connector.<br>
  <span>`Web` · [Memory template](https://github.com/SebastiaanBoon/cloud-alter-ego)</span>

- [sqlite-graph-memory](https://github.com/tonydzi/sqlite-graph-memory) - Python CLI and MCP server for searching Markdown folders, including Obsidian vaults, with vector retrieval and graph expansion along existing `[[wikilinks]]`. Reads notes without editing them; currently a pilot requiring local embedding models, with Python 3.12 recommended on Intel Macs.<br>
  <span>`Open source` · `Python` · `CLI`</span>

- [WeKnora](https://github.com/Tencent/WeKnora) - Knowledge platform that supports retrieval and Q&A over Markdown documents and generates interlinked Markdown wiki pages with source citations. Includes page editing and revision rollback; requires model configuration and a running service environment.<br>
  <span>`Open source` · `Web`</span>

- [Scrinium](https://scrinium-note.com/) - Browser notebook with inline Markdown formatting and encrypted sync on the free plan. Imports Markdown files and exports note bodies in plaintext JSON or a Scrinium encrypted backup. Attachments and revision history require a paid plan.<br>
  <span>`Web`</span>

- [YouTube Transcript for Obsidian](https://github.com/tubeagentkit/youtube-transcript-obsidian) - Obsidian plugin that inserts YouTube transcripts into a note or creates Markdown notes with YAML properties and optional clickable timestamps. Requires an account and API key for getyoutubetranscript.com, which receives the video link; usage beyond the free credits is paid.<br>
  <span>`Open source`</span>

- [Plainer](https://plainer.app/) - Browser workspace with a guest editor that saves edits in the current browser. The maintainer documents an import-edit-download workflow for Markdown files; new native notes download as .plainer JSON with Markdown content.<br>
  <span>`Web`</span>

- [Knovum](https://github.com/madebyzan/knovum) - Local-first knowledge workspace with a built-in Markdown editor and direct Markdown import and export, keeping notes on one canvas with PDFs, audio and webpages, with on-device transcription and cited answers.<br>
  <span>`Open source` · `macOS` · `Windows` · `Free option`</span>

<a id="长篇写作"></a>

### Long-form Writing

Compare chapter organization, outlines, revision history and export formats.

- [novelWriter](https://github.com/saga-soft/novelWriter) - Organizes novels and long manuscripts with outlines, metadata and comments. Its Markdown-inspired syntax differs from standard Markdown.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [WonderPen](https://www.tominlab.com/wonderpen) - Organizes manuscripts in a document tree with Markdown, sync and snapshots for chapter-based writing and revision.<br>
  <span>`macOS` · `Windows` · `Linux`</span>

- [ImagineYourBook](https://www.imagineyourbook.com/) - A paid web app for planning books and drafting chapters with AI, with Word, EPUB and Markdown export. Manuscript Rewrite accepts uploaded Word, Markdown, text or HTML files for online processing. Drafts need author review. The trial requires a card and starts paid billing after seven days unless cancelled.<br>
  <span>`Web`</span>

<a id="办公与协作工具"></a>

## Office and Collaboration

<a id="文档协同"></a>

### Document Collaboration

Check collaboration and permissions, then distinguish Markdown input, import/export and actual storage.

- [Feishu Docs](https://www.feishu.cn/product/docs) - Collaborative cloud documents with Markdown export through Download as. Exports retain body structure but exclude comments.<br>
  <span>`Web`</span>

- [WeCom Docs](https://doc.weixin.qq.com/) - Collaborative documents in WeCom; its smart documents accept Markdown/MDX imports through the WeCom CLI.<br>
  <span>`Web`</span>

- [Shimo](https://shimo.im/) - A cloud collaboration suite whose team space can preview Markdown files. Preview support alone does not establish native Markdown editing or export.<br>
  <span>`Web`</span>

- [Tencent Docs](https://docs.qq.com/) - Online collaborative documents; the Enterprise SaaS editor documents basic Markdown formatting through its professional toolbar.<br>
  <span>`Web`</span>

- [Confluence](https://www.atlassian.com/software/confluence) - A team documentation platform with Markdown typing shortcuts that turn input into rich text, suited to existing Atlassian workflows.<br>
  <span>`Web`</span>

- [Boardmix](https://boardmix.com/) - A collaborative whiteboard that imports Markdown documents to generate AI slides.<br>
  <span>`Web`</span>

- [HedgeDoc](https://github.com/hedgedoc/hedgedoc) - A self-hostable collaborative Markdown editor with real-time editing, diagrams and presentation features for shared documents.<br>
  <span>`Open source` · `Web`</span>

- [ONLYOFFICE Desktop Editors](https://github.com/ONLYOFFICE/DesktopEditors) - A desktop office suite whose Doc2md plugin converts formatted documents to Markdown or HTML.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [Seafile](https://github.com/haiwen/seafile) - A file-sync and collaboration platform with Markdown-related document tools for maintaining shared team knowledge.<br>
  <span>`Open source`</span>

- [WPS Writer / KDocs](https://kdocs.cn/) - Edits Markdown source with a split preview and saves to Word or PDF; the web version is available, while desktop access depends on the rollout.<br>
  <span>`Web` · `Windows`</span>

- [Markdown Here](https://github.com/adam-p/markdown-here) - A browser and Thunderbird extension that renders Markdown as rich text for email and web editors.<br>
  <span>`Open source`</span>

- [Google Docs / Drive](https://support.google.com/docs/answer/18289341) - Previews Markdown in Drive and edits .md files collaboratively in Docs without converting them to Google documents, with sharing and comments. Smart chips become text or links; font colors, highlighting and alignment are removed. Requires a Google account; check Obsidian-specific syntax before sharing.<br>
  <span>`Web`</span>

<a id="思维导图"></a>

### Mind Mapping

Distinguish diagrams generated from text from apps that let you continue editing the map.

- [markmap](https://github.com/markmap/markmap) - Turns Markdown headings and lists into interactive mind maps, with web, CLI and editor integrations for reusing existing outlines.<br>
  <span>`Open source` · `VS Code extension` · `Obsidian plugin`</span>

- [XMind](https://xmind.com/) - Moves between Markdown outlines and editable mind maps through import and export.<br>
  <span>`Free option` · `macOS` · `Windows` · `Linux` · `Android` · `iOS`</span>

- [Drawnix](https://github.com/plait-board/drawnix) - An open-source Plait-based whiteboard that turns Markdown into mind maps and Mermaid into flowcharts.<br>
  <span>`Open source` · `Web`</span>

<a id="幻灯片"></a>

### Presentation

Choose the final delivery format first: web, PDF, PPTX, Google Slides or terminal.

- [Slidev](https://github.com/slidevjs/slidev) - A Markdown presentation tool for developers with code highlighting, drawing and LaTeX for technical talks.<br>
  <span>`Open source`</span>

- [reveal.js](https://github.com/hakimel/reveal.js) - An HTML presentation framework with Markdown input, nested slides, speaker notes and PDF export for customizable web presentations.<br>
  <span>`Open source`</span>

- [Marp](https://github.com/marp-team/marp) - Creates slides from Markdown with code highlighting, math and PDF or PPTX export for text-based presentation workflows.<br>
  <span>`Open source`</span>

- [presenterm](https://github.com/mfontanini/presenterm) - Runs Markdown presentations in the terminal with code highlighting, Mermaid and LaTeX support.<br>
  <span>`Open source` · `CLI`</span>

- [mdp](https://github.com/visit1985/mdp) - Displays text-focused Markdown slides in the terminal, using horizontal rules to separate slides.<br>
  <span>`Open source` · `CLI`</span>

- [deck](https://github.com/k1LoW/deck) - A CLI that turns Markdown into Google Slides for presentations that continue in Google's collaborative editor.<br>
  <span>`Open source` · `CLI`</span>

- [patat](https://github.com/jaspervdj/patat) - A Pandoc-based terminal presentation tool with code highlighting and speaker notes.<br>
  <span>`Open source`</span>

<a id="便签与清单"></a>

### Notes and Task Lists

Prioritize capture and task management, and check Markdown export if migration matters.

- [Smartisan Notes](https://cloud.smartisan.com/apps/note/md.html) - Formats Markdown notes and shares them as images for publishing short pieces of text.<br>
  <span>`Free option` · `Web` · `Android` · `iOS`</span>

- [TickTick](https://dida365.com/webapp) - Combines tasks, calendars and habit tracking, with Markdown formatting in task descriptions.<br>
  <span>`Free option` · `Cross-platform`</span>

- [Tasks.md](https://github.com/BaldissaraMatheus/Tasks.md) - A self-hosted Kanban board that stores task cards as Markdown files.<br>
  <span>`Open source`</span>

<a id="网站生成与排版"></a>

## Website Generation and Typesetting

- [BrewPage](https://brewpage.app/) - Hosted service for publishing Markdown as a shareable web page through a browser editor, REST API or MCP. No account required; pages expire after at most 30 days without a profile or 90 with one, with a 5 MB page limit. Mermaid, math and some other Markdown extensions are not rendered.<br>
  <span>`Web`</span>

- [Handoff](https://handoff.host/) - Upload a Markdown file to publish a hosted page. Reuse its slug to update the same link and keep earlier versions at separate URLs. The free plan allows five files and 2 MB per page.<br>
  <span>`Web` · `API` · `Free option`</span>

<a id="静态网站"></a>

### Static Site Generators

Includes static builders and browser-loaded documentation tools. Choose by build environment, themes and interactive content.

- [Docsify](https://github.com/docsifyjs/docsify) - Loads Markdown into a documentation website in the browser without a prebuild step, with themes, search and plugins.<br>
  <span>`Open source`</span>

- [MkDocs](https://github.com/mkdocs/mkdocs) - Builds project documentation websites from Markdown with configurable themes and plugins.<br>
  <span>`Open source`</span>

- [Zola](https://github.com/getzola/zola) - A Rust-based static site generator distributed as a single binary, with Sass, image processing and local search.<br>
  <span>`Open source`</span>

- [VitePress](https://github.com/vuejs/vitepress) - A Vite- and Vue-based documentation generator that supports Vue components inside Markdown for interactive documentation.<br>
  <span>`Open source` · `Vue`</span>

- [Hugo](https://github.com/gohugoio/hugo) - A Go-based static site generator with themes and shortcodes for blogs and other Markdown-driven sites.<br>
  <span>`Open source`</span>

- [Jekyll](https://github.com/jekyll/jekyll) - A Ruby-based static site generator supported by GitHub Pages for publishing Markdown from a repository.<br>
  <span>`Open source`</span>

- [Hexo](https://github.com/hexojs/hexo) - A Node.js blog framework with GFM, themes, plugins and GitHub Pages deployment.<br>
  <span>`Open source`</span>

- [Pelican](https://github.com/getpelican/pelican) - A Python static site generator with multilingual content, Jinja2 themes and RSS or Atom feeds.<br>
  <span>`Open source`</span>

- [Docusaurus](https://github.com/facebook/docusaurus) - A React- and MDX-based documentation generator with versioning, internationalization and search.<br>
  <span>`Open source` · `React`</span>

- [Starlight](https://github.com/withastro/starlight) - An Astro-based documentation framework with Markdown and MDX pages, navigation, search and internationalization for product and project documentation.<br>
  <span>`Open source` · `Node.js` · [Website](https://starlight.astro.build/)</span>

- [Quartz](https://github.com/jackyzha0/quartz) - Publishes Markdown collections as websites with linked-note navigation, useful for digital gardens and public knowledge bases. Check note extensions before migration.<br>
  <span>`Open source` · `Node.js` · [Website](https://quartz.jzhao.xyz/)</span>

<a id="书籍与技术出版"></a>

<a id="e-books"></a>
<a id="电子书"></a>

### Books and Technical Publishing

Build books and reproducible reports, or manage reading. Compare output formats, citations and code execution requirements.

- [mdBook](https://github.com/rust-lang/mdBook) - Builds searchable online books from Markdown chapters, with code highlighting for tutorials and technical documentation.<br>
  <span>`Open source` · `CLI`</span>

- [HonKit](https://github.com/honkit/honkit) - Generates websites and books from Markdown, continuing the legacy GitBook toolchain for existing manuscripts.<br>
  <span>`Open source` · `CLI`</span>

- [GitBook](https://github.com/GitbookIO/gitbook) - The open-source frontend for published GitBook documentation. This repository is not the full hosted authoring platform or the deprecated book-building CLI.<br>
  <span>`Open source` · `Node.js`</span>

- [bookdown](https://github.com/rstudio/bookdown) - An R Markdown publishing package for books and reports in PDF, HTML, EPUB and Word, including executable analysis.<br>
  <span>`Open source` · `R`</span>

- [Crowbook](https://github.com/crowdagger/crowbook) - Builds fiction manuscripts from Markdown chapters into HTML, LaTeX/PDF and EPUB.<br>
  <span>`Open source` · `CLI`</span>

- [Koodo Reader](https://github.com/koodo-reader/koodo-reader) - An ebook manager and reader for multiple formats, with sync and AI-assisted reading.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [calibre](https://github.com/kovidgoyal/calibre) - An ebook manager and converter that processes Markdown through its TXT input options, including ebook-convert --formatting-type markdown.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [lue](https://github.com/paulilaaso/lue) - A terminal reader for EPUB, PDF, Markdown and other documents with text-to-speech and saved progress. Windows use is through WSL.<br>
  <span>`Open source` · `CLI` · `macOS` · `Linux` · `Windows via WSL`</span>

- [Quarto](https://github.com/quarto-dev/quarto-cli) - Publishes Markdown and executable notebooks as reports, books, websites and presentations. Output formats and code execution may require additional engines or tools.<br>
  <span>`CLI` · [Website](https://quarto.org/)</span>

<a id="模板"></a>

### Templates

Check the supported editor and export route before adopting a template.

- [LapisCV](https://github.com/BingyanStudio/LapisCV) - A Markdown resume template for VS Code, Typora and Obsidian that produces PDF resumes.<br>
  <span>`Open source`</span>

<a id="公众号"></a>

### WeChat Official Account

Check formatting, images and code blocks after pasting into the publishing platform.

- [WeChat Markdown Editor (md)](https://github.com/doocs/md) - Formats Markdown for WeChat articles with themes, image hosting and AI assistance.<br>
  <span>`Open source` · `Web`</span>

- [Markdown Nice](https://editor.mdnice.com/) - A browser Markdown editor that applies themes and copies formatted articles into WeChat Official Accounts.<br>
  <span>`Web`</span>

- [MD Publisher (MD 排版助手)](https://microsoftedge.microsoft.com/addons/detail/md-%E6%8E%92%E7%89%88%E5%8A%A9%E6%89%8B/ggimifkpgpbnpempalpkmnnlplklgkdi) - A Microsoft Edge extension that formats one Markdown draft for three platforms: WeChat Official Account rich text with themes and custom CSS (copy and paste into the WeChat editor), plus clean Markdown output for Zhihu and Juejin. Built on the open-source doocs/md editor listed above; the difference is the packaged extension form and the multi-platform tabs. Article content stays in the browser locally. The free version is complete with no watermark; a one-time Pro unlock adds multi-platform export bundles. Currently listed on Edge only.<br>
  <span>`Free option` · [Website](https://alapha888.github.io/md-publisher-extension/) · [Privacy policy](https://alapha888.github.io/md-publisher-extension/privacy.html)</span>

<a id="编码与开发工具"></a>

## Coding and Development Tools

<a id="编程工具"></a>

### Programming Tools

Standalone development environments and extensions are listed separately. Start with the environment you already use.

- [VS Code](https://github.com/microsoft/vscode) - Edits and previews Markdown alongside source code, with extensions for formatting, navigation and publishing. The linked repository is Code - OSS.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

  - [Foam](https://github.com/foambubble/foam) - Organizes linked Markdown notes and a knowledge graph within a VS Code and GitHub workflow.<br>
    <span>`Open source` · `VS Code extension`</span>

  - [Markdown All in One](https://github.com/yzhang-gh/vscode-markdown) - Adds Markdown editing shortcuts, tables of contents, preview and related features to VS Code.<br>
    <span>`Open source` · `VS Code extension`</span>

  - [Marp for VS Code](https://github.com/marp-team/marp-vscode) - Edits and previews Marp Markdown slides in VS Code and exports PDF, PPTX and HTML.<br>
    <span>`Open source` · `VS Code extension`</span>

- [Markdown Pro](https://plugins.jetbrains.com/plugin/33400-markdown-pro) - Extends the bundled Markdown editor in JetBrains IDEs with table editing, Markdown and MDX previews, Obsidian vault graphs, documentation-site navigation and inspections. Requires a paid license after the trial.<br>
  <span>[Website](https://jetplugins.dev/markdown-pro)</span>

- [Trae](https://www.trae.cn/) - An AI development environment whose SOLO document tool generates and edits Markdown project documents. The China edition now labels the coding product TraeCode.<br>
  <span>`macOS` · `Windows` · `Linux`</span>

- [Cursor](https://cursor.com/) - An AI code editor with chat, completion and rewriting for project code and documentation. Check Markdown extensions against your existing workflow.<br>
  <span>`macOS` · `Windows` · `Linux`</span>

- [RStudio](https://github.com/rstudio/rstudio) - An R development environment with R Markdown integration for reproducible reports, slides and web documents.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux` · `R`</span>

- [render-markdown.nvim](https://github.com/MeanderingProgrammer/render-markdown.nvim) - Improves Markdown display inside Neovim with in-buffer rendering. Requires a compatible Neovim setup and the documented parser dependencies.<br>
  <span>`Open source`</span>

- [Jupyter](https://github.com/jupyter/jupyter) - Combines executable code, Markdown cells, math and visualizations in interactive notebooks for analysis, research and teaching.<br>
  <span>`Open source` · `Cross-platform`</span>

  - [Quoll](https://github.com/mtskf/quoll) - Edit and preview Markdown in one VS Code tab. Move the caret into formatted text to reveal its markup and away to render it again.<br>
    <span>`Open source` · `VS Code extension`</span>

<a id="代码片段管理"></a>

### Code Snippet Management

Compare storage, organization and the ability to keep explanations beside code.

- [massCode](https://github.com/massCodeIO/massCode) - A local-first developer workspace combining code snippets, Markdown notes and other development tools, with content stored as plain files.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

- [Lepton](https://github.com/hackjutsu/Lepton) - Manages GitHub Gist snippets with Markdown and Jupyter Notebook rendering for existing Gist collections.<br>
  <span>`Open source` · `macOS` · `Windows` · `Linux`</span>

<a id="开发组件"></a>

### Development Components

Identify the needed layer: editing interface, parsing and conversion, or rendering and display. See the [developer guide](guides/markdown-for-developers.md) for task-based choices.

- [Milkdown](https://github.com/Milkdown/milkdown) - A ProseMirror- and remark-based WYSIWYG Markdown editor framework for building an extensible editing interface.<br>
  <span>`Open source` · `JavaScript`</span>

- [Rich](https://github.com/Textualize/rich) - Renders Markdown, tables and progress bars in Python terminal applications.<br>
  <span>`Open source` · `Python`</span>

- [Marked.js](https://github.com/markedjs/marked) - A JavaScript Markdown-to-HTML parser for browser, server and CLI workflows. Its HTML output is not sanitized automatically.<br>
  <span>`Open source` · `JavaScript`</span>

- [Vditor](https://github.com/Vanessa219/vditor) - A browser Markdown editor with WYSIWYG, instant-rendering and split-preview modes plus diagram support.<br>
  <span>`Open source` · `JavaScript`</span>

- [Cherry Markdown Writer](https://github.com/Tencent/cherry-markdown) - A JavaScript Markdown editor for browser and Node.js environments with themes and extension points.<br>
  <span>`Open source` · `JavaScript`</span>

- [md-editor-v3](https://github.com/imzbf/md-editor-v3) - A Vue 3 Markdown editor component with live preview, dark theme and image paste/upload support.<br>
  <span>`Open source` · `Vue`</span>

- [markdown-it](https://github.com/markdown-it/markdown-it) - An extensible JavaScript Markdown parser with CommonMark support and plugin APIs for custom syntax and rendering.<br>
  <span>`Open source` · `JavaScript`</span>

- [OverType](https://github.com/panphora/overtype) - A Markdown editor library that overlays a textarea on rendered content for aligned editing and preview.<br>
  <span>`Open source` · `JavaScript`</span>

- [Turndown](https://github.com/mixmark-io/turndown) - Converts HTML to Markdown in JavaScript, with configurable rules for importing existing content.<br>
  <span>`Open source` · `JavaScript`</span>

- [Markdown UI](https://github.com/BlueprintLabIO/markdown-ui) - Describes interactive buttons, dropdowns and forms in Markdown for applications that need document-based controls.<br>
  <span>`Open source` · `JavaScript`</span>

- [Markstream](https://github.com/Simon-He95/markstream-vue) - A family of streaming Markdown renderers for AI output. Choose the package for your framework; markstream-vue targets Vue 3 and Nuxt.<br>
  <span>`Open source` · `Vue` · `React` · `Svelte`</span>

- [Editor.md](https://github.com/pandao/editor.md) - An embeddable browser Markdown editor based on CodeMirror, jQuery and Marked, with diagrams and math support.<br>
  <span>`Open source` · `JavaScript`</span>

- [remark](https://github.com/remarkjs/remark) - Processes Markdown as a syntax tree with plugins for inspection and transformation. It is a content-processing pipeline, not an editing interface.<br>
  <span>`Open source` · `JavaScript` · [Website](https://remark.js.org/)</span>

- [react-markdown](https://github.com/remarkjs/react-markdown) - Renders Markdown as React components with configurable elements and plugins. GFM and math require the corresponding extensions.<br>
  <span>`Open source` · `React`</span>

- [Streamdown](https://github.com/vercel/streamdown) - Renders streaming Markdown for React-based AI interfaces, including unfinished blocks. Configure optional code, math and diagram plugins for the features you need.<br>
  <span>`React` · [Website](https://streamdown.ai/)</span>

- [polymark-core](https://crates.io/crates/polymark-core) - Rust library for converting Markdown, HTML, plain text and rich clipboard fragments locally. Returns a count of each kind of content lost during conversion.

<a id="转换工具"></a>

## Conversion Tools

Identify input and output first. Try representative files before converting a collection.

- [pandoc](https://github.com/jgm/pandoc) - Converts Markdown, HTML, Word and other document formats in CLI publishing workflows; PDF output needs an additional rendering engine. Use a separate extractor for PDF input or OCR.<br>
  <span>`Open source` · `CLI`</span>

- [MySkills Markdown to Word](https://myskills.info/markdown-to-word.html) - Browser tool with English and Chinese interfaces that converts pasted Markdown or .md/.txt files to editable DOCX with heading styles and native Word tables. Conversion runs locally without an account. LaTeX stays as source text, and image files are not embedded.<br>
  <span>`Web` · [Chinese interface](https://myskills.info/guides/ai-answer-to-word.html)</span>

- [Lifevor Markdown to Word](https://lifevor.com/en/tools/markdown-to-word/) - Browser converter that exports Markdown to DOCX with editable LaTeX equations as native Word math (OMML) and selectable styles for Word tables. The official documentation says conversion runs locally. Remote images are not embedded.<br>
  <span>`Web` · [Chinese interface](https://lifevor.com/zh/tools/markdown-to-word/)</span>

  - [Eisvogel](https://github.com/Wandmalfarbe/pandoc-latex-template) - A Pandoc LaTeX template for turning Markdown into consistently typeset PDF or LaTeX reports and handouts.<br>
    <span>`Open source`</span>

- [TypeFire Markdown Conversion](https://typefire.app/markdown-converter) - Free, no-account conversion using the TypeFire web editor: paste formatted text from Word, Google Docs, web pages or email to obtain Markdown, or open Markdown and download a Word (.docx) file or copy rich text. Word-to-Markdown uses copied text, not direct DOCX import. The publisher states conversion runs in the browser.<br>
  <span>`Free option` · `Web` · [Markdown to Word](https://typefire.app/markdown-to-word)</span>

- [BranchPaper](https://branchpaper.com/markdown-to-pdf) - Export Markdown as a portrait A4 or US Letter PDF and optionally bundle it with an SVG outline in one ZIP. The outline follows headings and lists while tables stay in the PDF. Very wide tables may become labeled fields.<br>
  <span>`Web` · `Free option`</span>

- [PDFMDTools Markdown to PDF](https://pdfmdtools.com/markdown-to-pdf) - Free browser-local Markdown-to-PDF converter (no account or upload) with optional page breaks before each H2, pre-download PDF pagination review, column-fit tables, and clicking a table row in PDF review to return to its Markdown source line. Supports A4/Letter, portrait/landscape and margin controls. Proprietary; live preview and exported PDF can wrap differently, fonts map to built-in PDF fonts, and long sections may still span pages.<br>
  <span>`Web` · [Pagination example](https://pdfmdtools.com/markdown-to-pdf#shift-cards)</span>

<a id="转成-markdown"></a>

### To Markdown

Choose by input format and execution environment; check headings, tables, images and formulas in the result.

- [doc2md](https://github.com/sakuraqqq/doc2md) - Locally converts PDF, DOCX, XLSX, images, TXT and HTML to Markdown in the browser, with OCR and no file upload. Offline use needs cached resources; complex PDF layout may be lost.<br>
  <span>`Open source` · `Web` · `PWA` · [Try online](https://sakuraqqq.github.io/doc2md/)</span>

- [feishu2md](https://github.com/Wsine/feishu2md) - Downloads Feishu or Lark documents as Markdown using a Go CLI, Docker or an online entry. The repository is seeking maintainers.<br>
  <span>`Open source` · `CLI`</span>

- [noted.md](https://github.com/tejas-raskar/noted.md) - Uses an LLM to turn handwritten PDFs and images into Markdown, including LaTeX equations. Check model setup and data handling before use.<br>
  <span>`Open source` · `CLI`</span>

- [MarkItDown](https://github.com/microsoft/markitdown) - Microsoft's Python converter for PDF, Word, Excel and other files, designed for text analysis and LLM workflows rather than high-fidelity layout reproduction.<br>
  <span>`Open source` · `CLI` · `Python`</span>

- [@cognipeer/to-markdown](https://github.com/Cognipeer/to-markdown) - Node.js library that converts PDF, Word, Excel and HTML files to Markdown. Enable OCR to extract text from scanned PDF pages.<br>
  <span>`Open source`</span>

- [Jupytext](https://github.com/jupytext/jupytext) - Pairs Jupyter Notebooks with Markdown or other text formats for readable Git diffs and version control.<br>
  <span>`Open source` · `CLI`</span>

- [keep-it-markdown (KIM)](https://github.com/djsudduth/keep-it-markdown) - Exports Google Keep notes to Markdown through an unofficial Keep API for migration to other note tools.<br>
  <span>`Open source` · `CLI`</span>

- [YARLE (Yet Another RLE)](https://github.com/akosbalasko/yarle) - Converts Evernote .enex exports into Markdown with metadata, internal links and attachments.<br>
  <span>`Open source` · `CLI`</span>

- [Trafilatura](https://github.com/adbar/trafilatura) - Extracts web text and metadata into Markdown, JSON, CSV or HTML for batch content collection.<br>
  <span>`Open source` · `CLI` · `Python`</span>

- [Zotero Better Notes](https://github.com/windingwind/zotero-better-notes) - Connects Zotero notes, templates and references with Markdown sync and Markdown, Word or PDF export.<br>
  <span>`Open source`</span>

- [html-to-markdown](https://github.com/JohannesKaufmann/html-to-markdown) - A Go library and CLI for converting HTML to Markdown with customizable rules.<br>
  <span>`Open source` · `Go` · `CLI`</span>

- [Docling](https://github.com/docling-project/docling) - Parses PDF and Office documents into structured content and exports Markdown. OCR, model downloads and resource needs depend on the selected pipeline.<br>
  <span>`Open source` · `Python` · `CLI` · [Website](https://docling-project.github.io/docling/)</span>

- [MinerU](https://github.com/opendatalab/MinerU) - Extracts text, tables and formulas from complex documents into Markdown or JSON. Backend requirements vary; its custom license includes additional conditions.<br>
  <span>`Python` · `CLI` · [Website](https://mineru.net/)</span>

- [Marker](https://github.com/datalab-to/marker) - Converts PDF and other documents into Markdown or JSON, with optional LLM assistance. Code and model weights use separate licenses; runtime requirements depend on mode and hardware.<br>
  <span>`Open source` · `Python` · `CLI`</span>

- [Obsidian Web Clipper](https://github.com/obsidianmd/obsidian-clipper) - An official browser extension that saves web content and highlights as Markdown, with templates for repeatable clipping workflows.<br>
  <span>`Open source` · [Website](https://obsidian.md/clipper)</span>

- [ReadGZH](https://github.com/sweesama/readgzh) - Converts existing public WeChat Official Account article URLs into text or Markdown through a hosted website, REST API or remote MCP. Service credits apply; cache search is not a full WeChat search, and images are not a complete offline archive.<br>
  <span>`Open source` · `Web` · `API` · [Website](https://readgzh.site/)</span>

- [PageToMD](https://microsoftedge.microsoft.com/addons/detail/oeffejidgackdoldkcnkekgbmcpmbmdd) - A Microsoft Edge extension that saves the web page open in the browser as clean Markdown, fully locally with no account and no uploads. WeChat Official Account articles (mp.weixin.qq.com) get dedicated handling that keeps headings, images, code blocks and tables and drops the trailing related-articles block. Free for 3 conversions per day; a one-time Pro unlock adds unlimited and batch export. Currently Edge-only; there is no Chrome Web Store or Firefox listing yet.<br>
  <span>`Free option` · [Website](https://alapha888.github.io/muse-plugins/) · [Privacy policy](https://alapha888.github.io/page-to-md-privacy/)</span>

- [PDFtoMarkdown.ai](https://pdftomarkdown.ai/) - A hosted service that converts PDFs to Markdown for Claude, ChatGPT, Obsidian, RAG and agent workflows, with optional OCR for scanned files. Use it in the browser, through a REST API, or from MCP clients with the MIT-licensed @happywp/pdftomarkdown-mcp server. Files are uploaded to the service for conversion. It starts free; larger documents use prepaid pay-per-page credits that do not expire, with no subscription. Check tables and numbers against the source.<br>
  <span>`Free option` · `Web` · `API` · [MCP setup](https://pdftomarkdown.ai/mcp) · [MCP server](https://github.com/happywpco/pdftomarkdown-mcp)</span>

- [PDF to Markdown Converter (Plain Record Labs)](https://apify.com/plainrecordlabs/docs-to-markdown) - An Apify-hosted tool that batch-converts PDF, DOCX, PPTX, XLSX, HTML, CSV and text URLs to Markdown, with optional RAG chunks and ruled PDF tables exported to Excel. Files are fetched and processed on Apify; charges include converted documents, PDF pages and run starts. No OCR, PDF heading detection or password-protected files; unruled PDF tables remain text.<br>
  <span>`Web` · `API`</span>

- [doc2md-lite](https://github.com/tidybytetools/doc2md-lite) - Local Python CLI and MCP server that converts text PDFs and saved HTML files to Markdown, including tables, without an API key. Requires Python 3.10+; no OCR, Word conversion or direct web-page fetching.<br>
  <span>`Open source` · `CLI` · `Python` · [PyPI](https://pypi.org/project/doc2md-lite/)</span>

- [PDF Fan PDF to Markdown](https://pdf.fan/pdf-to-markdown/) - Converts one PDF at a time to downloadable Markdown in the browser without an account. Extracts selectable text and attempts OCR on image-only pages. Up to 25 MB and 200 pages; check reading order and complex tables.<br>
  <span>`Web`</span>

- [JustMarkdown](https://justmarkdown.com/pdf-to-markdown) - Browser PDF converter with local text extraction and OCR by default. Optional hosted OCR uploads the PDF and charges credits per page. Copy or download Markdown and review complex tables, formulas and reading order.<br>
  <span>`Web` · `Free option`</span>

- [Best Latest Apps PDF to Markdown](https://bestlatestapps.com/tools/pdf-to-markdown/) - Free browser page that reads a text PDF with pdf.js and writes Markdown: larger lines become # to ### headings, bullet and numbered lines become lists, and close lines are joined into paragraphs, with optional --- page breaks and a .md download. The file is not uploaded. Tables, images, links and footnotes are not converted, two-column layouts can come out in the wrong order, and scanned PDFs without a text layer are not supported. The site shows ads.<br>
  <span>`Free option` · `Web`</span>

- [ChatGPT & Claude JSON to Markdown](https://github.com/oneguo-boop/chatgpt-claude-json-to-markdown) - Single-file MIT browser tool that converts ChatGPT export .zip or conversations.json and Claude conversations.json into clean Markdown with optional Obsidian YAML frontmatter, processed locally in the browser without uploading files.<br>
  <span>`Open source` · `Web` · [Try online](https://lukaslabs.top/tools/chatgpt-json-to-markdown)</span>

- [Kunavo ChatGPT export to Markdown](https://kunavo.com/tools/chatgpt-export-to-markdown) - Free browser converter for extracted ChatGPT conversation JSON, with conversation and saved-branch selection before Markdown export. Conversation arrays over 512 MiB are read in parts, then exported one conversation at a time; ZIP archives must be extracted first.<br>
  <span>`Free option` · `Web`</span>

- [KeepThread](https://keepthread.jianlanzhiwei.com) - Export open AI conversations from ChatGPT, Claude and other services to Markdown. Chromium browsers can sync updates to a local Obsidian folder. Firefox offers file export or Obsidian links instead. Single chats and five folder syncs are free. Batch export and unlimited sync require Pro.<br>
  <span>`Free option` · [Chrome Web Store](https://chromewebstore.google.com/detail/mgoimbdbkbfkkobhbbfflmhjklfppkaf) · [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/keepthread/) · [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/egenkjkggankklhmildnhiccfgjepani) · [AI LaTeX Fixer](https://keepthread.jianlanzhiwei.com/tools/fix-ai-latex.html) · [Privacy policy](https://keepthread.jianlanzhiwei.com/privacy.html)</span>

- [ConvoExport](https://microsoftedge.microsoft.com/addons/detail/convoexport/akkapiafnelednmcejjeihoggdccbhle) - A Microsoft Edge extension that exports the single ChatGPT or Claude conversation open in the tab to Markdown, Word (.docx) or print-ready HTML/PDF, fully locally with no account, no API key and no network requests. Free for 3 exports per day; a one-time Pro unlock (¥19.9) removes the daily limit. Currently Edge-only and single-conversation only; there is no batch export, no Chrome Web Store or Firefox listing yet.<br>
  <span>`Free option` · [Privacy policy](https://alapha888.github.io/convo-export-privacy/)</span>

- [MyOnlineText Markdown Tools](https://myonlinetext.top/tools/html-to-markdown/) - Browser tools for converting HTML snippets or CSV/TSV to Markdown and generating Markdown tables. Conversion runs in the browser and accepts text input.<br>
  <span>`Web` · [CSV to Markdown](https://myonlinetext.top/tools/csv-to-markdown/) · [Table Generator](https://myonlinetext.top/tools/markdown-table-generator/)</span>

- [Document to Markdown & JSON](https://apify.com/donrulezz/document-to-markdown) - An Apify-hosted tool that converts PDF, DOCX, PPTX, XLSX and CSV files to Markdown, JSON tables and RAG chunks that keep their page, slide or sheet number. It detects PDF headings, reads two-column pages in order, runs OCR on scanned PDF pages, and includes PowerPoint speaker notes and chart data. Files are processed on Apify; charges apply per converted document, extra page and OCR page. Unruled PDF tables and tables on scanned pages stay as text, and OCR has been tested on Latin-script text only.<br>
  <span>`Web` · `API` · [Code examples](https://github.com/Donrulezz/apify-document-to-markdown)</span>

- [Web2MD](https://web2md.org/) - Convert public pages to Markdown on the Web2MD server up to three times a day for free. With Pro, Agent Bridge connects an MCP client to your signed-in Chrome session through the extension and a local bridge. The client receives the page content, including material behind a login.<br>
  <span>`Free option`</span>

- [PDFtoMD](https://pdftomd.page/) - Browser-local PDF to Markdown workbench with side-by-side preview, inline editing, PDF H1-H6 heading tag recovery, optional same-page footnotes, batch/ZIP export, and single-file WebAssembly OCR (up to 50 MB / 20 scanned pages, English and Simplified Chinese + English). Processes up to 200 MB and 1,000 pages per text PDF with no account and no file upload; images, complex tables, and LaTeX equations are omitted or require manual review.<br>
  <span>`Web` · [Samples](https://github.com/MarxHu/pdf-to-markdown-review-examples) · [Privacy](https://pdftomd.page/privacy/)</span>

- [markdownwise](https://markdownwise.com/) - Hosted web converter for both PDF to Markdown (with multi-column reading order, OCR and an extracted image ZIP) and Markdown to styled PDF (from .md or .zip with images). Free without an account for 10 PDFs/day (up to 250 MB, 800 pages, 45 OCR pages per PDF) and 30 Markdown-to-PDF files/day; one-time passes raise limits. Server-side processing, closed source, no password-protected PDFs, and Markdown to PDF shows raw HTML as text with no manual page breaks.<br>
  <span>`Web` · `Free option` · [Pricing](https://markdownwise.com/pricing) · [Benchmark](https://github.com/strivestrat/pdf-to-markdown-benchmark)</span>

<a id="转成图片"></a>

### Image Generation

For individual images, compare preview and layout. For batches, compare APIs, deployment and theme control.

- [MD2Card](https://md2card.com/zh) - Turns Markdown into shareable knowledge cards in the browser, with multiple styles and API access.<br>
  <span>`Web`</span>

- [Markdown To Image](https://github.com/gcui-art/markdown-to-image) - A React component and example web editor for rendering Markdown as customizable poster images.<br>
  <span>`Open source` · `React` · `Web`</span>

- [Markdown To Image Serve](https://github.com/wxingheng/markdown-to-image-serve) - A Next.js and Puppeteer service for generating images from Markdown through an API, with Docker deployment.<br>
  <span>`Open source` · `API` · `Node.js`</span>

- [CurlShot](https://curlshot.com/) - A hosted API that renders Markdown to PNG, JPEG, WebP or PDF for scripts and agent workflows, without managing a browser server. Content is sent to the service; Markdown input is limited to 2 MB and images need public HTTPS URLs. A free monthly allowance and paid plans are available.<br>
  <span>`Free option` · `API` · [HTML and Markdown input](https://curlshot.com/docs/html-and-markdown) · [Markdown to PDF](https://curlshot.com/tools/markdown-to-pdf)</span>

<a id="其他工具"></a>

## Miscellaneous

<a id="命令行工具"></a>

### Command-line Tools

Choose the operation you need: reading, querying, note management or conversion.

- [mdq](https://github.com/yshavit/mdq) - Queries Markdown structure like jq queries JSON, extracting headings, code blocks, links and tables for scripts.<br>
  <span>`Open source` · `CLI` · `macOS` · `Windows` · `Linux`</span>

- [Glow](https://github.com/charmbracelet/glow) - Reads Markdown in the terminal and discovers documents in local directories and Git repositories.<br>
  <span>`Open source` · `CLI` · `macOS` · `Windows` · `Linux`</span>

- [nb](https://github.com/xwmx/nb) - Manages plain-text notes in a CLI and local web interface with Markdown, Git and encryption. Windows requires a Unix-compatible environment.<br>
  <span>`Open source` · `CLI` · `macOS` · `Linux` · `Windows via Unix environment`</span>

- [doxx](https://github.com/bgreenwell/doxx) - Views .docx files in the terminal and exports content as Markdown, CSV or JSON.<br>
  <span>`Open source` · `CLI` · `macOS` · `Windows` · `Linux`</span>

<a id="检查与辅助"></a>

### Checking and Assistance

Formatting checks, natural-language rules and editor navigation solve different problems and can be combined.

- [markdownlint](https://github.com/DavidAnson/markdownlint) - Checks Markdown syntax and style in Node.js and editor workflows for consistent document formatting.<br>
  <span>`Open source` · `Node.js`</span>

- [textlint](https://github.com/textlint/textlint) - Applies configurable rules to natural-language writing in Markdown and plain text.<br>
  <span>`Open source` · `CLI` · `Node.js`</span>

- [Marksman](https://github.com/artempyanykh/marksman) - An LSP server providing Markdown completion, navigation and wiki-link support for compatible editors.<br>
  <span>`Open source`</span>

- [Prettier](https://github.com/prettier/prettier) - Formats Markdown and MDX consistently across a project. Configure prose wrapping and review the diff; formatting does not verify content or links.<br>
  <span>`Open source` · `Node.js` · `CLI` · [Documentation](https://prettier.io/docs/options#prose-wrap)</span>

- [lychee](https://github.com/lycheeverse/lychee) - Checks links in Markdown, HTML and other inputs from the command line or CI. Access blocks and timeouts require review rather than automatic link removal.<br>
  <span>`Open source` · `CLI` · [Website](https://lychee.cli.rs/)</span>

- [Codex OSS Starter](https://github.com/DioExodus99/codex-oss-starter) - Offline Python 3.10+ CLI that compares two revisions of a local Markdown documentation folder to flag links and anchors that still resolve after headings move or swap but may point to the wrong section, complementing reachability checkers such as lychee. Uses only the Python standard library; does not check remote URLs, and flagged warnings require human review.<br>
  <span>`Open source` · `CLI` · `Python` · [Examples](https://github.com/DioExodus99/codex-oss-starter/tree/main/examples)</span>

- [Qiayan Markdown ZIP Link Checker](https://tools.qiayanai.com/tools/markdown-zip-link-checker/) - Browser-local checker that inspects a packaged .zip of Markdown files and attachments for missing or invalid relative links and image paths without extracting the archive or uploading files, and exports a CSV report. Free with no sign-in; limited to 30 MiB ZIPs with UTF-8 Markdown, checks only paths inside the archive (not external URLs), and is closed source.<br>
  <span>`Web`</span>

<a id="ai-相关工具"></a>

### AI-related Tools

Distinguish content generation from extraction, and check model, API and deployment dependencies.

- [ReadmeAI](https://github.com/eli64s/readme-ai) - Generates a README draft from a repository URL or local path. Validate features, installation instructions and examples against the actual project.<br>
  <span>`Open source`</span>

- [Firecrawl](https://github.com/firecrawl/firecrawl) - An API and open-source project for extracting web content as Markdown or structured data for AI and retrieval workflows.<br>
  <span>`Open source` · `API`</span>

- [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) - A Python library using LLMs and graph-based extraction pipelines to turn web and document content into structured outputs.<br>
  <span>`Open source` · `Python`</span>

<a id="图表与公式"></a>

### Diagrams and Math

These tools need renderer integration; a language-tagged code fence alone does not create a diagram.

- [Mermaid](https://github.com/mermaid-js/mermaid) - Generates flowcharts, sequence diagrams and other diagrams from text. Markdown hosts must integrate Mermaid to render its code fences as graphics.<br>
  <span>`Open source` · `JavaScript` · [Website](https://mermaid.js.org/)</span>

- [RouteDiff for Mermaid](https://github.com/gal111111/mermaid-route-diff) - Compare Mermaid flowcharts in two Markdown files to find steps a new route can skip. Copy a Markdown review with an example path. Keep node IDs stable across revisions.<br>
  <span>`Open source` · `Web`</span>

<a id="学习资源"></a>

<a id="books"></a>
<a id="书籍"></a>

## Learning Resources

Start with a syntax reference or follow a book-length introduction to Markdown workflows.

- [《了不起的 Markdown：大语言模型时代的通用语言》](https://book.douban.com/subject/37478156/) - A Chinese-language guide to Markdown writing, Obsidian and language-model-assisted workflows.<br>
  <span>`Documentation`</span>

- [Markdown Guide](https://github.com/mattcone/markdown-guide) - A learning resource with getting-started material, basic and extended syntax, and a cheat sheet. Extension support still depends on the target tool.<br>
  <span>`Documentation` · [Website](https://www.markdownguide.org/)</span>

## Related collections

- [awesome-typora](https://github.com/mansucache/awesome-typora) - Typora plugins, themes, templates and tools.
- [awesome-obsidian](https://github.com/mansucache/awesome-obsidian) - Obsidian plugins, themes, knowledge management and workflows.

## Contributing

Recommend a tool, correct information or share a concrete usage experience through [an issue](https://github.com/mansucache/awesome-markdown/issues/new/choose). Explain the problem it solves and what makes it different from existing entries. See the [contribution guide](contributing.md).

## Updates

See [what changed](CHANGELOG.md) or [subscribe to commits (Atom)](https://github.com/mansucache/awesome-markdown/commits/main.atom).

This list is released under [CC0-1.0](LICENSE). Linked tools have their own licenses.
