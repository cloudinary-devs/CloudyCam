# Creating a Production Build and Auditing Your PWA

CRA's `registerServiceWorker()` boilerplate has been replaced by
`vite-plugin-pwa` (installed in
[Creating and Testing a React App](getting-started.md)), which generates
and versions the service worker as part of the Vite build using Workbox.
It's configured in `vite.config.ts`:

```text
    // vite.config.ts
    import react from '@vitejs/plugin-react'
    import { defineConfig } from 'vite'
    import { VitePWA } from 'vite-plugin-pwa'

    export default defineConfig({
      plugins: [
        react(),
        VitePWA({
          registerType: 'autoUpdate',
          workbox: {
            globPatterns: ['**/*.{js,css,html,svg,png,ico}'],
          },
          manifest: {
            short_name: 'CloudyCam',
            name: 'Cloudinary Offline PWA Camera',
            icons: [{ src: 'favicon.svg', sizes: 'any', type: 'image/svg+xml' }],
            start_url: '.',
            display: 'standalone',
            theme_color: '#000000',
            background_color: '#ffffff',
          },
        }),
      ],
    })
```

There's no separate `manifest.json` to hand-edit and no `registerServiceWorker()`
call to remember in `main.tsx` — the plugin emits `dist/manifest.webmanifest`,
`dist/sw.js`, and injects the registration script automatically.

Create a production build:

```text
    npm run build
```

This runs `tsc -b && vite build`: a full type-check followed by the Vite
production build, emitting the optimized bundle plus the generated service
worker into `dist/`. Confirm it succeeds and precaches the app shell —
Vite's output reports the number of precached entries, e.g.:

```text
    PWA v1.3.0
    mode      generateSW
    precache  7 entries (205.25 KiB)
    files generated
      dist/sw.js
      dist/workbox-<hash>.js
```

Serve the production build locally:

```text
    npm run preview
```

Vite's preview server prints a local URL (typically `http://localhost:4173`)
serving the `dist/` build.

As before, open **Google Chrome's Developer Console**, use the **Lighthouse**
panel, and run an audit against the production build to validate PWA
compliance, performance, and accessibility. Full marks still require the
production server to run over HTTPS.
