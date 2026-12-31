# BookSnap

A lightweight, single-file web application for scanning bookshelf photos and extracting structured book metadata (title, author, document type, and readability status).

## Live Demo
- Frontend (Netlify): https://dulcet-zuccutto-8b1df9.netlify.app

## Features
- Drag-and-drop upload, file picker, and live camera capture with shelf alignment guide
- Uncertainty-aware spine recognition (`clear`, `partial`, `blank`, `unreadable`)
- Preserves physical duplicates (one physical spine = one entry)
- Search, category filtering, Grid/List view, local scan history, and CSV/JSON export
