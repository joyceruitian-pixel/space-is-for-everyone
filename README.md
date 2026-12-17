# Space is For Everyone

Live project: https://joyceruitian-pixel.github.io/space-is-for-everyone/index.html  
Repository: https://github.com/joyceruitian-pixel/space-is-for-everyone

## Changelog

Iterations so far: 5

- Added applied three-step challenges, safer localStorage recovery, rover queue editing, SVG patch download, orbit pause/play, motion settings, stronger achievements, clearer feedback, and browser-tested navigation and persistence.
- Added the six-stage United Space Mission Grand Finale, a saved finale checkpoint field, a locked-until-ready gate, a graduation badge, and a printable certificate screen.
- Added subject-completion screens, dynamic next-mission recommendations, Mission Assembly, a chronological mission log, live report preview, and training gates that prevent skipped final challenges.
- Added a required Space Explorer Certificate after all six subject challenges, while keeping Project Horizon optional.
- Replaced emoji-style UI marks with CSS-drawn symbols and updated the type, spacing, focus, mobile, and reduced-motion polish.
- Remaining limitations: physical mobile and screen-reader testing, a complete six-mission playthrough, and the fully unlocked finale path are not yet verified end to end.

## Run locally

Open `index.html` in a modern browser or serve this folder with any static server. No install, build step, API key, or backend is required.

The local browser regression pass verified all six lesson routes, all six final-activity routes, lesson advancement, reload persistence, rover completion, planet facts, orbit control, and zero browser console errors. Responsive breakpoints, keyboard-focusable controls, reduced-motion support, safe text escaping, and storage fallback behavior were reviewed.
