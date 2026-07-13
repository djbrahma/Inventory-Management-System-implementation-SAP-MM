# docs/ — Print-Ready Consolidated Documents

This folder holds the three consolidated documents that a real engagement would hand over as PDFs. They are provided as **print-ready Markdown** so they stay reviewable and diffable on GitHub; exporting them to PDF takes one command or one click:

| Document | Source | Suggested PDF Name |
|---|---|---|
| [Architecture.md](Architecture.md) | Consolidated from 03_System_Architecture | `Architecture.pdf` |
| [Presentation.md](Presentation.md) | Consolidated from 11_Presentation | `Presentation.pdf` |
| [User Guide.md](User%20Guide.md) | Consolidated from 10_Project_Documents/User Manual | `User Guide.pdf` |

## How to Export to PDF

**Option 1 — VS Code:** install the *Markdown PDF* extension → right-click the file → *Markdown PDF: Export (pdf)*. Mermaid diagrams render if you enable the extension's mermaid support.

**Option 2 — Pandoc (CLI):**
```bash
pandoc "Architecture.md" -o "Architecture.pdf" --pdf-engine=xelatex -V geometry:margin=2cm
```

**Option 3 — Browser:** open the file rendered on GitHub → print → *Save as PDF* (fastest; preserves Mermaid rendering).

Committed PDFs are intentionally avoided: binary files bloat the repository and go stale the moment a source document changes. Generate them at review time from the always-current Markdown.
