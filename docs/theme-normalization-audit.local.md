# Theme normalization audit (local)

Read-only source audit of `src/` in `geoview-core` and the nine plugin packages:
about-panel, aoi-panel, custom-legend, drawer, filter-panel, geochart,
stac-browser, swiper, and time-slider. The test-suite, generated/public bundles,
vendor CSS, theme-definition files, user-supplied layer styles, and nonvisual
map/view padding are excluded. Existing palette-role values, `theme.*`,
`theme.spacing()`, theme breakpoints, and MUI `boxShadow` indices are already
theme-backed and are not normalization candidates.
File locations below are relative to the owning package's `src/` directory,
unless the package path is included in the location.

Counts below are **grouped findings**, not occurrences: identical values with
multiple locations are one finding, with all locations shown. For example, the
26 `boxShadow: 'none'` locations count as one finding. The `!important` entries
are grouped by owning file under the shared finding that CSS priority has no
theme token. A/B/C/D follow the requested definition; locations grouped on a
row share its classification and token rationale.

## Summary

| Category | A | B | C | D |
|---|---:|---:|---:|---:|
| Colour | 0 | 0 | 3 | 7 |
| Spacing (including offsets) | 3 | 1 | 5 | 3 |
| Shape/radius | 0 | 0 | 0 | 1 |
| Typography | 2 | 2 | 1 | 3 |
| z-index | 2 | 0 | 1 | 1 |
| Shadows | 1 | 1 | 2 | 1 |
| Motion | 1 | 2 | 2 | 1 |
| Breakpoints/media queries | 0 | 0 | 1 | 1 |
| `!important` | 0 | 0 | 18 | 0 |

## Colour

| Locations | Current value(s) | Matching token | Class |
|---|---|---|---|
| `core/components/nav-bar/buttons/measurement-label-style.ts:14-15`; `geoview-drawer/src/measurement-styles.css:8,10` | `rgba(0, 0, 0, 0.7)` backing; `#fff` / `white` text | `theme.palette.common.white` matches the white text; no token for the translucent black backing | D — measurement/drawing overlays are OpenLayers or static CSS; theme migration is deferred. Keep the two label implementations synchronized (see below). |
| `core/components/nav-bar/buttons/measurement.tsx:40,43,62,71`; `core/controllers/drawer-controller.ts:1193`; `geo/interaction/transform/transform-base.ts:36,39,46,57,60,67,79,82,94,97,106,107,114,115,121,129,138,139,1080,1099,1100,1110,1813` | Measure: `#ff0000`, `rgba(255, 0, 0, 0.2)`, `#fff`, `rgba(0, 0, 0, 0.7)`; Drawer marker: `rgba(255, 165, 0, 0.4)`; transform colors include `rgba(255,255,255,0.5)`, `#333`, `rgba(100,100,100,0.95/0.5)`, `rgba(244,67,54,0.95)`, `#fff`, `rgba(160,160,160,0.8)`, `rgba(0,255,255,0.7)`, and `rgba(255,235,59,0.3/0.5/0.8/1)` | `common.white` is the same value for white; no exact semantic token for the other map-overlay colors | D — OpenLayers measurement/drawing overlays and map-overlay legibility colors. |
| `geo/map/feature-highlight.ts:45,48,51,93,94,98,103,108,113`; `geo/layer/geometry/geometry.ts:141,214,291`; `geo/map/point-markers.ts:63` | `[0,230,242,0.3]`, `aqua`, `black`, `white`, `red`, `green`; fallback `blue`/`green` | `common.black` and `common.white` match those neutral values; no exact theme token for the remaining map colors | D — map artwork/OpenLayers styles, not application UI palette. |
| `geo/utils/renderer/wfs-renderer.ts:719,736,865,878,922,1324,1327`; `geo/utils/renderer/esri-renderer.ts:314`; `geo/utils/renderer/geoview-renderer.ts:727,1155,1179,1244,1488,1512,1541,1955,1957,1968,1975,1976,1977`; `geo/utils/utilities.ts:1615,1619,1624,1627` | `#000000`, `#000`, `transparent`, `orange`, `blue`, plus `fillStyle: 'solid'` and computed `getDefaultColor(...)` values | `common.black` matches `#000`/`#000000`; no exact token for other values | D — OpenLayers/service/map rendering; preserve source/user symbology behavior. `fillStyle` hatch/pattern names are not colours. |
| `core/components/export/canvas-layout.tsx:177`; `core/components/export/utilities.ts:293,593,594,836,840,847,948`; `core/components/export/layout-styles.ts:257,420` | White/black/grey image, canvas, and export backings (`#ffffff`, `#000`, `white`, `#ccc`, `#666`) | `common.white`/`common.black` match white/black; no exact GeoView token for `#ccc`/`#666` | D — neutral map artwork/image backing and export canvas. |
| `core/components/lightbox/lightbox.tsx:224` | `rgba(0, 0, 0, .9)` backdrop | No exact token | D — fixed translucent lightbox scrim. |
| `ui/svg/svg-icon/index.tsx:17,19,22,27,45,46,47,66`; `core/components/crosshair/crosshair-icon.tsx:23`; `core/components/north-arrow/north-arrow-icon.tsx:48,52,66,83` | Fixed brand SVG fills (`#005ea0`, `#52c62a`), `currentColor`, `none`, and artwork colors | `common.black`/`common.white` match black/white artwork only | D — Geo.ca/logo/map artwork colors are fixed artwork; `currentColor`/`none` are SVG drawing semantics. |
| `ui/modal/modal-style.ts:17`; `core/components/legend/legend-styles.ts:117,169,181`; `core/components/details/details-style.ts:133`; `core/components/layers/left-panel/left-panel-styles.ts:43,46,86`; `core/components/layers/right-panel/layer-opacity-control/layer-opacity-control-styles.ts:18`; `core/components/nav-bar/nav-bar-style.ts:41,117`; `core/components/app-bar/app-bar-style.ts:50,68,90`; `geoview-about-panel/src/about-panel-style.ts:50`; `geoview-custom-legend/src/custom-legend-style.ts:37,174`; `geoview-stac-browser/src/stac-browser-style.ts:328`; `ui/switch/switch-style.ts:30` | `transparent` | No exact palette token | C — no new colour token warranted; CSS transparent/reset behavior. |
| `core/components/app-bar/app-bar-style.ts:24` | `unset` | No exact palette token | C — preserve CSS reset behavior; no new token warranted. |
| `ui/switch/switch-style.ts:39`; `core/components/geolocator/geolocator-style.ts:132`; `core/components/geolocator/geolocator-result.tsx:194`; `core/components/guide/guide-search.tsx:638`; `core/components/nav-bar/nav-bar-panel-button.tsx:281`; `core/components/common/layer-list-style.ts:55,58,74`; `core/components/layers/right-panel/layer-details.tsx:593,618`; `core/components/data-table/data-table-modal.tsx:212`; `geoview-aoi-panel/src/area-of-interest-style.ts:25`; `geoview-stac-browser/src/stac-browser-style.ts:298` | `inherit` background/color/font values | No exact palette token | C — CSS inheritance semantics; no token warranted. |

## Spacing (including offsets)

| Locations | Current value(s) | Matching token | Class |
|---|---|---|---|
| `ui/tabs/tabs-style.ts:89` | `marginLeft: '47px'` | Nearest grid value is `theme.spacing(6)` = 48px, not equal | B — 1px visible change; decide whether to retain or snap per the 8px-grid guidance before changing. |
| `core/components/common/responsive-grid-layout-style.ts:54-55,60`; `core/components/nav-bar/nav-bar-style.ts:26-27`; `core/components/common/layer-list-style.ts:140-141,174`; `core/components/map/map-style.ts:43-44,61-62`; `core/components/geolocator/geolocator-style.ts:15-17`; `core/components/app-bar/app-bar-style.ts:106-107`; `core/components/map-info/map-info-style.ts:18`; `core/components/notifications/notifications-style.ts:85`; `core/components/lightbox/lightbox-style.ts:39,42`; `core/components/footer-bar/hooks/resize-footer-panel-style.ts:47`; `geoview-swiper/src/swiper-style.ts:73`; `ui/slider/slider-style.ts:62`; `core/components/map/map.tsx:221`; `ui/snackbar/snackbar.tsx:71`; `core/components/common/responsive-grid.tsx:25` | `top/right/left/bottom` offsets and padding on the 2px grid, including 4px, 6px, 8px, 10px, 12px, 16px, 20px, 24px, 30px, 32px, 40px, 48px, 56px, 100px | Exact values map to `theme.spacing(n)` in quarter-step increments | A — exact-value tokens exist; reuse only where doing so does not hide the fixed-position intent. |
| `core/components/notifications/notifications-style.ts:84`; `core/components/hover-tooltip/hover-tooltip-styles.ts:26-27`; `core/components/common/layer-icon-style.ts:25-26`; `core/components/export/layout-styles.ts:81`; `core/components/footer-bar/hooks/resize-footer-panel-style.ts:41`; `geoview-swiper/src/swiper-style.ts:47`; `ui/slider/slider-style.ts:56` | Off-grid offsets: 1px, 3px, -3px, -5px, -25px, 33px, and `calc(100% - 6px)` | Nearest grid values differ; no exact standard spacing token for the full positions/calculation | C — fixed geometry; no new token warranted. |
| `core/components/legend/legend-styles.ts:60,162-163`; `core/components/footer-bar/hooks/resize-footer-panel-style.ts:43,46`; `core/components/common/drawing-hint-style.ts:14`; `core/components/north-arrow/north-arrow-style.ts:47`; `core/components/common/layer-list-style.ts:175`; `geoview-swiper/src/swiper-style.ts:46,72`; `geoview-drawer/src/measurement-styles.css:34`; `core/components/nav-bar/nav-bar-style.ts:29,101`; `core/components/map/map-style.ts:41-42,59-60,80-81`; `core/components/common/responsive-grid-layout-style.ts:10-11`; `core/components/layers/right-panel/layer-opacity-control/layer-opacity-control-styles.ts:16`; `core/components/details/details-style.ts:130`; `core/components/map-info/map-info-style.ts:46-47`; `core/components/app-bar/app-bar-style.ts:112`; `core/components/notifications/notifications-style.ts:128`; `geoview-stac-browser/src/stac-browser-style.ts:143,149,256` | Percentages (`15%`, `50%`, `98%`), `auto`, `unset`, and `initial` | No exact spacing token | C — CSS layout/alignment semantics and percentage geometry; no token warranted. |
| `core/components/crosshair/crosshair-style.ts:13-16,25-27`; `core/components/scale/scale-style.ts:17-18,106,110`; `core/components/layers/delete-undo-button-style.ts:19-22`; `core/components/layers/left-panel/add-new-layer/add-new-layer-style.ts:43-46`; `core/components/overview-map/overview-map-toggle-styles.ts:16-17`; `core/components/map/map-style.ts:78-81,99-100`; `core/containers/containers-style.ts:79-90,116,140`; `core/containers/shell.tsx:605,638,703`; `core/components/app-bar/app-bar-style.ts:21-22,105`; `core/components/mouse-position/mouse-position-style.ts:69-70`; `core/components/hover-tooltip/hover-tooltip.tsx:86`; `core/components/guide/guide.tsx:248`; `geoview-aoi-panel/src/area-of-interest-style.ts:47-48`; `geoview-stac-browser/src/stac-browser-style.ts:89`; `ui/circular-progress/circular-progress-style.ts:16-19`; `geoview-swiper/src/swiper-style.ts:39,65`; `core/components/legend/legend-styles.ts:60,161` | Zero-valued absolute edges/insets (`top/right/bottom/left/inset: 0`) | `theme.spacing(0)` renders the same zero | A — exact-value token is available; mostly full-bleed/anchoring geometry, so normalization is optional and should not obscure the layout intent. |
| `core/components/nav-bar/buttons/measurement-label-style.ts:102-105`; `geoview-drawer/src/measurement-styles.css:11,32-34`; `core/components/nav-bar/buttons/measurement.tsx:64-71`; `core/controllers/drawer-controller.ts:2132` | Measurement padding 8px/4px, calculated canvas anchors, CSS pointer border 6px and `margin-left: -7px`, OL offset `[0,-15]` | `theme.spacing(1)`, `theme.spacing(0.5)`, `theme.spacing(0.75)` match 8/4/6px; no exact grid token for -7px or -15px; radius uses `GEOVIEW_SHAPE.borderRadiusSm` | D — measurement/drawing overlay exception; keep label dimensions and pointer behavior synchronized, and retain tool-specific anchor/offset behavior. |
| `geoview-drawer/src/buttons/style.tsx:321,335`; `core/geo/interaction/transform/transform-base.ts:1816`; `core/components/export/utilities.ts:1099-1100,1175,1191`; `core/components/export/layout-styles.ts:12,59,64,76,81,86-87,91,101-102,110-111,118-119,135,140-142,149,160-163,169-171,177,212,265,343-344,354,374,380,398-399,455`; `core/components/export/utilities.ts:464,479` | `cssText` padding (`0 0 8px 8px`, `4px`), text-editor padding 4px; export/PDF spacing (36, 10, 5, 3, 2, 0, `auto`, and calculated indentation); export gap 10px | Exact grid equivalents exist for some pixel values, but PDF/export and editor output geometry is not viewer UI spacing | D — `cssText` / export-canvas layout / drawing-text-editor geometry; do not normalize these as viewer spacing without separate visual review. |
| `ui/style/style.css:30-35` | Visually-hidden `padding: 0`, `margin: -1px` and clipping/position rules | `theme.spacing(0)` matches zero; no token for the WCAG clipping offset | D — preserve the documented visually-hidden/WCAG pattern. |
| `core/containers/containers-style.ts:131`; `geo/utils/renderer/wfs-renderer.ts:1277`; `core/components/scale/scale-style.ts:99` | `left: -1000px` / `-9999px`, `bottom: -1px` | No exact token for offscreen offsets | C — local offscreen/third-party positioning. |
| `core/app-start.tsx:65`; `core/components/overview-map/overview-map-toggle.tsx:64`; `core/components/common/responsive-grid.tsx:25`; `core/components/export/utilities.ts:1191` | `padding: 10px`, `margin: 0`, `0 6px`, `margin-right: 4px` | 10px = `theme.spacing(1.25)`; 0 = `theme.spacing(0)`; 4px = `theme.spacing(0.5)` | A — exact-value spacing tokens exist. |
| `core/components/layers/right-panel/layer-opacity-control/layer-opacity-control-styles.ts:16`; `core/components/details/details-style.ts:130`; `core/components/map-info/map-info-style.ts:46-47`; `core/components/notifications/notifications-style.ts:128`; `geoview-stac-browser/src/stac-browser-style.ts:143,149,256` | `marginLeft`/`marginRight`/`marginTop: 'auto'` | No spacing token | C — alignment behavior, not theme spacing. |

**Excluded from spacing counts:** Popper `preventOverflow` padding, map-view
padding arrays, the overlap-test padding in `ui/slider/slider.tsx`, and the
scroll-into-view gap in `core/utils/dom-helper.ts` are API/viewport geometry,
not component CSS declarations. The
`theme.spacing(...)` declarations (including those followed by `!important`)
already use the theme.

## Shape/radius

| Locations | Current value | Matching token | Class |
|---|---|---|---|
| `geoview-drawer/src/measurement-styles.css:9` | `border-radius: 4px` | `GEOVIEW_SHAPE.borderRadiusSm` = 4px | D — plain CSS cannot read the theme; the required `/* = borderRadiusSm */` comment is present. The canvas label receives this radius from the caller's theme. |

## Typography

| Locations | Current value | Matching token | Class |
|---|---|---|---|
| `ui/panel/panel-style.ts:69` | `lineHeight: 1.25` | `theme.typography.subtitle1.lineHeight` / `subtitle2.lineHeight` = 1.25 | A |
| `core/components/mouse-position/mouse-position-style.ts:23`; `core/components/common/layer-list-style.ts:86` | `lineHeight: 1.5` | `theme.typography.body1.lineHeight` = 1.5 | A |
| `geoview-about-panel/src/about-panel-style.ts:42` | `fontFamily: 'monospace'` | `theme.typography.fontFamily` exists, but is a different font stack | B — visible typography change; decide whether monospace is intentional for the displayed content. |
| `core/components/details/details-style.ts:96`; `core/components/notifications/notifications-style.ts:138` | `lineHeight: '19px'`, `'20px'` | Theme variants have line-height tokens, but neither literal is an exact token | B — replacing with a variant/line-height token changes text metrics. |
| `geoview-aoi-panel/src/area-of-interest-style.ts:24`; `geoview-stac-browser/src/stac-browser-style.ts:40,297` | `font: 'inherit'` | No separate theme token; inherits the parent typography | C — intentional inheritance; no token warranted. |
| `core/components/nav-bar/buttons/measurement-label-style.ts:11,13,14-15`; `geoview-drawer/src/measurement-styles.css:8,10,14-16,23`; `core/components/nav-bar/buttons/measurement.tsx:65-71` | `bold 14px/1.5 sans-serif`, 21px line height, bold 13px segment labels, white text and 70%-black halo | `theme.typography.fontWeightBold` equals bold/700; other metrics/colors are fixed overlay values | D — measurement/drawing text exception; migration is explicitly deferred. Keep canvas and Drawer labels synchronized. |
| `geo/interaction/transform/transform-base.ts:48,69,2011`; `geo/utils/renderer/geoview-text-renderer.ts:108-109`; `geo/style/drawer-text.ts:68` | Canvas/OL `bold 20px sans-serif`, `bold 14px sans-serif`, renderer 10px/sans-serif, dynamic font weight and sans-serif fallback | No exact UI typography token; map text may be layer/config-driven | D — map/drawing canvas typography, not ordinary viewer UI typography. |
| `core/components/export/layout-styles.ts:11,59,61-62,89,108-109,132,138-139,152,159,166,174,180`; `core/components/export/utilities.ts:846,868` | Helvetica; 16/10/9/8/7px export text; bold; computed 1.4 line height | No exact UI token; export output uses fixed document/canvas metrics | D — documented PDF/canvas layout typography exception. |

MUI component props such as `fontSize="small"`/`"large"` and palette roles such
as `color="primary"` are theme/component tokens and are not listed as raw
typography/colour literals.

## z-index

| Locations | Current value | Matching token | Class |
|---|---|---|---|
| `core/components/geolocator/geolocator-style.ts:23,44,81` | `1100` | `theme.zIndex.appBar` = 1100 | A |
| `core/components/common/responsive-grid-layout-style.ts:56`; `geo/interaction/transform/transform-base.ts:311` | `1000` | `theme.zIndex.mobileStepper` = 1000 | A |
| `core/components/common/responsive-grid-layout-style.ts:8-11`; `core/components/map/map-style.ts:76,98`; `core/components/overview-map/overview-map-toggle-styles.ts:14,25`; `core/components/nav-bar/nav-bar-style.ts:33`; `core/components/hover-tooltip/hover-tooltip-styles.ts:28`; `geoview-swiper/src/swiper-style.ts:28,45,71`; `geoview-stac-browser/src/stac-browser-style.ts:91`; `ui/button-drop-down/button-drop-down.tsx:23`; `ui/popper/popper.tsx:171`; `ui/circular-progress/circular-progress-style.ts:20`; `core/components/layers/left-panel/add-new-layer/add-new-layer-style.ts:47`; `core/containers/containers-style.ts:84,116`; `geo/utils/renderer/esri-renderer.ts:423,556` | `unset`, `0`, `1`, `2`, `100`, `150`, `151`, `200`, `250`, `2000`, `9999`, `10000` | No exact theme z-index token for these values (theme has named standard layers) | C — local stacking/overlay geometry. Prefer `theme.zIndex.<name>` when the semantic layer matches; do not add global tokens for local ordering without a cross-component need. |
| `core/components/nav-bar/buttons/measurement-label-style.ts:127,130` | OpenLayers label layer z-indices `1`, `2` | No matching global layer token | D — measurement overlay draw order is tool-specific. |

## Shadows

| Locations | Current value | Matching token | Class |
|---|---|---|---|
| `ui/switch/switch-style.ts:31,36`; `core/components/guide/guide-style.ts:168,174`; `core/components/scale/scale-style.ts:52,62`; `core/components/layers/right-panel/layer-settings/layer-settings-style.ts:124`; `core/components/nav-bar/nav-bar-style.ts:118`; `core/components/details/details-style.ts:160`; `core/components/app-bar/app-bar-style.ts:91`; `core/components/mouse-position/mouse-position-style.ts:28`; `core/components/common/layer-list-style.ts:62`; `core/components/common/responsive-grid-layout-style.ts:43,98,140`; `core/components/map-info/map-info-rotation-button-style.ts:30`; `core/components/data-table/data-table-style.ts:100,120,140,179,192,247,282`; `core/containers/containers-style.ts:27`; `geoview-drawer/src/buttons/style.tsx:64`; `geoview-stac-browser/src/stac-browser-style.ts:127` | `boxShadow: 'none'` | `theme.shadows[0]` = `none` | A — exact value. Where used to suppress a focus halo, the direct `'none'` override is explicitly permitted. |
| `ui/slider/slider-style.ts:44` | `rgba(1, 0, 155, 0.7) 0 0 0 3px !important` | `theme.focusVisible`/`getFocusIndicatorStyles()` exists but uses the shared focus indicator, not this hover shadow | B — currently hover-only; replacing it changes the effect/color. Review against focus/hover intent before migration. |
| `ui/slider/slider-style.ts:24,27` | `0 2px 12px 0 rgba(0,0,0,0.4)`; white 16% 8px hover halo | No exact `theme.shadows[n]` value | C — local slider thumb/hover effects; no shared token warranted unless reused. |
| `geoview-time-slider/src/time-slider-style.ts:32` | `0 12px 9px -13px #E0E0E0` | No exact `theme.shadows[n]` value | C — local track effect; no shared token warranted unless reused. |
| `core/components/map/map-style.ts:66,71` | `0 1px 5px` plus `getMapArtwork(theme).overview.shadow` | Theme supplies the shadow colour, not a matching shadow preset | D — overview-map artwork/legibility treatment. |

Numeric `boxShadow: 1`/`2` entries are MUI `sx` shadow indices and already
resolve through `theme.shadows`; they are not non-theme values.

## Motion

| Locations | Current value | Matching token | Class |
|---|---|---|---|
| `core/components/layers/right-panel/layer-settings/layer-settings-style.ts:33` | `border-color 0.2s` | `theme.transitions.duration.shorter` = 200ms | A — duration matches; CSS default easing remains in effect. |
| `ui/slider/slider-style.ts:22` | `0.3s cubic-bezier(.47,1.64,.41,.8)` | `theme.transitions.duration.standard` = 300ms, but easing differs | B — same duration, different easing/visible spring behavior. |
| `core/components/map/map-style.ts:56` | `300ms linear` | `theme.transitions.duration.standard` = 300ms; no matching `linear` easing token | B — changing the full transition affects motion. |
| `ui/panel/panel-style.ts:73,113`; `ui/accordion/accordion.tsx:50`; `core/components/click-marker/click-marker.tsx:68` | `fadein 500ms ease-in-out`; `rotate 1s infinite linear`; `opacity 1s ease-in` | Theme has other durations/easings, but not these complete animation definitions | C — animation-specific timing; no global token warranted without reuse. |
| `ui/panel/panel-style.ts:33,53`; `core/components/notifications/notifications-style.ts:36` | `transition: 'none'` / `animation: 'none'` in reduced-motion styles | No token needed to express disabled motion | D — preserve reduced-motion behavior. |
| `core/components/layers/delete-undo-button-style.ts:15`; `core/containers/use-effect-host-resize-sync.ts:36` | `transition: 'none'` | No token needed to express disabled motion | C — local transition suppression for interaction/layout synchronization; no shared token warranted. |

## Breakpoints/media queries

| Locations | Current value | Matching token | Class |
|---|---|---|---|
| `core/components/nav-bar/nav-bar-style.ts:21`; constants in `core/utils/constant.ts:92,101`; matching layout check in `core/stores/states/map-state.ts:908` | Container query threshold `min-width: 700px` and `min-height: 361px` | No MUI breakpoint token; these are container dimensions | C — custom container threshold is intentionally distinct from viewport breakpoints; keep query and state predicate synchronized. |
| `ui/panel/panel-style.ts:32,52`; `core/components/notifications/notifications-style.ts:35` | `@media (prefers-reduced-motion: reduce)` | No breakpoint token; user preference media feature | D — accessibility/reduced-motion behavior; preserve. |

Theme-derived `theme.breakpoints.up/down(...)` queries are excluded.

## `!important`

No theme token represents CSS priority. The entries below are therefore C
unless a later code-specific review establishes a documented exception. The
class applies to the `!important` declaration itself, even where the value
before it comes from the theme.

| Locations and current value | Matching token | Class |
|---|---|---|
| `geoview-swiper/src/swiper-style.ts:31,39,65` — spacing/theme spacing and zero-position overrides | None for priority | C |
| `geoview-custom-legend/src/custom-legend-style.ts:179,195,197` — `border: none`, theme spacing margin | None for priority | C |
| `geoview-core/src/ui/style/style.css:7,27-35` — shell/visually-hidden layout, clipping and WCAG offsets | None for priority | C — keep the visually-hidden pattern intact; no priority token warranted. |
| `geoview-core/src/ui/style/themeOptionsGenerator.ts:573` — transparent background override | None for priority | C |
| `geoview-core/src/ui/tabs/tabs-style.ts:48,96` — theme-spacing padding overrides | None for priority | C |
| `geoview-core/src/ui/circular-progress/circular-progress-style.ts:26-27` — 100px dimensions | None for priority | C |
| `geoview-core/src/ui/slider/slider-style.ts:44,84` — hover shadow / hidden mark label | None for priority | C |
| `geoview-core/src/ui/snackbar/snackbar.tsx:71` — `bottom: 40px` | None for priority | C |
| `geoview-core/src/ui/divider/divider-style.ts:14` — `width: 1px` | None for priority | C |
| `geoview-core/src/core/components/data-table/data-table-style.ts:110,166` — alignment and theme palette colour | None for priority | C |
| `geoview-core/src/core/components/mouse-position/mouse-position-style.ts:21` — inherited height | None for priority | C |
| `geoview-core/src/core/components/legend/legend-styles.ts:59,62,125,131,177` — layout, theme marker colours, and border reset | None for priority | C |
| `geoview-core/src/core/components/map/map-style.ts:24,27,51,80-81` — viewport layout, theme white, and position reset | None for priority | C |
| `geoview-core/src/core/components/export/export-modal-style.ts:42`; `geoview-core/src/core/components/geolocator/geolocator-style.ts:142` — border resets | None for priority | C |
| `geoview-core/src/core/components/crosshair/crosshair-style.ts:20` — pointer-events override | None for priority | C |
| `geoview-core/src/core/components/scale/scale-style.ts:91-92` — theme grey and 2px scale tick | None for priority | C |
| `geoview-core/src/core/components/app-bar/app-bar-style.ts:28` — unset border | None for priority | C |
| `geoview-core/src/core/components/common/layer-list-style.ts:130-134`; `geoview-core/src/core/components/common/layer-icon-style.ts:56,63` — layout/image height overrides | None for priority | C |

## Values that must stay synchronized

1. **Measure total label:** `measurement-label-style.ts` and
   `geoview-drawer/src/measurement-styles.css` share the bold 14px sans-serif
   face, 1.5 line-height (21px canvas equivalent), white text, 70%-black
   backing, 8px horizontal/4px vertical padding, 4px radius, and 6px pointer.
   The CSS pointer's `margin-left: -7px` corresponds to canvas
   `pointerOffsetX: -1` plus its 6px half-width; do not collapse or independently
   adjust it. Anchor/offsets remain tool-specific.
2. **Overview-map availability:** `OVERVIEW_MAP_MIN_CONTAINER_WIDTH` /
   `HEIGHT` are used by both the CSS container query and `map-state.ts` size
   predicate. Keep 700px and 361px synchronized.
3. **Drawer measurement styles:** the static CSS measurement tooltip and the
   dynamic Drawer overlay share the measurement formatting path; the CSS class
   and `drawer-controller.ts` positioning/overlay behavior are not the same as
   the Measure canvas label and should not be merged casually.

## Proposed normalization order (lowest risk first)

1. **Exact theme matches (A):** replace only exact, behavior-preserving values;
   begin with line-height, exact z-index matches, `boxShadow: 'none'`, and
   zero-valued spacing/offsets where the style API supports the token.
2. **`!important` and semantic CSS values (C):** review necessity per selector;
   remove only where a targeted cascade check proves it is unnecessary.
3. **Fixed geometry (C):** leave percentages, `auto`, anchoring, map overlays,
   container thresholds, and local stack order fixed unless reuse establishes
   a real shared design token.
4. **Documented exceptions (D):** preserve map artwork, measurement/drawing
   overlays, export layouts, WCAG visually-hidden styles, and reduced-motion
   behavior; handle them only under their owning exception's rules.
5. **Different-value decisions (B):** defer until product/design review;
   this includes the 47px alignment, monospace font choice, nonmatching line
   heights, and custom slider motion/shadow effects.
