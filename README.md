# BhashaX V2

A mobile-friendly browser app for extracting English text from PDFs, OCR for scanned pages, translating pages to Hindi, and exporting translated text.

## Features
- PDF.js text extraction
- Tesseract.js English OCR for scanned pages
- Page-by-page Hindi translation via the public MyMemory endpoint
- Retry failed pages, copy page text, adjustable preview size
- TXT download and browser Print → Save as PDF

## Deploy
GitHub Actions deploys the repository root to GitHub Pages. In Settings → Pages, choose GitHub Actions as the deployment source if needed.

## Limitations and privacy
- OCR and translation require internet access.
- The public translation endpoint can be rate-limited or unavailable.
- PDF export is a newly typeset text document; it does not preserve the original PDF's exact layout, images, charts, or table positions.
- Text is sent to third-party OCR/translation services when those features are used. Do not process sensitive documents.
- This is a browser web app, not an Android APK or offline translation model.
