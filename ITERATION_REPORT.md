# Iteration Report

Iterations so far: 5

## Scope

This iteration continued the existing HTML/CSS/vanilla-JavaScript website. Working features were preserved. The main remaining competition gap was the missing multidisciplinary finale.

This polish pass continued that work by connecting completed subjects into an expedition, preventing final-challenge skipping, improving the completion and portfolio experience, and closing the final rubric gaps around visual consistency and the required certificate.

## New improvements

- Removed emoji-style symbols from the website and replaced them with CSS-drawn subject, badge, rover, avatar, and certificate marks.
- Reworked the visual system around a readable Avenir Next-led font stack, clearer spacing, responsive controls, visible focus rings, and reduced-motion support.
- Replaced a compressed subject-section slogan with a plain-language explanation and renamed the showcase label to Project Walkthrough.
- Added a required Space Explorer Certificate that unlocks as soon as all six subject challenges are complete, independent of the optional Project Horizon finale.

- Added subject-completion screens with a real badge moment, progress toward six subjects, a contribution explanation, and a dynamic next-mission recommendation.
- Added Mission Assembly and a chronological flight record to Mission Passport. Records are created only once when a subject challenge is completed.
- Added a live mission-report preview so students can see how title, observation, and conclusion fit together.
- Added a four-step training gate before every final challenge to protect the educational chunking loop.
- Added an expedition contribution model connecting Math supplies, Science findings, the report, the patch, the rover program, and the crew plan.

## Issue log

### 1. Missing multidisciplinary finale

- Where: `app.js`, route handling and Passport.
- What happened: The site had six subject challenges but no culminating activity using them together.
- Should happen: After all six challenges, students should unlock one connected mission and a graduation result.
- Fix: Added the United Space Mission with six saved stages for supplies, planetary evidence, communication, visual design, rover planning, and teamwork. Added a locked state, a completion certificate, the `graduate` badge, and Passport links.
- Tested: Clean browser load of `#finale` confirmed the locked gate and its accessible heading/button structure. The unlocked completion path remains to be tested through a full six-challenge run.

### 2. Finale progress could not be represented in saved data

- Where: `defaultState()` and `loadState()` in `app.js`.
- What happened: There was no dedicated state field for a multi-stage finale.
- Should happen: A refresh should keep the student on the same finale stage without trusting arbitrary percentages.
- Fix: Added `finaleProgress`, normalized it as an object, and save stage numbers only after correct answers.
- Tested: Syntax check passed and the locked route loaded with no console errors.

### 3. Keyboard and screen-reader feedback was incomplete

- Where: `index.html` and interaction feedback in `app.js`.
- What happened: There was no skip link or assertive announcement channel for important achievement/finale updates.
- Should happen: Keyboard users should reach the app quickly and important feedback should be announced.
- Fix: Added a skip link, an assertive live region, and finale feedback with `aria-live`.
- Tested: Accessibility tree showed the skip link, semantic headings, named buttons, and the locked finale content.

### 4. Earlier final challenges were too shallow

- Where: Math, Science, and History challenge rendering in `app.js`.
- What happened: Each previously used one answer to finish.
- Should happen: A student should apply several ideas before earning recognition.
- Fix: Added three-stage applied checks with meaningful explanations and saved checkpoints.
- Tested: Math challenge stage 1 advanced to stage 2 and stayed on stage 2 after reload in the browser.

### 5. Rover and Space Explorer needed stronger controls

- Where: rover controls and Space Explorer renderer in `app.js`.
- What happened: The rover queue was harder to revise and orbit animation had no explicit pause/play control.
- Should happen: Students should be able to edit a plan and pause motion when needed.
- Fix: Added remove-last, clear-queue, reset, collision feedback, and pause/play orbit control while preserving the existing activities.
- Tested: Earlier browser regression verified rover completion and Mars facts; current syntax and clean-load checks passed.

### 6. Students could open final challenges without completing lessons

- Where: `challengePage()` in `app.js`.
- What happened: A direct `#challenge/...` route could bypass the four lesson steps.
- Should happen: The final activity should open only after all four training steps for that subject are complete.
- Fix: Added a four-step completion gate with a clear Continue training action.
- Tested: The code path now reports the number of completed steps and renders the training gate before the final activity.

### 7. Subject completion did not guide the next learning choice

- Where: challenge completion flows in `app.js`.
- What happened: Completion saved data but did not show the next unfinished mission or explain the connection.
- Should happen: Students should see recognition, the contribution they made, and a choice of what to do next.
- Fix: Added `subjectComplete()` with summaries, connections, recommendations, and Mission Map/Passport actions.
- Tested: The completion function is now called after the three-step challenges, the report, the patch, and the rover.

### 8. The report builder had no live preview

- Where: Reading & Writing final challenge.
- What happened: Students entered text without seeing a mission-document result.
- Should happen: The report should visibly assemble while they write.
- Fix: Added a safe live preview for title, observation, and conclusion.
- Tested: Input listeners and safe escaped rendering were checked by syntax and browser route smoke tests.

## This pass's browser evidence

- Completed one full Math subject path in the browser: four lesson answers, the three-stage final challenge, the completion screen, the dynamic Science recommendation, Mission Assembly contribution, and the chronological Passport log.
- Verified an unfinished Science final route shows the new “Training comes first” gate.
- Verified the Passport shows Math as a completed expedition contribution and records its completion date.
- Rechecked the new finale route after the changes; the locked state loaded without console errors.

## Verification summary

- `node --check app.js`: passed.
- Six lesson routes: loaded and rendered correctly.
- Six final-activity routes: loaded and exposed controls.
- Representative lesson answer: immediate feedback and step advancement worked.
- Saved challenge checkpoint: remained after reload.
- Mobile viewport at 375px: no horizontal overflow; compact menu displayed.
- Browser console errors on tested routes: none observed.

## Remaining work

The strongest remaining QA step is to use a fresh browser profile and complete all 24 lesson answers, all six subject challenges, and every finale stage end to end. Physical phone testing, screen-reader testing, and a final visual review at 320px and 430px should also be completed before claiming full submission readiness.

## Rubric audit

- PASS — Six subject missions connect Math, Science, Reading & Writing, Art & Design, Engineering & Technology, and History & Teamwork to space exploration.
- PASS — Each subject has four short lesson steps, a visible counter, a progress bar, and an applied challenge route.
- PASS — Training gates prevent direct challenge skipping.
- PASS — Completion screens award unique subject badges, record one mission-log entry, show expedition contribution, and recommend an unfinished subject.
- PASS — The sixth completed subject unlocks the required Space Explorer Certificate; Project Horizon is optional.
- PASS — Source scan found no website emoji glyphs, no Dr. Rivera text, and no generic Inter/system-ui primary font declaration.
- NOT VERIFIED — A complete fresh six-subject playthrough, physical-device testing, screen-reader testing, and a saved screenshot were not completed in this pass.
