# Dependency Review and Target Environment

This tutorial was originally written against `create-react-app`, React class
components, Node.js 6, and a hand-rolled `axios` + base64 upload to
Cloudinary. As of this revision (August 2026), that stack has several
problems worth calling out before touching any code.

## What was outdated or deprecated

* **`create-react-app`** — no longer maintained; the React team's own docs
  point people at Vite (or a framework like Next.js/Remix) instead.
* **Node.js 6** — long past end-of-life. Even Node 18 and Node 20 have since
  gone end-of-life (Node 20's LTS window closed April 2026).
* **React class components** — supported indefinitely, but hooks are the
  documented default for new code, and `componentDidMount`/`componentDidUpdate`
  make the offline/online transition logic in `ClCamera` harder to read than
  the equivalent `useEffect`.
* **`registerServiceWorker()` boilerplate** — CRA's hand-maintained service
  worker registration is replaced by `vite-plugin-pwa`, which generates and
  versions the service worker (via Workbox) as part of the build.
* **Raw `axios` POST of a base64 JSON body to Cloudinary** — works, but
  inflates payload size by ~33% (base64 encoding overhead) and pulls in a
  dependency for something `fetch` + `FormData` does natively. It's also the
  same shape as Cloudinary's older jQuery upload plugin
  (`cloudinary-core`/`jquery.cloudinary.js`), which is legacy — current
  guidance is direct REST calls or the current SDKs, not the jQuery plugin.
* **Hand-built transformation strings** (`l_logo,g_south,y_20`) for image
  overlays — still valid syntax, but manually joining comma-separated
  parameters has no type checking and is easy to get subtly wrong (parameter
  order, missing `fl_layer_apply`). Cloudinary's current JS guidance is the
  `@cloudinary/url-gen` SDK's fluent layers API.

## Target stack

| Layer | Previous | Target |
|---|---|---|
| Runtime | Node.js 6+ | **Node.js 22 LTS or newer** (24 LTS also fine) |
| Build tool | `react-scripts` (CRA, webpack) | **Vite 8** |
| UI library | React 16, class components | **React 19**, function components + hooks |
| Language | JavaScript | **TypeScript 5/6** |
| HTTP client | `axios` | native **`fetch`** |
| Cloudinary integration | raw REST calls, string-built transformations | **`@cloudinary/url-gen`** for URL/overlay generation; REST `fetch` for unsigned uploads |
| PWA / service worker | CRA's `registerServiceWorker()` | **`vite-plugin-pwa`** (Workbox-based) |
| Linting | none specified | **oxlint** (Vite's current scaffolded default) |

The scaffolded project lives in [`cloudy-cam-pwa/`](cloudy-cam-pwa) and
`engines.node` in its `package.json` is set to `>=22.12.0` accordingly.

## Dependency review results

Run from `cloudy-cam-pwa/`:

```text
    npm audit
    npm outdated
```

As of this revision:

* **`npm audit` — 0 vulnerabilities** across 420 resolved packages (7
  production, the rest dev/build tooling such as Vite, TypeScript, and
  Workbox).
* **`npm outdated`** flags two dev-only packages ahead of the installed
  range: `@types/node` (26.x available) and `typescript` (7.x available,
  a major version built on the new native `tsgo` compiler). Both are pinned
  to the ranges Vite's own scaffolding shipped; upgrading `typescript` to
  the 7.x line is a deliberate decision to make later rather than an
  automatic bump, since it's a new major toolchain, not a patch release.
* One transitive **deprecation notice** (not a vulnerability):
  `glob@11.1.0`, pulled in by `vite-plugin-pwa` → `workbox-build`. No CVE is
  associated with it; it's tracked here as a package-hygiene item to revisit
  when `vite-plugin-pwa` bumps its `workbox-build` dependency.
* The development machine used for this pass was on **Node.js 20.19.5**,
  which is itself past its LTS end-of-life (April 2026) — `npm install`
  correctly warned (`EBADENGINE`) that it's below the `>=22.12.0` floor this
  project now declares. Upgrade the local Node runtime before developing
  against this project.

Re-run both commands periodically — `npm audit` reflects the advisory
database at the time it's run, not a one-time guarantee.
