# Theme normalization — held values

## Resolved by #3720

- **Done — invariant whites, unused North Arrow wrapper colour, and pink tab indicator:** `refactor(ui): Normalize invariant colours and remove tab indicator override (#3720)`.
- **Done — AOI title strip:** `fix(aoi): Use inverse content colours for title strips (#3720)`.
- **Done — `.bordered-primary` and selected-border `!important`:** `refactor(ui): Normalize selected layer borders (#3720)`.
- **Done — mouse-position hover:** `fix(ui): Add standard hover tint to mouse-position button (#3720)`.
- **Done — shared Details/Data Table row stripes and hover:** `fix(ui): Unify table row colours (#3720)`.
- **Done — distinct info/success roles and severity contrast:** `fix(ui): Use one AA-safe colour per severity (#3720)`.
- **Done — `palette.severityGraphic`, grouped map artwork, and palette-extension getters:** `refactor(ui): Centralize map artwork colours and palette extension helpers (#3720)`.
- **Done — MUI-derived layer status-row tints, Guide search highlights, and Data Table filter-match highlighting:** `fix(ui): Accessible layer status colours and theme-owned search highlights (#3720)`.
- **Done — public colour and palette guidance:** `docs(ui): Document theme colour roles and palette extensions (#3720)`.

## Current held colour expressions

| Source file / selector or symbol | Current value | CSS property | Why no standard role fits |
|---|---|---|---|
| [app-start.tsx](../../packages/geoview-core/src/core/app-start.tsx) — `ErrorBoundary` fallback | `'1px solid red'` | `border` | The fallback renders outside the theme provider, so its error indication must remain available without theme context. |
| [crosshair-style.ts](../../packages/geoview-core/src/core/components/crosshair/crosshair-style.ts) — `crosshairInfo` | `theme.palette.geoViewColor?.grey.lighten(0.1, 0.8)` | `backgroundColor` | The full-width instruction overlay lets the map show through; an opaque surface would change that overlay treatment. |
| [add-new-layer-style.ts](../../packages/geoview-core/src/core/components/layers/left-panel/add-new-layer/add-new-layer-style.ts) — `dragOverlay` | `theme.palette.geoViewColor?.grey.opacity(0.95)` | `backgroundColor` | This translucent scrim emphasizes the file drop zone while leaving underlying content faintly visible. |
| [lightbox.tsx](../../packages/geoview-core/src/core/components/lightbox/lightbox.tsx) — `styles.container` | `'rgba(0, 0, 0, .9)'` | `backgroundColor` | The lightbox backdrop dims the map and surrounding interface; a surface role would not express the translucent scrim. |
| [map-info-style.ts](../../packages/geoview-core/src/core/components/map-info/map-info-style.ts) — `staticContainer` | `theme.palette.geoViewColor?.grey.lighten(0.8, 0.8)` | `background` | This translucent badge lets the map show through while maintaining the established map-info treatment. |
| [scale-style.ts](../../packages/geoview-core/src/core/components/scale/scale-style.ts) — static scale label and `.hasScaleLine` pseudo-elements | `theme.palette.geoViewColor?.grey.dark[500]` | `color`, `backgroundColor` | The label, baseline, and ticks are paired with the retained invariant map-info badge surface; changing only the foreground would break that pair. |
| [data-skeleton-style.ts](../../packages/geoview-core/src/core/components/data-table/data-skeleton-style.ts) — `skeletonBar` | `theme.palette.grey[400]` | `bgcolor` | This is a neutral loading placeholder, not a surface plane or semantic state. |
| [attribution.tsx](../../packages/geoview-core/src/core/components/attribution/attribution.tsx) — `iconButtonColor` | Dynamic: `geoViewColor.bgColor.dark[650]`; static: `geoViewColor.grey.dark[500]` | `color` | The map-backed icon needs foreground contrast for its interaction context; a text or disabled-action role would misstate its purpose. |
| [slider-style.ts](../../packages/geoview-core/src/ui/slider/slider-style.ts) — `.MuiSlider-rail` | `theme.palette.geoViewColor?.grey.darken(0.9, 0.87)` | `color` | This is the translucent neutral base of an enabled slider's unfilled track, not a separator or disabled control. |
| [measurement-styles.css](../../packages/geoview-drawer/src/measurement-styles.css) — `.drawer-tooltip` and `.drawer-tooltip-measure:before` | `rgba(0, 0, 0, 0.7)`; `white` foreground | `background`, `border-top`, `color` | Static CSS cannot read the owning map theme; theme propagation remains a separate follow-up. |

## Transitions holds

Recorded at closeout 2026-10-29; decisions and occurrence authority:
[Transitions decisions](./THEME_DECISIONS.md#decided-holds) and
[discovery](./THEME_DISCOVERY.md). File links and stable symbol/property
descriptions identify the held occurrences; T-IDs remain stable as code moves.
These nine groups cover **26** held rows. T25 migrated in X-A on 2026-10-29;
H6 keeps T29 only. T45 remains retained under R1,
not H6; its splash fallback question is in [WHATS_LEFT.md](./WHATS_LEFT.md).

| File | Selector / symbol | Current value | CSS property | Why no role fits |
|---|---|---|---|---|
| [lightbox.tsx](../../packages/geoview-core/src/core/components/lightbox/lightbox.tsx), [use-light-box.tsx](../../packages/geoview-core/src/core/components/common/hooks/use-light-box.tsx) | Lightbox fade; `useLightBox` swipe and post-exit focus waits | **H1: T01, T11** — fade 250ms, swipe 500ms; post-exited focus wait 250ms | Animation prop; JS focus wait | Intended coupling is unknown; 250 matching MUI short is not sufficient and 500 has no equal field. Preserve the whole animation prop. **End condition:** image-viewer choreography and the focus wait's role are decided together, with an approved mapping. |
| [panel-style.ts](../../packages/geoview-core/src/ui/panel/panel-style.ts) | Panel animation and animation-delay styles | **H2: T02, T03, T05, T06** — fade 500ms ease-in-out; stagger 300/400ms | `animation`, `animationDelay` | Staged panel choreography is not expressed by one existing MUI role. **End condition:** an explicit choreography decision establishes the fade/stagger relationship and approved theme mapping. |
| [accordion.tsx](../../packages/geoview-core/src/ui/accordion/accordion.tsx) | Accordion loading rotation | **H3: T04** — 1000ms linear infinite rotation | `animation` | A loading cycle is not tooltipDelay; no fitting existing cycle/linear field is established. **End condition:** a loading-motion policy and fitting cycle/easing representation are approved. |
| [resize-footer-panel.tsx](../../packages/geoview-core/src/core/components/footer-bar/hooks/resize-footer-panel.tsx), [guide-search.tsx](../../packages/geoview-core/src/core/components/guide/guide-search.tsx), [footer-bar.tsx](../../packages/geoview-core/src/core/components/footer-bar/footer-bar.tsx), [guide.tsx](../../packages/geoview-core/src/core/components/guide/guide.tsx) | Resize, Guide search/render, footer, and focus-completion waits | **H4: T07, T08, T12, T13, T14** — 100/100/25/300/300ms waits | JS completion/render/focus waits | No fixed-motion mirror is established for these waits; numeric equality is not intent. **End condition:** each wait's completion/render/focus contract is verified and any replacement is explicitly approved without silently changing functional timing. |
| [use-navigate-to-tab.ts](../../packages/geoview-core/src/core/components/common/hooks/use-navigate-to-tab.ts) | `useNavigateToTab` and `TIMEOUT.shortcutToTab` | **H5: T20, T21** — caller delay; missing default gives about 0ms | JS navigation waits | Intended default is unknown; neither commented 350ms nor another value is authorized. **End condition:** the tab-navigation owner decides the intended default and caller-override contract. |
| [tooltip.tsx](../../packages/geoview-core/src/ui/tooltip/tooltip.tsx) | Tooltip `enterNextDelay` | **H6: T29** — 200ms next-tooltip delay | `enterNextDelay` | Interaction delays must not derive from animation durations; equality with shorter was coincidental (R6 reversed 2026-10-29). Preserve literal 200 and trailing caller-prop precedence. T25 migrated separately to `tooltipDelay ?? 1000`; no dedicated next-delay value is approved. **End condition:** cross-theme fallback policy decided. |
| [appbar.tsx](../../packages/geoview-core/src/ui/appbar/appbar.tsx), [button-group.tsx](../../packages/geoview-core/src/ui/button-group/button-group.tsx), [modal.tsx](../../packages/geoview-core/src/ui/modal/modal.tsx), [popper.tsx](../../packages/geoview-core/src/ui/popper/popper.tsx), [snackbar.tsx](../../packages/geoview-core/src/ui/snackbar/snackbar.tsx), [notifications.tsx](../../packages/geoview-core/src/core/components/notifications/notifications.tsx), [useSpringAnimations.ts](../../packages/geoview-core/src/core/utils/useSpringAnimations.ts) | Spring consumers and `useSpringAnimations` definitions | **H7: T33-T41** — six spring consumers, duration 500/50ms and identity JS easing | Spring consumers, duration, easing | Hooks do not read a theme; these durations lack established roles and JS identity easing is not a MUI CSS easing string. **End condition:** per-viewer theme access, consumer/definition coupling and any JS/CSS easing adapter are approved together. |
| [slider-style.ts](../../packages/geoview-core/src/ui/slider/slider-style.ts) | Slider transition and hover/active/focus shadow | **H8: T50** — all-property 300ms overshoot | `transition` | No MUI overshoot field; replacing the curve changes behaviour. Hover/active/focus halo motion is coupled to Shadows SH1. **End condition:** slider interaction motion and its coupled shadows receive an explicit approved treatment; no D6 geometry/colour change is implied. |
| [layer-settings-style.ts](../../packages/geoview-core/src/core/components/layers/right-panel/layer-settings/layer-settings-style.ts) | Layer-settings selectable-card border transition | **H9: T57** — border-color 200ms, implicit ease | `transition` | No alternate border state was established in the inspected consumers; trigger intent is unresolved. **End condition:** the triggering action/state is established and an approved transition mapping is chosen. |

## Shadows holds

Recorded at closeout 2026-10-29; authority:
[Shadows decisions](./THEME_DECISIONS.md#decided-holds-shadows) and
[discovery](./THEME_DISCOVERY.md). These five groups cover **11** held rows.
SH2's occurrences remain independent treatments; shared geometry is not
permission to unify their colours.

| File | Selector / symbol | Current value | CSS property | Why no role fits |
|---|---|---|---|---|
| [slider-style.ts](../../packages/geoview-core/src/ui/slider/slider-style.ts) | Slider thumb and hover shadows | **SH1: S01, S05, S12** — important blue hover ring, overridden white hover declaration, thumb base relief | `boxShadow` | Retain together with Transitions H8/T50; no motion or shadow change is authorized. **End condition:** an explicit slider treatment resolves the H8 motion/shadow coupling while respecting D6. |
| [map-info-style.ts](../../packages/geoview-core/src/core/components/map-info/map-info-style.ts), [containers-style.ts](../../packages/geoview-core/src/core/containers/containers-style.ts), [details-style.ts](../../packages/geoview-core/src/core/components/details/details-style.ts) | Static map-info strip; `.bordered`, `.bordered-primary`, and `rightPanelStatus` | **SH2: S06, S08, S10, S11** — S06 independent `0 0 5px` strip; S08 alpha .5 frame; S10/S11 alpha 1 status/primary frames | `boxShadow` | S06 has no exact MUI alias; preserve its geometry, colour and existing fallback. S08/S10/S11 remain individual holds: unifying the `0 12px 9px -13px` family changes colour across three sources owned by COLOUR_DECISIONS. **End condition:** S06 receives an approved role-preserving mapping; each shared-geometry occurrence is revisited only after the colour owner decides its treatment. Missing-extension fallback work is separately deferred to the Fonts gate. |
| [time-slider-style.ts](../../packages/geoview-time-slider/src/time-slider-style.ts) | Time-slider header shadow | **SH3: S07** — `0px 12px 9px -13px #E0E0E0` | `boxShadow` | Preserve literal colour and geometry independently; no colour decision is reopened by normalization. **End condition:** the colour owner resolves the `#E0E0E0` referral and approves any replacement. |
| [app-bar-style.ts](../../packages/geoview-core/src/core/components/app-bar/app-bar-style.ts), [nav-bar-style.ts](../../packages/geoview-core/src/core/components/nav-bar/nav-bar-style.ts) | AppBar and NavBar focus-visible rules | **SH4: S14, S31** — focus-shadow suppression | `boxShadow: none` | Retain without certifying keyboard-focus safety; NavBar and AppBar targets lacking a visible replacement are an out-of-scope accessibility concern. **End condition:** verify visible keyboard focus at runtime; if absent, scoped repair per D6, outside this normalization. |
| [themeOptionsGenerator.ts](../../packages/geoview-core/src/ui/style/themeOptionsGenerator.ts) | `MuiPaper` root override | **SH5: S09** — Paper `0px 12px 9px -13px`, bg-dark20 alpha .5 | `boxShadow` | DECIDED KEEP named edge separation treatment, including its global Paper reach; retain this occurrence separately under colour ownership. It satisfies the end state and needs no source change. **End condition:** only a new explicit Paper-treatment/colour-owner decision can reopen KEEP; no automatic removal or elevation restoration. |

## Observations

| File | Expression | Observation |
|---|---|---|
| `packages/geoview-core/src/ui/tabs/tabs-style.ts`, `packages/geoview-core/src/ui/style/themeOptionsGenerator.ts` | `action.hover` / `primary.main` / `primary.dark` | Resolved: resting controls show the page surface; unselected hover uses `action.hover` / `text.primary`, selected uses `primary.main` / `primary.contrastText`, and selected-hover uses `primary.dark` with the selected foreground inherited. All four states checked for tabs and dynamic/static AppBar buttons in all four themes; existing primary-coloured resting icons and AppBar foregrounds are unchanged, as is the static AppBar's `primary.light` hover border. |
| [NavBar panel buttons](../../packages/geoview-core/src/core/components/nav-bar/nav-bar-style.ts), [responsive-layout Guide toggle](../../packages/geoview-core/src/core/components/common/responsive-grid-layout-style.ts), [STAC alphabetical-sort toggle](../../packages/geoview-stac-browser/src/stac-browser-style.ts), [shared button variants](../../packages/geoview-core/src/ui/style/themeOptionsGenerator.ts) | `.highlighted.active`, `.active`, `[aria-pressed="true"]`, shared `.highlighted` / `.buttonOutline` / `.buttonFilledOutline` | Follow-up: selected/active controls lack distinct hover feedback, the same defect fixed for tabs and AppBar. Address the in-scope controls in one consistency commit using a combined selected-class hover selector (`&.<selected-class>:hover`) with `primary.dark`; verify inherited foregrounds, since the outline variants currently use `primary.dark` text and cannot inherit it onto the same fill. STAC is excluded pending the other developer's work. Layer-list rows deliberately suppress selected-hover and are not part of this follow-up. |
| `packages/geoview-core/src/core/components/guide/guide-style.ts` | `theme.palette.geoViewColor?.primary.main` / `theme.palette.primary.main` | The migration is correct and an exact alias; the primary role supplies the first heading-level accent. |
| `packages/geoview-core/src/core/components/guide/guide-style.ts` | `theme.palette.geoViewColor?.secondary.main` / `theme.palette.secondary.main` | The migration is correct and an exact alias, but “secondary” here means the second heading level rather than a secondary UI element. Revisit at custom-token review if this pattern recurs. |
| `packages/geoview-core/src/core/containers/containers-style.ts` | `theme.palette.geoViewColor?.secondary.darken(0.5)` / `theme.palette.surface?.high ?? theme.palette.background.paper` | `surface.high` names plane elevation rather than the scrollbar thumb's darker appearance; the role fits because the thumb is the raised chrome plane above its track. |
| `packages/geoview-custom-legend/src/custom-legend-style.ts` | `theme.palette.text.secondary` | The description toggle and description are muted text, but the dark theme currently resolves `text.secondary` to the same white as `text.primary`; this is the documented dark-theme ramp issue. |
| `packages/geoview-core/src/ui/slider/slider-style.ts` | `theme.palette.text.secondary` | `text.secondary` names inactive slider mark labels as secondary text, matching their muted role relative to the active label. |

### Held background / migrated foreground pairing hazard

A held invariant, inverted or translucent background does not make a migrated
foreground safe. When a background is held, the foreground painted on it is held too.
Check the rendered pair together in all four themes, including
inherited colours, SVG fills/strokes, borders, scale marks and focus indicators.
Composite translucent layers against the actual underlay; black/white underlays
give bounds for arbitrary map imagery, not a single opaque background colour.
Use 4.5:1 for normal text and 3:1 for essential non-text graphics; decorative
borders and authored map symbology are not automatically UI contrast failures.
The invariant pairing rule applies to content, not decoration: a frame whose
removal loses no information is exempt from WCAG 1.4.11 and may remain
theme-adaptive on a held surface.
Check git history before classifying a mismatch as a sweep regression: a
colour-preserving alias migration is not a regression, even when the resolved
colour was already failing. Pre-existing failures belong to deferred work,
not this appearance-preserving refactor.

Held static scale pair:

- [Static map-info overlay](../../packages/geoview-core/src/core/components/map-info/map-info-style.ts)
  / [scale labels, baseline and ticks](../../packages/geoview-core/src/core/components/scale/scale-style.ts):
  the foreground is held as `geoViewColor?.grey.dark[500]` for the label,
  current-colour baseline and both ticks: `#4F4F4F` in light/dark/geo.ca,
  `#4B4B4B` in canada.ca. The retained badge is
  `rgba(235,235,235,0.8)` (canada.ca: `234`), giving 4.31-7.12:1
  (canada.ca: 4.55-7.53:1) over black/white map underlays.
  The marginal original 4.31:1 text contrast is pre-existing and deferred,
  outside the scope of this held-expression decision.
  Dynamic scale styles and the already paired attribution icon are unchanged.

The five other attempted pairing fixes were reverted to their post-sweep
expressions after git history established pre-existing failures. See
the **Dark theme ramp direction** deferred item below for the measured
defects and provenance. No new glyph overrides, icon backing, local crosshair
colour, file-drop foreground or loading inverse-content pair remain.

Layer status rows are no longer held: the `MuiListItem` status selectors use
opaque severity tints derived from MUI's palette, with neutral text. In light
themes the tint is `lighten(palette[severity].light, 0.9)`; dark mode uses
`darken(palette[severity].light, 0.6)`. Status labels, the registered live
announcement, and the query-failure icon are tracked separately in
[issue #3813](./WHATS_LEFT.md#created).

Other resolved treatments include the inverse-content AOI strip, shared
theme-owned table-row colours, and the primary tab-indicator fallback.
Map-artwork colours now live in `geoViewColor.mapArtwork`; remaining
artwork/scrim and map-info exceptions are described in the table above.
Skeleton bars remain neutral placeholders.

### Drawer measurement tooltip contrast

[Drawer measurement labels](../../packages/geoview-drawer/src/measurement-styles.css)
use a `rgba(0, 0, 0, 0.7)` backing and white text. The base `.drawer-tooltip` has
`opacity: 0.7`; `.drawer-tooltip-measure` restores full element opacity, giving
approximately 8.5:1 contrast over white map content. Theme integration and
browser-default-font-size scaling remain deferred.

## Deferred cleanup

The remaining optional-token and provider-boundary proposal is tracked under
[Theme architecture in WHATS_LEFT.md](./WHATS_LEFT.md#theme-architecture).
This section links to that single owner instead of repeating it.

**Dark theme ramp direction.** The dark theme's `textColor` root is
`#FFFFFF`. The ramp lightens from the root, and lightening white produces
white at every index, so the dark theme has no muted text colour —
`text.secondary` resolves identically to `text.primary`. Muted text in dark
mode needs to go darker, which the light ramp cannot express from a white
root.

Known held-surface failures retained after the pairing review (ranges composite
translucent surfaces over black/white underlays). These predate the sweep and
are out of scope; colour-preserving alias migrations stay:

- [Fallback/group glyphs](../../packages/geoview-core/src/core/components/common/layer-icon.tsx):
  dark tooltip fallback and inherited group foreground are white on the held
  white canvas (1.00:1); layer-panel fallback inherits pale `primary.main`
  (`#8EC4FA`, 1.84:1). Tooltip `textColor.main` predates the sweep
  (`3cbd1f44ab`, then `c39141b1db`); `83911059a` aliases it to
  `text.primary` without changing the colour. Existing group inheritance and
  primary-coloured enclosing icons also predate the sweep. Removed the new
  black glyph styles, shared SVG override and added single-fallback backing.
- [Annotation glyph](../../packages/geoview-core/src/core/components/common/layer-icon-style.ts):
  retain `geoViewColor?.bgColor.dark[800]`, from `c39141b1db`, on white.
  Dark resolves to `#D8D8D9`, 1.42:1. The foreground was held, not migrated.
  The original path fill rule remains; only the new black substitution was
  reverted. Decorative `iconBox`/`titleIcon` borders intentionally remain
  `primary.main`: light `#0066CC` (5.57:1), dark `#8EC4FA` (1.84:1),
  geo.ca `#515BA5` (6.20:1), canada.ca `#26374A` (12.15:1) on white.
  These frames convey no essential information and have no WCAG 1.4.11
  contrast requirement; they are not content-pairing defects.
- [Crosshair instruction Typography](../../packages/geoview-core/src/core/components/crosshair/crosshair.tsx):
  retain global `text.primary` on `rgba(167,167,167,0.8)` (canada.ca: `160`).
  Dark white text gives 1.97-3.66:1; geo.ca `#393939` gives 3.16-5.86:1.
  The global `textColor.main` override dates to `e9d474d9b1`; `171bc32b8`
  changed it to an equivalent role. Removed the local black Typography style.
- [File-drop heading](../../packages/geoview-core/src/core/components/layers/left-panel/add-new-layer/add-new-layer-style.ts):
  retain `text.primary` on the 95%-opaque grey scrim. Dark white text gives
  2.53-2.95:1, failing even large-text contrast. Geo.ca gives 3.91-4.57:1
  (large-text compliant). The original `textColor.main` and scrim were paired
  in `6807c9bafe`; `83911059a` only changed the foreground alias.
- [Loading cover/spinner](../../packages/geoview-core/src/ui/circular-progress/circular-progress-style.ts):
  retain `geoViewColor?.bgColor.dark[900]` with MUI's default primary stroke.
  Cover/stroke: light `#181818` / `#0066CC` (3.19:1), dark `#EBEBEC` /
  `#8EC4FA` (1.54:1), geo.ca `#181818` / `#515BA5` (2.87:1), canada.ca
  `#181818` / `#26374A` (1.46:1). The cover dates to `81e7c2424c`;
  the default primary stroke was already present before `83911059a`.
  Removed the inverse-content pair and its colour-override composition.
- [Static scale's original low-end contrast](../../packages/geoview-core/src/core/components/scale/scale-style.ts):
  restored `grey.dark[500]` gives 4.31:1 over black map imagery in light,
  dark and geo.ca (canada.ca: 4.55:1). The marginal normal-text failure is
  pre-existing; baseline/ticks exceed 3:1. Only the sweep-induced substitution
  with `text.secondary` was fixed, preserving the original appearance.

`bgColor` already uses the inverse flag in this theme; `textColor` does not.
That may be the oversight, though it needs checking rather than assuming.

The pale dark-theme primary (`#8ec4fa`) also demonstrates that applying
`darken()` is not a reliable way to derive a contrasting foreground: the
darkened value can converge toward the dark surface behind it. Resolve derived
colors against their actual background roles rather than assuming a darkened
primary will retain contrast.

Options, in rough order of preference:

1. Use the inverse flag on the dark theme's `textColor`, matching what
   `bgColor` already does there
2. Change the root to something with headroom in both directions, e.g.
   `#E0E0E0`
3. Set `text.secondary` explicitly per theme rather than deriving it

**Related: `action.*` overlays are weak in the dark theme.** `action.hover`,
`action.selected` and `action.focus` are all derived from `primary` at 8%,
16% and 12% opacity. The dark theme's primary is `#8ec4fa`, so a pale blue
at those opacities barely registers against a dark surface, while a dark
purple at the same opacities reads clearly on near-white.

Concrete example from the tabs/AppBar state-collision fix: in the dark theme,
`rgba(142, 196, 250, 0.08)` over the `#3c3e42` footer/dynamic AppBar surface
composites to approximately `#434951` (1.17:1 against resting). The static
AppBar's `#18181a` backing becomes approximately `#21262c` (1.16:1).
Browser inspection confirms the tint is subtle, although white hover
labels/icons remain legible (9.13:1 and 15.26:1 respectively) and clearly
different from the selected `#8ec4fa` fill with black text/icons.
Selected-hover now darkens that fill to `#719cc8`, retaining black text/icons
at 7.29:1; browser inspection confirms a visible change from selection.
No per-control opacity or colour workaround was applied.

This affects roughly 15 call sites between `action.hover` and
`action.selected`, so it is one decision rather than a per-component fix:
either a different opacity set for the dark theme, or a less pale dark
primary. Belongs in the same PR.

Related: the surface token work resolved part of this by giving the chrome
planes explicit values, but `background.paper` being darker than
`background.default` in the dark theme was never addressed and may be a
second instance of the same cause.

Out of scope for the colour phase. Worth a dedicated PR with the same
contrast-checking method used to find the `text.secondary` WCAG failure —
resolve the values, check them against the surfaces they sit on, and fix
what fails. The dark theme has had little scrutiny since `palette.mode` was
first set correctly, so expect other findings.