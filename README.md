# Demo build — Asynchronous Semantic Data Extraction

Built bundle for the live demo. Source lives in the private client repo.

**Live:** https://retsumdk.github.io/semantic-extract-demo/

## What this is

A static build of the extraction demo: drop a document on the page, choose a form, and read
every field back with the sentence it was taken from. Each result carries a value, a
confidence, and a status — `filled`, `uncertain` or `empty` — so an uncertain read is shown as
uncertain rather than guessed at.

This repository contains build output only (`index.html`, `404.html`, `assets/`). There is no
application source here; the library and its test suite live in the private source repo.

## Try it

1. Open the live URL above.
2. Load one of the bundled fixtures (an invoice, a purchase order, a supplier form) or drop your
   own `.txt`, `.md`, `.html`, `.csv`, `.json`, `.rtf`, `.docx` or text-layer `.pdf`.
3. Pick a form and press extract.
4. Click any field to see the quoted line it came from. Copy the result as JSON or CSV.

Extraction happens in a web worker in your browser. No document is uploaded, no account is
created, and nothing is stored server-side — the page is a static bundle served by GitHub Pages.

## What the demo shows

- **Layout independence** — the same form is read from a two-column invoice, a stacked letter and
  a pipe table, because fields are located by their labels and the values beside them, not by
  coordinates.
- **Honest uncertainty** — a label whose value is missing reports `empty` with a reason, and a
  value read from an ambiguous line reports `uncertain` with the competing candidates.
- **Provenance** — every filled field keeps the source line, so a reviewer can check the machine's
  work instead of trusting it.
- **Form-shaped output** — the field list you chose is the schema; the result is the record.

## How the build is produced

`npm run build:demo` builds the web bundle with the demo's own base path (`/semantic-extract-demo/`)
and copies it to `demo/`. The publish step copies that directory into this repository's root,
rewrites root-absolute asset paths to the site prefix, and force-pushes. The Pages workflow serves
`main` at `/semantic-extract-demo/`.

Because the deploy replaces the tree, `README.md` and `LICENSE` are carried across from the
published repository rather than regenerated; `JOB/bin/deploy-demo.sh` reads them back through the
GitHub API before staging. A rebuild therefore keeps this file and the license.

## Limits

- Text-layer documents only: scanned images and image-only PDFs are out of scope, because the
  demo does no OCR.
- One form at a time; a document is matched to the field list you choose, not to a discovered
  schema.
- The bundle is pinned to the source commit it was built from — the demo is a snapshot, not a
  release channel.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Retsumdk.
