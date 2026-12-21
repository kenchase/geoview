# Local z-index verification plan

This is an ignored, local working note for the current uncommitted z-index changes. Use the existing
development server on port 8080; do not start or stop it for these checks.

## Reproduce

1. Open `http://localhost:8080/zindex-checks.local.html` after both maps initialize.
2. Select **Run checks**, then **Run in fullscreen**. Fullscreen requires a user gesture and browser
   permission. Read the results on the page and in the console; a SKIP is not a pass.
3. Open `http://localhost:8080/attribution-wrapper-zindex.local.html`. Select **Run real GeoView
   component checks**. The host header is tested at 100, 1000, 1450, 2000, and 9999.
4. Retry missing legend/lightbox cases when the remote WMS is available. The host page is a local
   approximation, not the actual production host.

The map checks temporarily position some elements to create overlaps and force visibility and pointer
events for the hover-tooltip tier. Those checks do not prove that natural feature hover activates.
Record each element's computed z-index, stacking-context chain, actual overlap, and hit-test result;
values in different stacking contexts cannot be compared in isolation.

## Coverage and observations

| Scenario | Current observation | Follow-up |
| --- | --- | --- |
| Dropdown inside modal | Above modal in normal mode. | Repeat with keyboard and after any provider change. |
| API modal in native fullscreen | Not hit-testable; its portal is outside the fullscreen shell. Dependent modal comparisons were skipped or failed. | Track as a pre-existing fullscreen issue; retest after its fix. |
| Attribution and version poppers vs modal tier | Passed in normal mode. | Retest in fullscreen after the API modal fix. |
| Resize popper vs modal tier | Fullscreen comparison blocked by invisible modal. | Retest after the API modal fix. |
| Lightbox tooltip | Above the lightbox in normal and fullscreen tests. | Retry if remote legend image is unavailable. |
| Lightbox vs map chrome | Above sampled app bar, navigation and map info. | Verify manually in both modes. |
| Loading vs dropdown | Above the dropdown in the tested overlap. | Repeat in both modes after changes. |
| Loading vs open lightbox and tooltip | Loading was inside an inert ancestor and was not hit-testable over the lightbox; tooltip was above. Its visual extent is the map area, not necessarily the lightbox viewport. | Decide the intended visual and interaction contract; test both visibility and hit-testing. |
| Swiper vs navigation | Failed: swiper computed `auto`, navigation 150. | Restore a valid 151 layer and test both orientations and themes. |
| Hover tooltip vs controls | Forced-visibility tier check passed; natural feature hover was not exercised. | Test a real queryable feature and verify activation and stacking. |
| Map info vs app-bar panel | Passed at a temporarily created overlap. | Also verify the ordinary layout. |
| Two maps | Sampled normal-mode overlay checks passed; other map comparisons are inapplicable in native fullscreen because it is outside the fullscreen top layer. | Repeat with deliberately overlapping maps and both map orders. |
| Snackbar | Rendered at 1400. | Verify its ordering where it actually overlaps other overlays. |

## Host-header comparison

`C` = above the header at sampled overlap points; `O` = occluded; `?` = unavailable, not verified.
Each cell is **before / current**. The current column uses actual GeoView components. The before
column is a live CSS-only simulation using old z-index values on the current components, not a run
of the historical build. At equal z-index, DOM order and ancestor stacking contexts matter.

| Host header | Modal (1300 / 1300) | Default Popper (2000 / 1401) | Lightbox (2000 / 1401) | Loading (10000 / 1499) | Tooltip (15000 / 1500) |
| ---: | :---: | :---: | :---: | :---: | :---: |
| 100 | C / C | C / C | ? / C | C / C | C / C |
| 1000 | C / C | C / C | ? / C | C / C | C / C |
| 1450 | O / O | C / O | C / O | C / C | C / C |
| 2000 | O / O | C / O | C / O | C / O | C / O |
| 9999 | O / O | O / O | O / O | C / O | C / O |

The equal-2000 result is specific to this fixture's paint order. Other DOM hierarchies or host
stacking contexts can produce different results. A visible element that does not overlap the header
is not proof of relative order; inspect the detailed runner output.

## Plugin-theme follow-up

- The Swiper map plugin has a separate React root without GeoView's ThemeProvider. Its `useTheme`
  therefore receives MUI's default, which lacks the custom map-navigation key.
- A narrow fix restores Swiper's local 151 ordering. A broader, separate change could provide the
  reactive per-map GeoView theme to every MapPlugin root; verify live light/dark switches, multiple
  maps, custom palettes, plugin MUI overrides, cleanup, and fullscreen portals.
- Current built-in light and dark palettes share the same default Swiper artwork color, so equality
  of that particular color does not prove the plugin receives the correct theme.
