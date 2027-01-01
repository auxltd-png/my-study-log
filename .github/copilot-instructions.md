# Copilot instructions for this repository

## Purpose and scope

- This is a small, dependency-free Japanese diary application that runs entirely in the browser.
- Keep changes small and compatible with opening `index.html` directly; do not add a build step, package manager, framework, or server dependency unless the user explicitly requests it.
- Preserve the existing product purpose: date-based daily mood and memo records stored in `localStorage`.
- README, UI copy, and data behavior are all part of the user experience. Keep the UI in Japanese unless a change explicitly asks for another language.

## Architecture

- `index.html` defines the page structure and connects `styles.css` and `app.js`.
- `styles.css` contains the complete visual system and responsive layout.
- `app.js` owns data loading/saving, form behavior, filtering, editing, deletion, rendering, and SVG chart generation.
- `README.md` documents the public behavior and storage format.
- The repository has no test runner, package manifest, bundler, or generated build output.

## Data and behavior rules

- The storage key is exactly `tiny-diary.entries.v1`.
- Preserve the entry shape:
  - `id`: stable string
  - `date`: ISO date string (`YYYY-MM-DD`)
  - `mood`: one of `happy`, `calm`, `normal`, `tired`, or `sad`
  - `note`: trimmed user text
  - `createdAt`: ISO timestamp
  - `updatedAt`: ISO timestamp
- Keep one entry per date. Saving the same date overwrites that record and preserves its `id` and `createdAt`.
- Sort entries newest date first for normal display.
- The mood score values in `app.js` are `happy: 5`, `calm: 4`, `normal: 3`, `tired: 2`, `sad: 1`.
- If adding or changing moods, update `app.js`, matching options in `index.html`, and the README table together.
- Treat stored JSON as untrusted: tolerate invalid JSON, non-array values, and unknown mood values without crashing.

## JavaScript conventions

- Use plain browser JavaScript and DOM APIs.
- Follow the existing function-oriented, camelCase style.
- Prefer existing helpers and state flow: load entries once, mutate `entries`, call `saveEntries()`, then `render()` or the relevant render function.
- Preserve empty-state, filter, edit, delete, save-state, character-count, and biorhythm behavior.
- Escape user-provided text before placing it in `innerHTML`.
- Do not introduce inline event handlers or unnecessary global dependencies.
- Use browser APIs safely across direct-file and normal HTTP usage.
- Keep generated SVG and chart behavior valid and accessible.

## HTML and CSS conventions

- Preserve semantic structure, form labels, fieldsets, legends, button types, and unique IDs.
- Keep CSS changes in `styles.css`; use existing variables for color and spacing where possible.
- Preserve the two-panel desktop layout and the existing mobile breakpoints.
- Maintain keyboard usability and visible focus states.
- Preserve `aria-live`, `aria-label`, `aria-labelledby`, and hidden-state behavior unless the accessibility improvement requires a correction.
- Avoid visual-only information: mood is represented by both text and a face symbol.

## Validation

- Before finishing, inspect the diff and verify:
  - the app still opens through `index.html`,
  - saving, editing, deleting, searching, filtering, and switching dates work,
  - localStorage data remains backward compatible,
  - invalid or missing mood values do not break rendering,
  - user-entered memo text is not interpreted as HTML,
  - desktop and narrow/mobile layouts remain usable,
  - no console errors or broken resource references were introduced.
- There is no automated test suite. If the task requires tests, prefer a small browser-manual check or a test addition only when the change is substantial and compatible with the repository's no-build approach.

## Change discipline

- Make the smallest complete change that satisfies the request.
- Do not rewrite unrelated sections or rename public storage keys for stylistic reasons.
- Update `README.md` when behavior, storage, or supported features change.
- Explain or record migration steps if localStorage data format changes.
