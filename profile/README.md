<p align="center">
  <img src="assets/13upto200-org_v2.png" width="100%" alt="13upto200 banner: coastal harbour nautical chart marking zone 13 to 200">
</p>

# 13upto200

**Standalone, local-first tools for documents, files, prompts, and developer workflows.**

*[Deutsch](#deutsch)*

> **Consolidating in (formerly `ellmos` / `*-bricks`).** As of **2026-12-07**, `13upto200` holds **42**
> transferred public tool repositories live (43 public repositories including `.github`, Phase 4a/4b/4c
> transfers complete). Of 51 planned standalone tools across our product lines (nautical miles 13 to 200
> — practical workshop utilities outside the `mile201` assistant core), 42 are live below; `CareCenter-for-Codex`
> remains temporarily in `dev-bricks` for GitHub Pages protection, and the remaining prototypes are pending
> transfer. Each tool runs independently.

---

## Product lines (snapshot 2026-12-07)

### Document, mail & reading tools (12 public live)

Local processing for PDFs, scanned archives, mail intake, academic reading, and structured human notes.

| Tool | Focus |
|---|---|
| [`DokuZen`](https://github.com/13upto200/DokuZen) | Cross-platform document, PDF, OCR, redaction, and conversion suite |
| [`DokuReader`](https://github.com/13upto200/DokuReader) | Local-first document library, topic trees, reading state, and PDF bundling |
| [`CleanMarkdown`](https://github.com/13upto200/CleanMarkdown) | Distraction-free Markdown reader/editor with PDF export |
| [`LitZentrum`](https://github.com/13upto200/LitZentrum) | Academic literature catalog, BibTeX management, and PDF workspace |
| [`PDFtoPDFocr`](https://github.com/13upto200/PDFtoPDFocr) | Batch Tesseract OCR turning scans into searchable PDFs |
| [`PublisherRescue`](https://github.com/13upto200/PublisherRescue) | Local-first Microsoft Publisher (`.pub`) rescue to editable `.docx`, PDF, and ODG |
| [`MediaBrain`](https://github.com/13upto200/MediaBrain) | Local media library and playlist organizer backed by SQLite |
| [`MailProcessor`](https://github.com/13upto200/MailProcessor) | System tray launcher coordinating the local mail-intake tools |
| [`UniversalDocsGrabber`](https://github.com/13upto200/UniversalDocsGrabber) | IMAP/Gmail attachment fetcher with OCR and PDF archiving |
| [`UniversalInvoiceMail`](https://github.com/13upto200/UniversalInvoiceMail) | Invoice/receipt collector with OCR and accounting-ready exports |
| [`UniversalMailCleaner`](https://github.com/13upto200/UniversalMailCleaner) | Safe IMAP/Gmail mailbox cleanup with trash mode and rules |
| [`llm-note`](https://github.com/13upto200/llm-note) | Local-first SQLite notebook written by AI assistants on your behalf |

### Files, search, prompts & workspace utilities (16 public live)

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

### Development, automation & runtime utilities (13 public live, 1 pending)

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
| `CareCenter-for-Codex` *(pending transfer)* | Local maintenance tray and diagnostics CLI for Codex Desktop *(temporarily retained in `dev-bricks` for GitHub Pages protection)* |
| [`safe-start-for-codex`](https://github.com/13upto200/safe-start-for-codex) | Staged startup gate preventing automation launch storms |
| [`companion-for-agy`](https://github.com/13upto200/companion-for-agy) | PTY wrapper capturing Gemini CLI responses cleanly |
| [`zombie-killer-tray`](https://github.com/13upto200/zombie-killer-tray) | Conservative tray cleanup for orphaned MCP and language servers |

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

- **Stand 2026-12-07:** Aktuell **42** übertragene öffentliche Werkzeug-Repositories live in `13upto200` (43 öffentliche Repositories inkl. `.github`; Phase-4a/4b/4c-Umzüge abgeschlossen). Von den 51 geplanten Einzelwerkzeugen (Dokumente, Mail & Lesen · Dateien, Suche & Workspace · Entwicklung, Automation & Laufzeit · Finanzen & Einzelwerkzeuge) sind die 42 Live-Repos oben direkt verlinkt; `CareCenter-for-Codex` verbleibt wegen GitHub-Pages-Schutz vorübergehend in `dev-bricks`, und die 8 Einzelwerkzeuge & Prototypen folgen schrittweise.
- **Gemeinsamer Kern:** lokale Datenspeicherung (SQLite / Dateisystem), klare Trennung vom Assistenzkern (`mile201`) sowie maschinenlesbare Kontextdateien (`llms.txt` / `SKILL.md`).

---

<sub>Idea & review: Geiger · Text assistance: LLM-assisted</sub>
