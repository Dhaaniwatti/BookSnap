# BookSnap

A lightweight, single-file web application for scanning bookshelf photos and extracting structured book metadata (title, author, document type, and readability status).

## Live Demo
- Frontend (Netlify): https://dulcet-zuccutto-8b1df9.netlify.app

## Features
- Drag-and-drop upload, file picker, and live camera capture with shelf alignment guide
- Uncertainty-aware spine recognition (`clear`, `partial`, `blank`, `unreadable`)
- Preserves physical duplicates (one physical spine = one entry)
- Search, category filtering, Grid/List view, local scan history, and CSV/JSON export

## Screenshots

### Web Interface
![BookSnap UI](docs/ui-home.jpg)

### Scan Upload & Summary (21 Total Spines: 15 Clear, 6 Partial)
![Scan Summary](docs/scan-summary.jpg)

### Duplicate-Preserving Results (`1 spine = 1 entry`)
Multiple physical copies are preserved as separate cards (e.g., *Computational Structural Mechanics* ×3, *Elastic Stability of Structural Elements* ×4, *Analysis of Structures* ×2), while missing authors are honestly marked `PARTIAL`.
![Scan Results Part 1](docs/scan-results-1.jpg)
![Scan Results Part 2](docs/scan-results-2.jpg)

### n8n Workflow Pipeline
`Webhook` → `Upload file` / `Download file` → `Analyze an image` (Gemini) → `Item list split` → `Title validation` (Google Books) → `Data normalized` → `Reaggregates list` → `Respond to Webhook`.
![n8n Workflow](docs/n8n-workflow.jpg)
