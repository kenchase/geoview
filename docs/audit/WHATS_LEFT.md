Open items only. History is in archive/. As of 2026-12-10.

# Theme normalization — what's left

## Issue #3813

- Add consistent layer-status labels to both layer lists, announce registered and busy states politely without duplicates, and use the shared error icon for query failures; leave legend-query behavior unchanged.

## Issue #3719 (branch `3719-css-lint`)

- Follow-up: consider checking template literals and DOM style assignments; `ZERO_LENGTH_RESTRICTIONS` currently checks neither.
- Follow-up: add the RuleTester coverage for `ZERO_LENGTH_RESTRICTIONS` that was intentionally left out of the PR.
- Follow-up: include `eslint.config.js` and other tooling files in `format:check` and `lint`; the config has an existing Prettier issue in its `no-floating-promises` config.
- Follow-up: decide whether lint warnings should fail `check`; `no-restricted-syntax` findings are warnings, so `npm run check` still passes.

## Theme and CSS

- Merge GeoView theme extensions in the provider so GeoView themes always supply them; retain external-theme fallbacks.
- Assess raising `palette.contrastThreshold` to 4.5 and review potentially redundant MUI component overrides.
- Fix shadow-template fallbacks for themes without GeoView extensions in `containers-style.ts` and `details-style.ts`.
- Add an ESLint rule against raw colour literals in component styles, with documented exceptions.
- Finish the remaining repository-wide `!important` cleanup.

## Map rendering and overlays

- Propagate per-map themes to measurement and drawing overlays and static CSS.
- Improve click-marker and crosshair visibility over imagery, dark-mode crosshair instruction contrast, and static-scale low-end contrast.
- Review the map export's default colours for the same legibility issues.

## Tables

- Theme MRT pinned-column and hover states.
- Verify Data Table virtualized stripe parity.

## Contrast and interactions

- Fix dark-theme `text.secondary` contrast and improve file-drop heading, layer-icon fallback, annotation-glyph, loading-spinner/cover, and action-hover contrast.
- Resolve selected-hover consistency for NavBar panel buttons, the Guide toggle, and shared variants.
- Fix the Guide button flash on feature selection.
- Review and optimize focus indicators.
- Fix Settings reflow at 320px and scale accessible names in English and French.

## Typography and testing

- Plan the separate Drawer measurement-label typography migration and schedule deprecated typography API removals for the next breaking release.
- Build a UI component gallery for visual and accessibility review in all four themes.
- Test that Enable, Skip, and both skip-link directions land on the intended targets and preserve post-Skip Tab order.
- Test that repeated Settings toggles retain switch focus and Escape restores focus to the trigger, including delayed focus work.
- Test that host click-away preserves focus on the clicked control while a genuine modal contains and restores focus.
- Test that Ctrl/Cmd+M and Ctrl+Q affect only the focused map when two dynamic maps are present, and that static maps remain unaffected.
- Test that map wheel zoom works while Guide search has focus without stealing input focus.
- Retest Settings reflow at 320px and genuine 400% browser zoom with long French labels and text-spacing overrides.
- Test scale radio-group accessible names in English and French.
- Test focus visibility in all four themes and forced-colors mode, including dense and clipped controls.
- Test a Data Table cell whose value is HTML that sanitizes to plain text (for example, `<body>Name</body>`) renders as the cleaned text, with and without a filter.
