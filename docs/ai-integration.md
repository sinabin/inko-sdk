# Inko integration instructions for AI coding agents

You are adding Inko (npm: `inko-pdf-sdk`), a free Apache-2.0 self-hosted PDF
viewer and annotation SDK, to an existing web application. This file is
self-contained: follow the steps in order and finish with the verification step.
It describes version 1.2.0. If the installed version differs, trust
`node_modules/inko-pdf-sdk/sdk/inko-sdk.d.ts` over this file.

## How it works

- `viewer/` is a prebuilt static app. The host serves it and Inko opens it in an iframe.
- `sdk/inko-sdk.js` is the host-side wrapper. `Inko.mount()` creates the iframe and talks to it with `postMessage`.
- User edits come back as `canvasData`, an opaque string. The host stores it and passes it back to resume editing. The original PDF is never modified.
- Inko has no backend. Storage, authentication, authorization, versioning, and backup belong to the host application.

Do not use Inko if the task needs digital signatures, certification, or
redaction. Tell the user instead.

## Step 1. Inspect the project

Find these before editing. Ask the user only about what the code cannot answer.

1. Framework, package manager, and the directory served as static files at the site root (`public/` in Vite and Next.js, `static/` in SvelteKit, `src/main/resources/static/` in Spring Boot, `wwwroot/` in ASP.NET Core).
2. How the application serves PDFs, and whether that URL has the same origin as the page.
3. Where document data is stored and how existing API routes check permissions.
4. Any existing CSP, `X-Frame-Options`, or auth middleware that applies to static files.

## Step 2. Install and copy the viewer

```bash
npm install inko-pdf-sdk
```

Create `scripts/copy-inko.mjs`. Set `target` to the static directory from step 1.

```js
import { cpSync, rmSync } from 'node:fs'

const source = 'node_modules/inko-pdf-sdk'
const target = 'public/inko'

rmSync(target, { recursive: true, force: true })
cpSync(`${source}/viewer`, `${target}/viewer`, { recursive: true })
cpSync(`${source}/sdk/inko-sdk.js`, `${target}/inko-sdk.js`)
```

Run it with `node scripts/copy-inko.mjs`, add it to the `predev` and `prebuild`
scripts, and add the target directory to `.gitignore`. The viewer and SDK must
always come from the same version, so never copy only one of them. `target` is
deleted on each run: do not point it at a directory that holds other files.

If the project has no Node.js build, run `npm pack inko-pdf-sdk`, extract the
archive, and commit `viewer/` and `sdk/inko-sdk.js` to the static directory.

## Step 3. Mount the viewer

### React and Next.js

```tsx
'use client'

import { useEffect, useRef } from 'react'
import Inko from 'inko-pdf-sdk'

type PdfReviewProps = {
  /** Same-origin absolute path, for example /api/documents/42/file */
  pdfUrl: string
  fileName: string
  /** The canvasData string last saved for this document and user */
  initialCanvasData?: string
  readOnly?: boolean
  /** Must reject when the server did not store the value */
  onPersist: (canvasData: string) => Promise<void>
}

export function PdfReview({ pdfUrl, fileName, initialCanvasData, readOnly = false, onPersist }: PdfReviewProps) {
  const container = useRef<HTMLDivElement>(null)
  // Kept in a ref so that saving does not remount the viewer.
  const latest = useRef({ initialCanvasData, onPersist })
  useEffect(() => {
    latest.current = { initialCanvasData, onPersist }
  })

  useEffect(() => {
    let timer: ReturnType<typeof setTimeout> | undefined
    let pending: string | undefined
    const persist = latest.current.onPersist

    const flush = () => {
      clearTimeout(timer)
      if (pending === undefined) return
      const canvasData = pending
      pending = undefined
      persist(canvasData).catch((error) => console.error('Saving annotations failed', error))
    }

    const viewer = Inko.mount(container.current!, {
      src: '/inko/viewer/index.html',
      pdfUrl,
      fileName,
      readOnly,
      initialCanvasData: latest.current.initialCanvasData,
      locale: 'en',
      onChange(canvasData) {
        pending = canvasData
        clearTimeout(timer)
        timer = setTimeout(flush, 1000)
      },
      onSave(canvasData, ok, message) {
        if (!ok) {
          console.error('Inko could not serialize the annotations', message)
          return
        }
        pending = canvasData
        flush()
      },
      onError: (error) => console.error('[Inko]', error),
    })

    return () => {
      flush()
      viewer.destroy()
    }
  }, [pdfUrl, fileName, readOnly])

  return <div ref={container} style={{ width: '100%', height: '80vh' }} />
}
```

Show save failures in the application's own UI instead of only logging them.

### Any other framework or plain HTML

```html
<div id="inko" style="width: 100%; height: 80vh"></div>
<script src="/inko/inko-sdk.js"></script>
<script>
  const viewer = Inko.mount('#inko', {
    src: '/inko/viewer/index.html',
    pdfUrl: '/documents/example.pdf',
    fileName: 'example.pdf',
    initialCanvasData: undefined, // the saved string, if there is one
    locale: 'en',
    async onSave(canvasData, ok, message) {
      if (!ok) return console.error(message)
      const response = await fetch('/api/annotations/example', {
        method: 'PUT',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify({ canvasData }),
      })
      if (!response.ok) console.error('Saving annotations failed', response.status)
    },
    onError: (error) => console.error(error),
  })
</script>
```

In Vue, Angular, and Svelte, call `Inko.mount(element, options)` in the mounted
hook and `viewer.destroy()` in the unmount hook. Bundled apps can
`import Inko from 'inko-pdf-sdk'` instead of using the script tag.

## Step 4. Store `canvasData`

- Follow the project's existing API, ORM, and migration conventions.
- Store the string unchanged in an unbounded text column (`TEXT`; `LONGTEXT` in MySQL). Do not parse, edit, or truncate it.
- Raise the request body limit for this route. It can reach megabytes, while Express JSON defaults to 100 KB and Nginx to 1 MB.
- Check on the server that the current user may read and write this document. `readOnly` only changes the viewer UI.
- Key by document and user when several people annotate the same PDF. To keep history, insert a new row per save instead of updating.

## Rules that are easy to get wrong

- **The PDF must be same-origin with the viewer.** The packaged viewer's CSP allows only `'self'` and `blob:` connections, so CORS headers alone do not make another origin work. For S3, a CDN, or a separate API domain, proxy the file through the application, or fetch it in the host page and pass `URL.createObjectURL(blob)` as `pdfUrl`. Revoke that URL only after `onPdfLoaded`.
- `pdfUrl` must start with `/`, `http(s)://`, or `blob:`. Paths such as `files/a.pdf` or `./a.pdf` are rejected.
- **Do not feed `onChange` output back into `initialCanvasData` as an effect dependency.** The viewer would remount while the user is drawing.
- `onSave` with `ok === true` means the state was serialized, not that the server stored it. Check the API response.
- The container needs an explicit height. Otherwise the viewer is invisible.
- `X-Frame-Options: DENY` (the Spring Security default) or `frame-ancestors 'none'` blocks the viewer. Use `SAMEORIGIN` or `'self'`, for `/inko/viewer/` only where possible. A host CSP needs `frame-src 'self'`.
- Serve `.mjs` as `text/javascript`. Exclude `/inko/` from SPA fallbacks and auth redirects.
- Never serve the viewer from a CDN such as unpkg. It must be same-origin with the page, unless you rebuild it from source with `VITE_ALLOWED_ORIGINS`.
- The UI language defaults to Korean (`'ko'`). Pass `locale: 'en'` for English and override single strings with `messages`.
- `clear()` clears the current page only.

## Choosing an output

| Need | Call | Result |
| --- | --- | --- |
| Resume editing later | `onChange`, or `save()` with `onSave` | `canvasData` string |
| PDF with filled form fields | `await viewer.exportPdf()` | `ArrayBuffer` without Inko drawings |
| PDF to send to someone | `await viewer.exportFlattenedPdf()` | `{ pdfBytes, report }` with drawings burned in, not editable |

Reject or review the flattened file when `report.hasFailures` is `true`.
Flattening does not preserve an existing cryptographic signature.

## Optional features

Show other reviewers' saved markup as read-only layers, after the PDF has loaded:

```js
viewer.loadUserCanvasOverlay([
  { canvasId: '17', userName: 'Reviewer A', canvasData: reviewA, enabled: true },
  { canvasId: '18', userName: 'Reviewer B', canvasData: reviewB, enabled: false },
])
```

Set `isCurrent: true` on one entry to turn the list into a version history where
exactly one version is selected. Pass that version as `initialCanvasData` too.

Use `theme` (`primaryColor`, `logoUrl`), `tools.enabled`, and `tools.features` to
match the host UI. Every option is typed in `inko-sdk.d.ts`.

## Step 5. Verify in a browser

A successful build does not prove that the viewer works. Run the application and
confirm each item. `/inko/viewer/samples/inko-demo.pdf` is a ready test document.

1. `/inko/viewer/index.html` returns 200 with Inko's HTML, not the application's fallback page.
2. The first PDF page is visible and the console has no CSP, frame, or 404 errors.
3. Drawing with the pen calls `onChange`.
4. After saving and reloading the page, the drawing is still there and still editable.
5. A user without permission cannot read or write the annotations through the API.

Report to the user what you changed, which of these checks you ran, and what
remains for them. Do not claim support, an SLA, or compatibility guarantees on
behalf of Inko; adopters own installation, updates, and maintenance.

## More

- Types: `node_modules/inko-pdf-sdk/sdk/inko-sdk.d.ts`
- Source: https://github.com/sinabin/inko-sdk
- Human documentation (Korean): https://nexth.co.kr/inko/docs/overview
