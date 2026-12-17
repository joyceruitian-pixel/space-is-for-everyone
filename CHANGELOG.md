# Changelog

## Iterations so far: 5

- Replaced symbolic emoji-style UI marks with CSS-drawn, accessible mission symbols so the website stays consistent without emoji.
- Changed the main type system to an Avenir Next-led readable stack and refreshed spacing, cards, controls, completion screens, mobile layouts, focus states, and reduced-motion behavior.
- Replaced compressed slogan language with clearer student-friendly sentences and renamed the showcase section to Project Walkthrough.
- Added an immediate Space Explorer Certificate after the sixth subject challenge; Project Horizon stays an optional follow-up activity.
- Added a direct certificate route and kept the certificate available from the completion screen and saved browser state.

- Added a six-stage United Space Mission Grand Finale with a real unlock gate, saved stage progress, a graduation badge, and a printable certificate screen.
- Added stronger localStorage migration and a new `finaleProgress` field that safely falls back when missing.
- Improved the Passport so it links to the finale only after all six subject challenges are complete.
- Added a skip link, assertive live-region feedback, and clearer completion messages.
- Kept the earlier applied subject challenges, rover queue editor, patch SVG download, orbit pause/play control, motion settings, and achievement improvements.
- Added subject-completion screens with earned-badge messaging, expedition contributions, dynamic unfinished-mission recommendations, and a launch-next-mission action.
- Added Mission Assembly in the Passport with six real contribution slots and a chronological mission log.
- Added a live mission-report preview that updates as the student edits the title, observation, and conclusion.
- Added a training gate so final challenges cannot be opened by skipping the four required lesson steps.

## Honest limitations

- The complete six-mission playthrough was not finished in this QA pass; all six lesson routes and all six final-activity routes were smoke-tested, and one complete Math subject path was exercised end to end.
- Physical mobile hardware and a screen reader were not tested.
- A fully unlocked six-subject state and Project Horizon completion were not produced through the normal UI during this pass.
