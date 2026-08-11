# AttachmentGuard Core v3

This release keeps the proven PDFium/font engine and adds the product/editor layer.

## Added without replacing the core

- Find across every PDF page
- Match navigation
- Atomic verified "Replace all exact matches"
- Undo + Redo
- Reset to original attachment
- Verified change history
- Corrected attachment filename
- Attachment-ready status
- Browser attachment handoff through a stable provider bridge
- `src/provider-bridge.js` is the boundary future Zoho/Gmail connectors will implement

## Important batch rule

Replace All is atomic. AttachmentGuard:
1. snapshots the last-good PDF,
2. edits each exact text-object match through the existing strict PDF verification path,
3. commits only if every replacement succeeds,
4. rolls the entire batch back if any replacement fails.

## Deployment

Replace the files in the existing GitHub repository with this ZIP's contents.
Do not create a new Vercel project. The existing GitHub-connected Vercel project should redeploy automatically.

Expected settings remain:
- Vite
- `npm run build`
- output `dist`
- `npm install`

## Next connector step

Do not change the PDF engine to add email providers.

The provider integration should implement the same handoff boundary used by `src/provider-bridge.js`:
- receive verified PDF bytes + filename
- replace/update the attachment in the provider draft
- return success/failure

That is how Zoho and Gmail can be added without rebuilding PDFium.
