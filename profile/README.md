<p align="center">
  <img src="assets/13upto200-org_v2.png" width="100%" alt="13upto200 banner: coastal harbour nautical chart marking zone 13 to 200">
</p>

# 13upto200

**Standalone, local-first tools for documents, files, prompts, and developer workflows.**

*[Deutsch](#deutsch)*

> **Consolidating in (formerly `ellmos` / `*-bricks`).** As of **2026-12-24**, `13upto200` holds **48**
> public tool repositories (49 including `.github`), all listed below: practical utilities
> between nautical miles 13 and 200, outside the `mile201` assistant core. Another 8 standalone
> utilities & prototypes are pending transfer. Each tool runs independently.

---

## Product lines (snapshot 2026-12-24)

### Document, mail & reading tools (13 public live)

Local processing for PDFs, scanned archives, mail intake, academic reading, and structured human notes.

| Tool | Focus |
|---|---|
| [`DokuZen`](https://github.com/13upto200/DokuZen) | Cross-platform document, PDF, OCR, redaction, and conversion suite |
| [`DokuReader`](https://github.com/13upto200/DokuReader) | Local-first document library, topic trees, reading state, and PDF bundling |
| [`CleanMarkdown`](https://github.com/13upto200/CleanMarkdown) | Distraction-free Markdown reader/editor with PDF export |
| [`LitZen`](https://github.com/13upto200/LitZen) | Academic literature catalog, BibTeX management, and PDF workspace |
| [`PDFtoPDFocr`](https://github.com/13upto200/PDFtoPDFocr) | Batch Tesseract OCR turning scans into searchable PDFs |
| [`PublisherRescue`](https://github.com/13upto200/PublisherRescue) | Local-first Microsoft Publisher (`.pub`) rescue to editable `.docx`, PDF, and ODG |
| [`MediaBrain`](https://github.com/13upto200/MediaBrain) | Local media library and playlist organizer backed by SQLite |
| [`MailProcessor`](https://github.com/13upto200/MailProcessor) | System tray launcher coordinating the local mail-intake tools |
| [`UniversalDocsGrabber`](https://github.com/13upto200/UniversalDocsGrabber) | IMAP/Gmail attachment fetcher with OCR and PDF archiving |
| [`UniversalInvoiceMail`](https://github.com/13upto200/UniversalInvoiceMail) | Invoice/receipt collector with OCR and accounting-ready exports |
| [`UniversalMailCleaner`](https://github.com/13upto200/UniversalMailCleaner) | Safe IMAP/Gmail mailbox cleanup with trash mode and rules |
| [`llm-note`](https://github.com/13upto200/llm-note) | Local-first SQLite notebook written by AI assistants on your behalf |
| [`mail-connector`](https://github.com/13upto200/mail-connector) | Read-only IMAP connector for AI programs with a local SQLite cache and JSON output |

### Files, search, prompts & workspace utilities (18 public live)

Desktop tools for exploring files, repairing cloud-sync locks, indexing knowledge, managing prompts, and packaging Windows apps.

| Tool | Focus |
|---|---|
| [`ExplorerPro`](https://github.com/13upto200/ExplorerPro) | Tabbed local-first file explorer with privacy checks and previews |
| [`ProFiler`](https://github.com/13upto200/ProFiler) | Document search, deduplication, and content indexing utility |
| [`ProSync`](https://github.com/13upto200/ProSync) | Scheduled local folder synchronization and backup tool |
| [`CloudLockFixer`](https://github.com/13upto200/CloudLockFixer) | Diagnostics and repair helper for stuck cloud-sync placeholders |
| [`SQLiteViewer`](https://github.com/13upto200/SQLiteViewer) | Lightweight SQLite database browser, query view, and exporter |
| [`NoteSpaceLLM`](https://github.com/13upto200/NoteSpaceLLM) | Local RAG workspace and document notebook |
| [`KnowledgeDigest`](https://github.com/13upto200/KnowledgeDigest) | Portable FTS5 search index and digest builder |
| [`ProfiPrompt`](https://github.com/13upto200/ProfiPrompt) | Desktop prompt manager and template organizer |
| [`promptboard`](https://github.com/13upto200/promptboard) | Tray utility for quick access to reusable prompt blocks |
| [`absorber`](https://github.com/13upto200/absorber) | Clipboard-to-file collector in the system tray |
| [`AmpelClip`](https://github.com/13upto200/AmpelClip) | Clipboard privacy guard before pasting across contexts |
| [`RSS-BOOK`](https://github.com/13upto200/RSS-BOOK) | Browser bookmark & RSS feed reader integration |
| [`RSS-BOOKSTORE`](https://github.com/13upto200/RSS-BOOKSTORE) | Native companion host and folder sync for `RSS-BOOK` |
| [`SoftwareCenter`](https://github.com/13upto200/SoftwareCenter) | Desktop launcher for local tools and workspaces |
| [`LaunchBoards`](https://github.com/13upto200/LaunchBoards) | Tabbed workspace launcher sharing the `SoftwareCenter` core |
| [`WinStorePackager`](https://github.com/13upto200/WinStorePackager) | GUI and CLI helper for `AppxManifest` and MSIX packaging |
| [`FavExtract`](https://github.com/13upto200/FavExtract) | Converter between browser bookmark exports and Windows `.url` shortcut folders |
| [`pic2pic`](https://github.com/13upto200/pic2pic) | Local batch image converter as desktop app and CLI |

### Development, automation & runtime utilities (16 public live)

Local IDEs, static analyzers, API probers, repository triage, and desktop automation helpers.

| Tool | Focus |
|---|---|
| [`CodeBox`](https://github.com/13upto200/CodeBox) | PySide6 desktop code editor with LSP diagnostics and Git support |
| [`DevCenter`](https://github.com/13upto200/DevCenter) | Local project dashboard with static checks and build helpers |
| [`pythonbox`](https://github.com/13upto200/pythonbox) | Lightweight Windows Python IDE with integrated debugger |
| [`ApiProber`](https://github.com/13upto200/ApiProber) | Passive REST API endpoint inventory and OpenAPI helper |
| [`MethodenAnalyser`](https://github.com/13upto200/MethodenAnalyser) | Static Python AST analysis for imports, dead code, and duplicates |
| [`githubbot-core`](https://github.com/13upto200/githubbot-core) | Standard-library GitHub triage, reporting, and review receipt core |
| [`WikiStub-Seed`](https://github.com/13upto200/WikiStub-Seed) | Multilingual structured JSON/Markdown knowledge stub generator |
| [`app-rotator`](https://github.com/13upto200/app-rotator) | Windows tray utility for time-slicing resource-heavy desktop apps |
| [`automation-master`](https://github.com/13upto200/automation-master) | Local automation health and scheduling overview |
| [`automizer-for-claude-desktop`](https://github.com/13upto200/automizer-for-claude-desktop) | Scheduler utility for desktop-hosted tasks |
| [`CareCenter-for-Codex`](https://github.com/13upto200/CareCenter-for-Codex) | Local maintenance tray and diagnostics CLI for Codex Desktop ([GitHub Pages](https://13upto200.github.io/CareCenter-for-Codex/)) |
| [`safe-start-for-codex`](https://github.com/13upto200/safe-start-for-codex) | Staged startup gate preventing automation launch storms |
| [`companion-for-agy`](https://github.com/13upto200/companion-for-agy) | PTY wrapper capturing Gemini CLI responses cleanly |
| [`zombie-killer-tray`](https://github.com/13upto200/zombie-killer-tray) | Conservative tray cleanup for orphaned MCP and language servers |
| [`code-tools`](https://github.com/13upto200/code-tools) | Python CLI tools for AST analysis, structural editing, and context extraction |
| [`parallels-entfrierer`](https://github.com/13upto200/parallels-entfrierer) | Keeps the Windows desktop clickable while Parallels RAS apps are open (unofficial) |

### Finance & utilities (1 public live)

| Tool | Focus |
|---|---|
| [`FinancialProof`](https://github.com/13upto200/FinancialProof) | Exploratory local financial data workspace with strict no-advice boundary |

### Focused standalone utilities & prototypes (8 pending transfer)

| Tool | Focus |
|---|---|
| `FolderHome` | Workspace organizer and folder-home dashboard |
| `VisionFlow` | Visual workflow capture and media utility |
| `NemoFold` | Folding/structural experiment and analysis workspace |
| `sentinel-fleet` | Fleet monitoring and status helper |
| `clearance-skill` | Structured clearance check utility |
| `hungrycall` · `researchcall` · `ringedingeding` | Focused experimental communication and workflow utilities |

---

## Design principles

- **Local-first by default:** Tools store data on disk (`SQLite`, JSON, plain Markdown) without requiring external cloud accounts.
- **Usable standalone:** Every utility runs without installing the full assistant stack.
- **Agent-compatible:** Repositories carry machine-readable manifests (`llms.txt` / `SKILL.md`) alongside human UIs.

## Sister organisations

- **[open201miles](https://github.com/open201miles):** home of the **mile201** personal LLM assistant ecosystem (bundles, adaptive installer, shared UI, memory, and agent orchestration).
- **[within12miles](https://github.com/within12miles):** commercial & proprietary software products (private repositories only).

---

## Deutsch

**Eigenständige Local-First-Werkzeuge für Dokumente, Dateien, Prompts und Entwicklungsabläufe.**

Unter **13upto200** sammeln sich die eigenständigen Programme und Dienstprogramme desselben Entwicklers (ehemals unter `ellmos` / `*-bricks`) — der geschützte Werkstatthafen zwischen Seemeile 13 und 200, getrennt vom persönlichen Assistenzsystem unter [open201miles](https://github.com/open201miles).

- **Stand 2026-12-24:** **48** öffentliche Werkzeug-Repositories (49 einschließlich `.github`), alle oben verlinkt: Dokumente, Mail & Lesen · Dateien, Suche & Workspace · Entwicklung, Automation & Laufzeit · Finanzen. 8 weitere Einzelwerkzeuge & Prototypen folgen.
- **Gemeinsamer Kern:** lokale Datenspeicherung (SQLite / Dateisystem), klare Trennung vom Assistenzkern (`mile201`) sowie maschinenlesbare Kontextdateien (`llms.txt` / `SKILL.md`).

---

<sub>Idea & review: Geiger · Text assistance: LLM-assisted</sub>
