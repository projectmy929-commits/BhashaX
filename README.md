# BhashaX

Browser-based English PDF text extraction, OCR for scanned pages, Hindi translation, and TXT export.

## Deploy
The GitHub Actions workflow deploys the repository root to GitHub Pages on pushes to `main`. In repository Settings → Pages, select GitHub Actions as the deployment source if it is not already selected.

## Current limitations
- OCR and translation require an internet connection.
- Translation uses the public MyMemory endpoint and may be rate-limited or unavailable.
- Output is translated TXT, not a layout-preserving PDF.
- Images, complex tables, and original page formatting are not recreated in the export.
