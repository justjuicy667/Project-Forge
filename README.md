# Project Forge

Offline-first Word document code generator. Build, save, preview, and export full projects without API tokens or data limits.

## Features

- **Named project save/load** — Save multiple projects in the browser. Load, rename, or delete anytime.
- **Live visual preview** — See the document as you build it.
- **Copy prompt & code** — One-click copy for AI prompts or the generated Node.js script.
- **Full exports**:
  - Download actual `.docx` file
  - Download ready-to-run project ZIP (`generate.js` + `package.json` + `README.md`)
  - Export project as JSON (backup / restore)
  - Individual file downloads
- **Works offline** — Progressive Web App. After one online visit the core app and libraries are cached.
- **GitHub-ready** — Exported projects run with `npm install && npm run generate`.

## Quick Start

1. Unzip and open `index.html` in a browser.
2. Build a document with blocks (headings, paragraphs, lists, tables).
3. Give it a project name and click **Save**.
4. Use the export buttons to download code, ZIP, JSON, or the `.docx`.

## Install as App

Open once online → browser menu → “Install” or “Add to Home Screen”. After that it works offline for building, saving, previewing, and code export.

## Files

- `index.html` — The full application
- `manifest.json` — PWA manifest
- `sw.js` — Service worker for offline caching

All data stays in your browser (localStorage). No accounts, no servers, no tokens.
