<p align="center">
  <img src="assets/13upto200-org_v2.png" width="100%" alt="13upto200 banner: coastal harbour nautical chart marking zone 13 to 200">
</p>

# 13upto200

**Standalone, local-first tools for documents, files, prompts, and developer workflows.**

*[Deutsch](#deutsch)*

> **Consolidating in (formerly `ellmos` / `*-bricks`).** As of 2026-12-07, `13upto200` holds **1**
> transferred public tool repository ([`PublisherRescue`](https://github.com/13upto200/PublisherRescue)) (`Phase 4` migration underway); 51 standalone tool repositories
> across four product lines are scheduled to consolidate into `13upto200` (nautical miles 13 to 200
> — practical workshop utilities outside the `mile201` assistant core). Each tool runs independently;
> repository links go live here as transfers complete.

---

## Product lines (snapshot 2026-12-07)

### Document, mail & reading tools (12 tools)

Local processing for PDFs, scanned archives, mail intake, academic reading, and structured human notes.

| Tool | Focus |
|---|---|
| `DokuZen` | Cross-platform document, PDF, OCR, redaction, and conversion suite |
| `DokuReader` | Local-first document library, topic trees, reading state, and PDF bundling |
| `CleanMarkdown` | Distraction-free Markdown reader/editor with PDF export |
| `LitZentrum` | Academic literature catalog, BibTeX management, and PDF workspace |
| `PDFtoPDFocr` | Batch Tesseract OCR turning scans into searchable PDFs |
| [`PublisherRescue`](https://github.com/13upto200/PublisherRescue) | Local-first Microsoft Publisher (`.pub`) rescue to editable `.docx`, PDF, and ODG |
| `MediaBrain` | Local media library and playlist organizer backed by SQLite |
| `MailProcessor` | System tray launcher coordinating the local mail-intake tools |
| `UniversalDocsGrabber` | IMAP/Gmail attachment fetcher with OCR and PDF archiving |
| `UniversalInvoiceMail` | Invoice/receipt collector with OCR and accounting-ready exports |
| `UniversalMailCleaner` | Safe IMAP/Gmail mailbox cleanup with trash mode and rules |
| `llm-note` | Local-first SQLite notebook written by AI assistants on your behalf |

### Files, search, prompts & workspace utilities (16 tools)

Desktop tools for exploring files, repairing cloud-sync locks, indexing knowledge, managing prompts, and packaging Windows apps.

| Tool | Focus |
|---|---|
| `ExplorerPro` | Tabbed local-first file explorer with privacy checks and previews |
| `ProFiler` | Document search, deduplication, and content indexing utility |
| `ProSync` | Scheduled local folder synchronization and backup tool |
| `CloudLockFixer` | Diagnostics and repair helper for stuck cloud-sync placeholders |
| `SQLiteViewer` | Lightweight SQLite database browser, query view, and exporter |
| `NoteSpaceLLM` | Local RAG workspace and document notebook |
| `KnowledgeDigest` | Portable FTS5 search index and digest builder |
| `ProfiPrompt` | Desktop prompt manager and template organizer |
| `promptboard` | Tray utility for quick access to reusable prompt blocks |
| `absorber` | Clipboard-to-file collector in the system tray |
| `AmpelClip` | Clipboard privacy guard before pasting across contexts |
| `RSS-BOOK` | Browser bookmark & RSS feed reader integration |
| `RSS-BOOKSTORE` | Native companion host and folder sync for `RSS-BOOK` |
| `SoftwareCenter` | Desktop launcher for local tools and workspaces |
| `LaunchBoards` | Tabbed workspace launcher sharing the `SoftwareCenter` core |
| `WinStorePackager` | GUI and CLI helper for `AppxManifest` and MSIX packaging |

### Developer & runtime utilities (15 tools)

Local IDEs, static analyzers, API probers, repository triage, and desktop automation helpers.

| Tool | Focus |
|---|---|
| `CodeBox` | PySide6 desktop code editor with LSP diagnostics and Git support |
| `DevCenter` | Local project dashboard with static checks and build helpers |
| `pythonbox` | Lightweight Windows Python IDE with integrated debugger |
| `ApiProber` | Passive REST API endpoint inventory and OpenAPI helper |
| `MethodenAnalyser` | Static Python AST analysis for imports, dead code, and duplicates |
| `githubbot-core` | Standard-library GitHub triage, reporting, and review receipt core |
| `WikiStub-Seed` | Multilingual structured JSON/Markdown knowledge stub generator |
| `app-rotator` | Windows tray utility for time-slicing resource-heavy desktop apps |
| `automation-master` | Local automation health and scheduling overview |
| `automizer-for-claude-desktop` | Scheduler utility for desktop-hosted tasks |
| `CareCenter-for-Codex` | Local maintenance tray and diagnostics CLI for Codex Desktop |
| `safe-start-for-codex` | Staged startup gate preventing automation launch storms |
| `companion-for-agy` | PTY wrapper capturing Gemini CLI responses cleanly |
| `zombie-killer-tray` | Conservative tray cleanup for orphaned MCP and language servers |
| `FinancialProof` | Exploratory local financial data workspace with strict no-advice boundary |

### Focused standalone utilities & prototypes (8 tools)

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

- **Stand 2026-12-07:** Aktuell **1** Fach-Repository übertragen und öffentlich ([`PublisherRescue`](https://github.com/13upto200/PublisherRescue), `Phase 4` läuft); 51 eigenständige Werkzeug-Repositories in vier Produktlinien (Dokumente & Lesen · Dateien, Suche & Workspace · Entwicklung & Laufzeit · Einzelwerkzeuge & Prototypen) sind für die schrittweise Bündelung in `13upto200` vorgesehen; Links werden nach Abschluss des jeweiligen Transfers freigeschaltet.
- **Gemeinsamer Kern:** lokale Datenspeicherung (SQLite / Dateisystem), klare Trennung vom Assistenzkern (`mile201`) sowie maschinenlesbare Kontextdateien (`llms.txt` / `SKILL.md`).

---

<sub>Idea & review: Geiger · Text assistance: LLM-assisted</sub>
