# AttachmentGuard Core v2 — permanent PDF foundation

This version keeps the same Vercel/PDFium website foundation and replaces the fragile glyph checker.

## What v2 fixes

PDF subset fonts can use PDF-specific encodings and ToUnicode maps that are not fully represented in the raw embedded TTF/OTF `cmap`. The old checker could therefore falsely say that characters already visible in the PDF were "missing".

v2 verifies replacement characters in this order:

1. **PDF-native repertoire** — characters already used by the exact same embedded font program, read through `FPDFText_GetUnicode()` and accepted only when `FPDFText_HasUnicodeMapError()` reports no error.
2. **Embedded font cmap** — raw decoded embedded font data parsed by opentype.js.
3. **Exact Font Resolver** — only for characters still unresolved.
4. **Transactional save/reopen audit** — every accepted edit is serialized, reopened by PDFium, and checked again with the PDF-native Unicode map, font/style checks and collision checks.

This fixes the false-positive case where an original string such as `ON L5N 3T5` visibly contains O/N/L/etc but the subset font's raw cmap does not advertise them.

## Exact Font Resolver order

1. Exact compatible font already elsewhere in the same PDF
2. Local browser Font Vault (IndexedDB)
3. Installed desktop font via Chrome/Edge Local Font Access
4. User uploads the exact TTF/OTF

No silent font substitution.

## Font Vault

When the user approves an exact installed/uploaded font, AttachmentGuard can remember it in IndexedDB on that browser. The font is not uploaded to a backend. This avoids asking for the same exact licensed font repeatedly.

## Acceptance rule

PASS requires:
- saved PDF reopens
- PDF object text is exact
- PDF-native Unicode mapping has no errors
- no zero-Unicode mapped characters
- PDF-native character sequence matches the replacement
- font size, weight, italic, colors, stroke, render mode and transform are preserved
- the same embedded font program is preserved for in-place edits
- resolved font is embedded for rebuild edits
- no newly-created layout collision

## Deploy

Replace the existing GitHub repository files with this package. Vercel redeploys automatically.

Vercel settings remain:
- Framework: Vite
- Install: `npm install`
- Build: `npm run build`
- Output: `dist`
