# BhashaX V4 — Complete Hindi PDF Translator

A mobile-friendly browser app for reading text PDFs and scanned PDFs, translating English text into Hindi, and exporting the full result.

## What changed in V4

- **PDF text spacing:** PDF.js text items are reconstructed using their x/y positions, text widths, line endings, and actual word gaps. The app no longer inserts a space between every text item.
- **Unicode-safe translation chunks:** Long pages are split by UTF-8 byte length without cutting Devanagari characters or emoji. The original whitespace between chunks is preserved when translated chunks are reassembled.
- **Scanned PDF OCR:** Tesseract.js OCR is reused across scanned pages instead of creating a new worker for every page. OCR is used when the selectable text layer is empty or unusually short.
- **Hindi font rendering:** Noto Sans Devanagari is loaded where available, with system Devanagari fallbacks. Result and export styles explicitly use normal letter spacing, normal word spacing, and readable line height.
- **Page-by-page review:** Original text and Hindi translation are shown separately. Users can copy the Hindi text from an individual page.
- **Complete exports:** TXT and Hindi-only PDF downloads are enabled only after all readable pages have translated successfully. The Original + Hindi PDF keeps a rendered copy of each original page and adds its complete Hindi translation on a following page.
- **Retry and failure reporting:** Failed pages show a reason and can be retried. A translation-service quota is not represented as a successful translation.

## How it works

1. Choose a PDF (up to 35 MB and 100 pages).
2. Read its text layer; scanned/near-empty pages use browser-side English OCR.
3. Translate each readable page in small UTF-8-safe chunks using the public MyMemory English-to-Hindi endpoint.
4. Review original text and Hindi output, retry failed pages, and export only when all readable pages are translated.

## Privacy and limits

- The text translation endpoint is a public third-party service. Text sent for translation leaves the browser; do not upload confidential, medical, financial, identity, or password documents.
- The public translation endpoint can have daily quotas, rate limits, outages, and variable translation quality. This app does not promise unlimited translation or silently claim failed pages are complete.
- OCR model files and JavaScript libraries are downloaded from their configured CDNs. OCR processing itself runs in the browser.
- The Original + Hindi PDF uses rendered page images for the source pages and typeset Hindi pages for the translation. It is not an editable recreation of the original PDF layout.
- This is a browser app, not an offline translation model or Android APK.

## Tests

Run the built-in regression tests with Node.js 22 or later:

```sh
node --test tests/bhashax-core.test.mjs
```

The tests cover PDF text-item spacing, line breaks, missing text geometry, UTF-8 byte limits, Unicode integrity, and long-word splitting.

## Deploy

GitHub Actions runs regression tests on pull requests and pushes to `main`. The Pages workflow deploys the repository root to GitHub Pages. In Settings → Pages, choose GitHub Actions as the deployment source if needed.
