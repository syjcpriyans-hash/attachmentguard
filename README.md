# AttachmentGuard Core — Vercel deployment

This package is a plain Vite website. PDFs are processed in the browser with PDFium WebAssembly.

## What makes this build reliable

- Uses `@embedpdf/pdfium@2.14.4`
- Copies `pdfium.wasm` from `node_modules` into `public/assets/pdfium.wasm` during install/build
- Production browser fetches PDFium from the same HTTPS website: `/assets/pdfium.wasm`
- Validates the WebAssembly magic header before initialization
- Initializes PDFium with `init({ wasmBinary })` and `PDFiumExt_Init()`
- Runs a real PDFium self-test (new PDF + new page) before enabling PDF upload
- Never leaves an endless spinner; boot stages have timeouts and diagnostics
- PDF editing is browser-local; no backend document storage
- Uses true PDF text objects, not white-box overlays

## Vercel

Framework preset: Vite
Build command: npm run build
Output directory: dist
Install command: npm install

Usually Vercel detects these automatically.

After deployment, verify:
1. Open the site: Engine Health should show `ENGINE: PASS ✅`
2. Open `https://YOUR-DOMAIN/assets/pdfium.wasm` in a new tab. It should download/serve a WASM binary, not an HTML page.
3. Click `Run engine self-test`. It should PASS.
4. Upload a selectable-text PDF.
