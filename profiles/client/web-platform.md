# Web platform

Before adding a frontend dependency, implementing browser behavior in JavaScript, or
adding a polyfill, check whether native HTML, CSS, or a browser API handles the
required behavior. Routine edits that introduce none of these need no lookup.

1. Search [Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance/guides)
   by task, such as positioning a tooltip. Use the relevant guide or an available
   Modern Web Guidance skill. No agent plugin or project dependency is required.
   A missing guide does not rule out a native solution.
2. Check current support in [Web Platform Status](https://webstatus.dev/) or
   [MDN](https://developer.mozilla.org/en-US/docs/Web) against the project's
   browser versions, including supported WebViews. For new apps without targets,
   default to [Baseline Newly available](https://web.dev/baseline). Check individual
   methods and CSS values when support differs within a feature.
3. Prefer the native solution. Use newer features as progressive enhancements
   when the core interaction still works without them. For required behavior,
   use feature detection and the smallest necessary fallback. Preserve keyboard
   access and focus behavior. Test the changed interaction and any fallback.

When adding a dependency or custom workaround, explain the specific missing
behavior or browser support gap. If current data is unavailable, use local
evidence and flag unverified support. Do not assume a polyfill is needed.
