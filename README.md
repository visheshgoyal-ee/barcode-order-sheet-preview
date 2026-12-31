# Wholesale Barcode Scanner & Order-Sheet PWA (Montana Co Clothing)

Offline-first Progressive Web App (PWA) engineered for **Montana Co Clothing** to replace handwritten trade-show order sheets with live Code 128 barcode scanning, dynamic scan-to-add catalog onboarding, client-side business card OCR, Google Sheets sync, and 1-tap automated PDF purchase orders.

> Full client case study: **[visheshgoyal-ee.github.io/projects/barcode-scanner.html](https://visheshgoyal-ee.github.io/projects/barcode-scanner.html)**

![Mobile PWA Workflow (Buyer PII Anonymized)](screenshots/pwa_mobile_flow.png)

## Measurable Impact
- **~87% faster booth ordering (`15 min → 2 min`):** Eliminated handwritten style codes, XS–XXL quantity tallies, and manual contact transcription across `87+` catalog items.
- **`$0/mo` serverless infrastructure:** Hosted on Cloudflare Pages with a Google Apps Script + Google Sheets backend, replacing paid third-party trade-show ordering SaaS.
- **Dynamic Scan-to-Add Catalog:** Scanning an unrecognized Code 128 barcode opens an inline SKU form (`Save barcode → style to Catalog`) to add style #, price, description, and size runs directly to the master catalog in real time.

## Automated PDF Purchase Order Output
![Automated Wholesale Order Sheet PDF](screenshots/pwa_pdf_po.png)

## Technical Architecture
- **Frontend:** Vanilla HTML/CSS/JS PWA (`manifest.json` + `sw.js` Service Worker) with `Quagga2` Code 128 decoding and `Tesseract.js` client-side business card OCR.
- **Offline Resilience:** Queues orders locally on dead/congested convention-center Wi-Fi and retries sync automatically.
- **Security Note:** Production Google Apps Script deployment URL and API token have been removed from this public preview repository; configure your own Apps Script `/exec` URL and optional script-property token in the in-app Settings drawer. Raw credit card numbers and CVVs are never stored.
