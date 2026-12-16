# Browser client architecture

Read for startup, routing, controllers, build, or browser compatibility. These
are defaults for a new browser app. Existing code and project requirements win.

| Area | Suggested location and owner |
| --- | --- |
| Boot | `src/index.html` for the shell; `src/index.ts` for the app import |
| Composition | `src/app.ts` wires the shell, router, guards, and route table |
| Routing | `src/controllers/router.ts` when routing outgrows the composition root |
| Screens and UI | `src/pages/` for route targets; `src/components/` for reusable UI |
| Domain and IO | `src/controllers/` for state, transport, and persistence; `src/lib/` for small generic helpers |
| Build | `scripts/` for esbuild |

- Use Lit as the rendering layer. Do not introduce React, Vue, Next.js, Tailwind,
  CSS-in-JS, framework routers, state libraries, or similar layers unless explicitly
  requested. Do not build a custom framework around browser APIs.
- For an SPA, use one route table with the native Navigation API and
  `URLPattern`. Intercept eligible same-origin navigations, handle the initial
  URL, and keep real links usable.
  Lazy-load pages and await only their needed domain data. Keep guards in routing;
  the API enforces authorization.
- Share domain state through exported controller instances. Use
  `@lit-labs/signals` for shared reactive state and `SignalWatcher` for components
  that read it. Use the package's `signal()` or the existing `Signal.State` pattern;
  do not assume Signals are a native browser API. Pages own temporary UI state.
  Generic components take properties and emit events; domain-aware ones may read
  controllers. Controllers do not import pages or components.
- Give async work an owner. Cancel superseded operations or ignore stale results
  when requests overlap. Add retries, rollback, or error distinctions only when
  behavior needs them. Keep durable caches with their owning controller: IndexedDB
  for structured data, `localStorage` for small preferences. Keep sensitive data
  out of caches and logs unless explicitly needed and protected.
- Use a small esbuild ESM build with code splitting for lazy routes. Determine
  the actual scripts, output directory, and stylesheet pipeline from the project.
  Default to standard CSS for new clients. Keep existing CSS processing
  steps that the project relies on.
  Edit source, not generated output. Client build variables are public.
- Set target browsers first. This file names no polyfills and plans no
  polyfill folder or compatibility boot step: start without them. Add a shim
  only after the [web platform](web-platform.md) check finds a gap in the
  recorded targets for behavior the product requires, and pick it from current
  guidance at that point, not from memory or older project docs. Optional
  motion should degrade to an immediate update. Check embedded WebViews
  separately if supported.
- For installable or offline apps, add a manifest and service worker as needed.
  Define cache lifetime and offline behavior; do not cache authenticated responses
  indiscriminately. Do not scaffold PWA assets for every browser UI.
