# Web platform

Before adding a frontend dependency, implementing browser behavior in JavaScript, or
adding a polyfill, check whether native HTML, CSS, or a browser API handles the
required behavior. Routine edits that introduce none of these need no lookup.

1. Start from [Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance),
   Chrome's guides for coding agents. It is the first source for browser
   behavior and outranks package names or shims mentioned in this workspace's
   docs, older projects, or memory. If its skill is installed, use it. Otherwise
   read the [guide catalog](https://developer.chrome.com/docs/modern-web-guidance/guides.md.txt)
   and open the guide for the task, such as positioning a tooltip; nothing needs
   installing for that. A missing guide does not rule out a native solution.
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
evidence and flag unverified support. Do not assume a polyfill is needed, and
do not spend effort evaluating one before step 2 shows a real gap. If a chosen
shim fails or is unmaintained, report the gap instead of trying alternatives
one by one.
