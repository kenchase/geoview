# Colour normalization — decisions

Outstanding colour work: see [WHATS_LEFT.md](./WHATS_LEFT.md).

Status: colour decisions and D1-D8 are closed; implementation and verification
follow-ups remain in [WHATS_LEFT.md](./WHATS_LEFT.md). D7 is confirmed as written.

## #3720 colour decisions

- **Invariant whites:** use `common.white` for image/artwork canvases and map backings. These are
  deliberate neutral surfaces, not theme-derived UI backgrounds. The North Arrow wrapper's unused
  colour was removed because its SVG artwork has explicit fills and strokes.
- **Tabs:** remove the arbitrary pink indicator override; the indicator falls back to MUI's primary
  colour. The footer covers it, so this does not change the visible UI.
- **AOI title strip:** use `inverseContent.surface` and `.text`, expressing the existing
  contrast-reversed surface with the shared theme role.
- **Primary borders:** `.bordered-primary` uses `primary.main`; selected-border overrides no longer
  need `!important` because the owner-level rule supplies the same appearance.
- **Map-info hover:** mouse-position keeps neutral text and uses MUI's normal `action.hover`
  background, matching Attribution rather than inventing a hover foreground.
- **Table rows:** Details and Data Table share theme-owned stripe and hover tokens. MRT remains
  responsible for its own hover and pinned-cell overlays.
- **Severity roles:** info is blue (`#0277bd`), distinct from success green (`#2e7d32`); error and
  success keep MUI defaults, and warning is `#b45309`. Each main colour has at least 4.5:1 contrast
  with white. MUI derives `light` and `dark` shades from `main`.
- **Severity graphics:** `palette.severityGraphic` supplies contrast-adjusted icon colours; the
  `MuiSvgIcon` override applies them to semantic severity icons, and `getSeverityGraphic(theme)`
  provides external-theme fallbacks.
- **Map artwork and extensions:** map artwork has its own grouped palette role rather than borrowing
  semantic UI colours. `palette-extensions.ts` centralizes palette getters and external-theme
  fallbacks.
- **Layer status rows:** use opaque MUI-derived severity tints (`lighten(light, 0.9)` in light mode,
  `darken(light, 0.6)` in dark mode) with neutral text. Registered is a routine info/busy state.
- **Search highlights:** Guide and Data Table use `searchHighlight`, independent of warning; MRT
  receives the match background through its documented theme option.
- **Documentation:** the public theming guide explains palette roles; the styling guide describes
  their use and the intentional exceptions.

---

## P1. Latent theme bugs — **DONE**

Fixed ahead of normalization, so the semantic layer is not built on a broken theme.

| Defect                                                    | Resolution                                                                                                                                                            |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `palette.secondary` built from GeoView primary            | Generator now reads `geoViewColors.secondary`. `default.ts` secondary set to `#515BA5` to mirror primary; `secondary.dark` index aligned to `[200]` to match primary. |
| `canada.ca` secondary `#5b7592`                           | Commented; under review with the theme owner. Now reaches `palette.secondary` for real.                                                                               |
| `palette.mode` never set                                  | Added as a third parameter to `generateThemeOptions`, defaulting to `'light'`. All four cases in `theme.tsx` pass it explicitly.                                      |
| `info` and `success` both `#2e7d32`                       | Resolved in #3720: info is `#0277bd` (4.80:1 against white); success remains `#2e7d32` (5.13:1).                                                                 |
| `backgroundcolor` typo in `MuiListItem` dragging override | Override removed as dead code.                                                                                                                                        |
| `Palette.border.primary`                                  | Removed.                                                                                                                                                              |

**Open follow-up:** some custom overrides may now be redundant, since MUI's dark
defaults apply correctly for the first time. Handle during phase 2, when
`theme.components` is being reviewed anyway. Method is manual: comment out one
override, check both light and dark, keep what changes.

---

## P2. Upgrade to MUI 9.5.0 — **DONE**

The branch uses MUI 9.5.0 and the #3720 implementation and documentation were checked against that
version.

---

## D1. Theme dimensions — **A: flat, four independent themes**

No brand requires a dark variant. `dark` is not a dark version of any brand — it has
its own primary (`#8ec4fa`) unrelated to geo.ca's purple. With no second dimension to
model, `colorSchemes` would add structure for a problem that does not exist.

Consequences: no provider restructure, no `schema.json` change, no public API break.
`palette.mode` now describes each theme accurately, which is all the mode-awareness
needed.

Revisit only if a brand later requires a dark variant.

---

## D2. Mode selection — **moot; explicit config only**

Follows from D1. The per-map `theme` config decides. No system preference, no
cross-tab sync, no scheme precedence rules.

---

## D3. `cssVariables` — **No; deferred to separate scope**

Evaluated previously and judged scope creep. Confirmed here: with D1=A the
mode-switching benefits do not apply, the main remaining benefit is static CSS
reaching tokens (phase 5, small), and the cost lands on every file in phases 3 and 4.

The nested `ThemeProvider` in the overview map is the specific thing to test whenever
this is revisited.

**This is a deliberate deferral, not an oversight. Do not propose it again within this
project.**

---

## D4 / D5. Canonical palette and the indexed ramps — **MUI roles for UI; ramp retained for map rendering**

These are one decision. The ramp survives in UI code only because MUI's four slots
cannot serve `bgColor.dark[800]`; removing the ramp from UI requires a semantic layer
to replace it.

**Decided:**

- UI styling uses MUI's standard palette roles and the four slots
  (`main`/`light`/`dark`/`contrastText`).
- The 20-step ramps are retained for OpenLayers and map rendering, as a documented
  exception with a named consumer.
- Prefer MUI's existing role names over inventing new ones. Custom tokens only where
  MUI has no concept for the role.

**Rationale:** 41 shades per colour means shade selection happens by eye. Two
developers styling the same kind of border pick `dark[300]` and `dark[250]`, and
nothing records that they meant the same thing. Four slots plus semantic roles remove
that room for drift.

**Expected mapping direction** — most ramp usage resolves to names MUI already has:

| Current usage                 | MUI role                                          |
| ----------------------------- | ------------------------------------------------- |
| borders, separators           | `divider`                                         |
| panel and page surfaces       | `background.paper`, `background.default`          |
| muted text                    | `text.secondary`                                  |
| disabled text                 | `text.disabled`                                   |
| hover, selected, focus states | `action.hover`, `action.selected`, `action.focus` |

`geoViewColor.grey` alone currently does six of these jobs across 18 usages.

**Accepted cost:** there is no four-slot equivalent for `dark[800]`. Colours will shift
slightly. This is a design pass with per-cluster review, not a mechanical substitution,
and it gets its own phase.

---

## D6. Focus-ring contract — **Decided: leave as is**

The GeoView focus helpers are not a duplicate of MUI's `focusVisible` API.
`docs/audit/FOCUS.md` found nine call sites, and most style targets MUI
cannot reach: an OpenLayers native button, a focusable Box with
`role="note"`, and three wrapper rings where a child receives focus but the
indicator is drawn on the parent group. MUI's global option has no way to
express a wrapper target.

Consolidating would remove the shared ring from roughly four controls while
keeping the helper for the rest, plus all of the per-component geometry
overrides. That is a smaller split rather than consolidation, with a real
risk of keyboard accessibility regressions that visual review would not
catch.

The `focusIndicator` pair stays in `geoViewColor` rather than moving to a
standard palette role. The contract needs two colours, and MUI's second
layer is a CSS shadow, not a palette role — `action.focus` cannot express
it.

Revisit only if MUI's API gains wrapper-target support, or if the custom
call sites reduce to MUI components alone.

---

## D7. Scope — **confirmed as written**

**In:** viewer UI, theme source, `theme.components`, first-party static CSS
(`style.css`, drawer stylesheet).

**Out:** user map symbology and drawing colours (API/config data, separate product
decision); JSON test fixtures; demo, sandbox and release HTML; vendored CodeMirror CSS.

First-party static CSS is in scope by intent, but unreachable in practice while
D3 stands: a plain stylesheet cannot read the theme, and `cssVariables` is
deferred. This is a current implementation limitation, not an oversight.

Follows from D5 — map rendering keeps the ramp, so it is not part of this work.

---

## D8. `nativeColor` — **Deferred**

Depends on D3, which is deferred. OpenLayers may not accept CSS relative-colour syntax.
