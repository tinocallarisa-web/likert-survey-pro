# Certification Notes — Likert Survey Pro v1.1.1.0

**Visual GUID:** `likertSurveyProTCViz976FC0D15EE24876A338A1A985F3B2BC`
**Plan ID:** `likert-survey-pro-tcviz` (Service ID `tino_callarisa.likert-survey-pro.likert-survey-pro-tcviz`)
**Publisher:** TCViz (support@tcviz.com)
**Version:** 1.1.1.0 — fixes (published version: 1.1.0.0)
**Plans accepted:** `likert-survey-pro-tcviz` and the private plan `partner` (matched with `matchesPlan()`, Active or Warning)

## What is new in 1.1.1.0

- **Fetch More Data**: measures are read from `categorical.values[i].values`, so every appended
  segment counts (`values.grouped()` only returned part of them). `fetchMoreData(true)` is now
  requested in Desktop too, up to 20 more segments of 1,000 rows.
- **Selection**: up to 1,000 selection ids are sent to `selectionManager.select`; a larger
  selection is painted only inside the visual, with a visible note.
- **Text**: sizes in points, converted to px when drawing; in a small visual the whole chart is
  scaled together with CSS `zoom` (minimum 40 %, limited by the minimum text size if the user sets it).
- Font property (`formatting.fontFamily`) on labels, boxes, valueAxis, categoryAxis, legend,
  smallMultiples and the block score. New bold toggles (NPS, axis titles, block names) and block
  score text and circle border properties.
- Numbers and percentages use the host culture.
- No change in roles, licensing, plans or privileges.

## What was new in 1.1.0.0

Rendering events stay 1:1 (the fix of the 1.0.0.1 resubmission is kept): every host
`update()` emits one `renderingStarted` and one `renderingFinished`/`renderingFailed`. The
repaint after the licence resolves, the setup guide's step buttons and the `fetchMoreData`
request path never call `update()`; when the visual asks for the next segment it closes the
current pair and returns. Verified in the simulator and with `node build-test.js --free --events`.

- **Row height**: Automatic (rows share the height, bars up to 64 px) or Fixed; scroll or a
  visible note when rows do not fit, never a silent cut.
- **Drilldown** on `question` (`drilldown.roles: ["question"]`, no `max` on the role). With two
  levels in the data view the first is the block and the second the question, as in 1.0.0.1.
- **Small multiples** (Pro) on the new `panel` role.
- **Value axis, axis titles and gridlines.**
- **Accessibility** card (`objects.accessibility`): high contrast auto/on, focus colour and
  width, minimum text size, patterns on the scale points.
- **On-object formatting**: `supportsOnObjectFormatting`, `enablePointerEventsFormatMode`,
  `visualOnObjectFormatting` with sub-selection styles and shortcuts. In format mode a click
  never selects data.
- **Bookmarks**: `registerOnSelectCallback` only repaints the restored selection; it never
  calls `persistProperties`.
- **Dynamic format strings**: `general.formatString` declared; read per value from
  `values[i].objects[r].general.formatString`, falling back to the column format.
- **Fetch More Data**: categorical `window` of 1,000 rows, `fetchMoreData(true)` up to 20 more
  segments; a note and `displayWarningIcon` when rows are left out.
- **Setup guide** (edit mode only, `persistProperties` only on button clicks), start screen
  with links opened by `host.launchUrl` on click, Report theme and six collection styles (Pro).
- **12 languages**: every role, card, property and enumeration item has a `displayNameKey`;
  the visual's own texts travel in the bundle (`src/strings.ts`).
- `allowInteractions` read from `host.hostCapabilities`.
- Fixed: *Leave out of the bar* did not remove the neutral point in 1.0.0.1.

**Submission date:** (fill on submission)

---
## Please read first — Pro preview

Without a licence, **in edit mode only**, Pro options render *working* under a "Pro preview"
watermark, with a banner naming the feature. Small multiples show the first 4 panels and a
note with the total. This is intentional, not missing gating.

In reading view, before the licence has resolved, and wherever licences cannot be read
(Publish to Web, embedding, export), the **free** result is drawn with no watermark; a
small note under the chart lists the Pro options not applied. A published report therefore never uses an unpaid Pro feature.

The gate is the view mode reported by the host (`options.viewMode !== 0`), **not** Desktop
against Service. Both hosts behave identically: edit shows the preview, reading does not.

---

## Source Code

**Certification branch:** `certification`
GitHub: https://github.com/tinocallarisa-web/likert-survey-pro/tree/certification

The `certification` branch contains the exact source used to build the submitted `.pbiviz`.
`node_modules/`, `dist/` and `.tmp/` are in `.gitignore` and are not tracked.

---

## Required URLs

| Resource | URL |
|---|---|
| Support | https://tinocallarisa-web.github.io/likert-survey-pro/support.html |
| Privacy Policy | https://tinocallarisa-web.github.io/likert-survey-pro/privacy.html |
| Terms of Service | https://tinocallarisa-web.github.io/likert-survey-pro/terms.html |
| GitHub repo | https://github.com/tinocallarisa-web/likert-survey-pro |
| Demo video | https://www.youtube.com/watch?v=SzSs3gFReaY |

---

## Capabilities Flags

All five required flags are present in `capabilities.json`, plus the 1.1 additions:

```json
"supportsHighlight": true,
"supportsSynchronizingFilterState": true,
"supportsLandingPage": true,
"supportsEmptyDataView": true,
"supportsKeyboardFocus": true,
"supportsMultiVisualSelection": true,
"supportsOnObjectFormatting": true,
"enablePointerEventsFormatMode": true,
"drilldown": { "roles": ["question"] },
"privileges": []
```

`"tooltips": { "supportedTypes": { "default": true, "canvas": true }, "roles": ["tooltips"] }`
and `"sorting": { "default": {} }` are also declared.

---

## Data Roles

| Role | Kind | Required | Description |
|---|---|---|---|
| `question` | Grouping | Yes | Question text. One diverging bar per value. A hierarchy here drills down. |
| `response` | Grouping | Yes | Scale point. |
| `value` | Measure | Yes | Count of answers, or any measure distributed across the scale. |
| `order` | Measure | No | Numeric rank per scale point, 1 = leftmost. Fixes the order of the scale and feeds the mean. |
| `group` | Grouping | No | Block the question belongs to. Pro. |
| `panel` | Grouping | No | Small multiples: one chart per value. Pro. Without Pro the panels are added together. |
| `tooltips` | Measure | No | Extra measures shown in the tooltip. |

**Data view mapping.** Categorical. `categories` selects `group`, `question` and `panel`
(`dataReductionAlgorithm.window.count: 1000`, extended with `fetchMoreData` in Desktop and in the service, up to 21,000 rows);
`values.group.by` is `response` (`top.count: 30`), binding `value`, `order` and `tooltips`.
Conditions cap `group`, `panel`, `response`, `value` and `order` at one field; `question` has
no cap so a hierarchy can drill down.

The 30-point cap on the scale applies to both tiers and is a rendering limit, not a licence
gate: a Likert scale with more than 30 points is not a Likert scale.

---

## License Validation

- Validated through the official `IVisualLicenseManager`
  (`options.host.licenseManager`). No other mechanism, and no licence key field.
- `getAvailableServicePlans()` is called **once**, deferred after the first render.
  Resolution is non-blocking: the visual renders the free result immediately while the check
  completes. There is no spinner and no blocked state.
- Pro is granted when the plan's state is `Active` (1) or `Warning` (2, the payment grace
  period) **and** its identifier matches the plan. The one-month free trial configured on
  the Partner Center plan resolves as `Active`, so a trial user gets the full Pro
  experience through the same code path, with no separate branch. The match is done by
  `matchesPlan()` in `src/settings.ts`:

  ```ts
  export function matchesPlan(spIdentifier: unknown, planId: string): boolean {
      const sp = String(spIdentifier ?? "");
      return sp === planId || sp.endsWith("." + planId);
  }
  ```

  `getAvailableServicePlans()` returns the **full Service ID**
  (`publisher.offer.plan`), not the short Plan ID. Comparing with `===` against the short
  form never matches and leaves a paying customer on the free tier, so both forms are
  accepted.
- `isLicenseUnsupportedEnv` and `isLicenseInfoAvailable` are honoured: where the licence
  cannot be read, the free experience renders and **no purchase prompt is shown**.
- **No licensing UI of its own.** When a free user turns on a Pro option, the visual calls
  Power BI's `notifyFeatureBlocked` with the feature name and then `notifyLicenseRequired`,
  which carry the purchase path, and calls `clearLicenseNotification` when the licence
  resolves to Pro. Both calls are wrapped so a host that does not implement them cannot
  break rendering.

---

## Privacy and Network

**The visual makes zero external network calls.** No telemetry, no analytics, no CDN loads,
no cookies and no storage.

- `privileges` is `[]`. The certification audit
  (`pbiviz package --certification-audit`) reports *"No external requests found in the
  visual."*
- Fonts are system fonts, resolved locally by the browser.
- All data is processed in memory inside the Power BI sandbox and nothing is kept beyond the
  render call.
- Format settings are stored in the `.pbix` by the platform, through standard `objects`
  storage.

---

## XSS and DOM construction

- **There is no `innerHTML` or `outerHTML` anywhere in `src/`**, and no
  `eslint-disable powerbi-visuals/no-inner-outer-html` suppression. ESLint
  (`eslint-plugin-powerbi-visuals`) passes clean, both standalone and in the packaging step.
- The chart is SVG built with `document.createElementNS()`. Every string that comes from
  the data — question text, response labels, formatted values, tooltip content — is written
  with `.textContent`, which the browser never interprets as markup.
- Tooltip content is passed to Power BI's own `tooltipService`, not rendered by the visual.
- Colours reaching SVG attributes come from format-pane `ColorPicker` slices and from the
  conditional-formatting rule, both produced by the host, not from free text in the data.

**Verification:** setting a Question or Response value to `<script>alert('XSS')</script>`
displays that text literally in the label, with no script execution.

---

## Accessibility

- **Keyboard.** Roving `tabindex`: exactly one segment carries `tabindex="0"` and the rest
  `-1`, so the chart is a single tab stop and does not trap the user. `ArrowLeft` /
  `ArrowRight` move between segments, `Home` / `End` jump to the first and last, `Enter` and
  `Space` select (with `Ctrl`/`Cmd` for multi-select), `Escape` clears, and `Shift+F10` opens
  the Power BI context menu positioned on the focused segment.
- **Screen readers.** The chart root carries `aria-label`; each segment carries an
  `aria-label` of the form *"<question>, <response>: <share>%"*. The watermark and the shapes
  behind the block score and the NPS are `aria-hidden="true"`; their figures are plain SVG text.
- **High contrast.** `colorPalette.isHighContrast` is read on every render, and the
  *Accessibility → High contrast* setting can force it on. In high contrast every element —
  bars, text, axis, gridlines, separators, pills, legend, guide and start screen — uses the
  theme's `foreground`, `background` and `foregroundSelected`, and each scale point gets a
  pattern (hatching direction = side, density = distance from neutral, dots = neutral), so the
  scale reads without colour.
- **Accessibility card** (`objects.accessibility`): focus colour and width (the focused
  segment gets a visible outline), minimum text size of the chart (once set by the user it also limits how far a
  small visual shrinks), and the same
  patterns available outside high contrast.
- Up and down arrows move to the same answer in the next or previous question.

---

## Power BI feature support

- **Cross-filtering** through `selectionManager.select()`, with `Ctrl`/`Cmd` for multi-select
  and a click on empty space to clear. `supportsMultiVisualSelection` is declared.
- **Highlighting.** `supportsHighlight` is declared and honoured: segments outside the
  highlight are drawn at reduced opacity rather than removed.
- **Report page tooltips**, declared with `canvas: true`, with identities passed to
  `tooltipService.show()`.
- **Number formatting.** Values are formatted with `valueFormatter.create()` and `host.locale`,
  using the per-value dynamic format string when present and `getFormatStringByColumn()`
  otherwise; formatters are cached per format string.
- **Landing page.** `supportsLandingPage` is declared and the visual draws a start screen with
  the three required wells and links (guide, product page, video, opened only on click through
  `host.launchUrl`) when `Value` is missing, instead of an empty canvas or an error.
- **Bookmarks.** `registerOnSelectCallback` stores the restored identities and repaints;
  identities are matched by key and by `equals()` in both directions.
- **Selection with every identity.** A segment that adds up several rows (panels added
  together in the free tier, an expanded hierarchy) selects all of them with
  `select(ids, false)`; the toggle is computed in the visual.
- **Format pane** uses `getFormattingModel()` (`powerbi-visuals-utils-formattingmodel`), not
  the deprecated `enumerateObjectInstances`.
- **Conditional formatting** on the scale colour is declared on the formatting-model slice
  with `instanceKind: 3` (ConstantOrRule) and a
  `dataViewWildcard.createDataViewWildcardSelector(InstancesAndTotals)` selector, so a single
  `fx` button governs the whole scale rather than one per response.
- **Allow Interactions.** `host.hostCapabilities.allowInteractions` is checked before selection,
  keyboard activation, the context menu and the setup guide.
- **On-object formatting** with `HtmlSubSelectionHelper` (powerbi-visuals-utils-onobjectutils):
  bars, questions, legend, value axis, category axis title, gridlines, panel titles and
  background. In format mode clicks do not select data.

---

## Features — Free tier

Available with no licence and in every reading view:

- Diverging stacked bars centred on the neutral response, with the number of negative points
  configurable
- All three neutral-point modes, with percentages recalculated when the neutral is excluded
- Percentages or absolute values
- Diverging colour ramp and conditional formatting on the scale colour
- Data labels with a hide-under-percentage threshold
- Legend, tooltips and report page tooltips
- Cross-filtering, multi-select and the context menu
- Keyboard navigation and screen-reader labels
- Row height Automatic or Fixed, drilldown, value axis, axis titles and gridlines
- Accessibility card, on-object formatting, setup guide, Report theme, layouts by size
- Dynamic format strings, bookmarks, Fetch More Data, 12 languages
- Format pane: all cards. Pro options are visible, most marked `[Pro]` or `(Pro)`; they apply only
  with a licence or in the edit-mode preview.

## Features — Pro tier

- Top box and bottom box beside each bar, with configurable depth
- NPS, drawn as a pill with its own colours and size
- Benchmark line across every question
- Question groups drawn as labelled blocks, with a colour per block and the block score (mean, % positive
  or NPS) in a circle
- Small multiples (preview: first 4 panels)
- The six collection styles: Boardroom, Ledger, Editorial, Signal, Aurora, Terrace

---

## Testing Instructions

### Free tier (no active plan)

1. Install the visual. Add Question, Response, Value and Scale order. The diverging scale
   renders, centred.
2. Remove `Value`: the landing page appears — not an error and not a blank canvas.
3. **In edit mode**, turn on Top/Bottom box, NPS or Benchmark, or drag a field to Group. Each
   renders **working** under the "Pro preview" watermark, a banner names the feature, and
   after roughly ten seconds Power BI's own Upgrade bar appears.
4. Switch to reading view: the free result is drawn, with no watermark; a note lists the Pro
   options not applied.
5. Click a segment: other visuals filter. `Ctrl`+click adds. Clicking empty space clears.
6. Tab to the chart, move with the arrow keys, `Enter` to select, `Escape` to clear,
   `Shift+F10` for the context menu.
7. Resize the visual to 300 × 170: the whole chart shrinks with the same layout. Below 40 % it
   becomes compact.
9. Put a hierarchy in Question and drill down from the visual header.
10. Drag a field to Small multiples in edit mode: the first 4 panels render under the
    watermark with a note; reading view adds the panels into one chart.
11. Save a bookmark with a segment selected, clear, apply the bookmark: the segment is
    highlighted again.
8. Set Negative points to 0 and then to the full width of the scale: the chart must not break
   or overflow its area.

### Pro tier (active `likert-survey-pro-tcviz` plan, or its one-month free trial)

1. The same Pro options render with **no watermark and no notice**. The trial behaves
   exactly as a paid licence: it arrives as state `Active` on the same plan.
2. Add a Group field: blocks are drawn as labelled sections, each with its mean in a circle.
3. The block mean is weighted by responses, computed from `Scale order` — or, when that well
   is empty or is not one number per response, from the position in the scale.

### XSS

Set a Question or Response value to `<script>alert('XSS')</script>`. The text must appear
literally in the label with no alert.

---

## Known gaps

1. **`Scale order` is undetectable when absent.** With the well empty the visual falls back
   to the position of each response in the order Power BI supplies, which is alphabetical
   unless the model sorts it. It is documented prominently in the support page; detecting it
   is not possible from the data alone.
2. **21,000 rows.** The visual asks for at most 20 more segments of 1,000 rows; beyond that, a
   note and the warning icon say how many rows were used.

---
## Build Verification Checklist

- [x] `isPro` resolved by `licenseManager`, never hardcoded in the submitted package
- [x] `guid` has no `_test` suffix
- [x] `npx tsc --noEmit --skipLibCheck` passes cleanly
- [x] `npm run eslint` passes with no suppressions
- [x] `npm audit`: 0 vulnerabilities
- [x] No `console.log` or `debugger` in `src/`
- [x] No `innerHTML` or `outerHTML` in `src/`
- [x] `capabilities.json` has all five required flags and `"privileges": []`
- [x] Certification audit reports no external requests
- [x] `pbiviz.json` version matches the package version
- [x] `assets/icon.png` present and embedded in the package
- [ ] `privacy.html`, `terms.html` and `support.html` reachable at their published URLs
- [ ] Video URL pasted into Partner Center in canonical form
      (`https://www.youtube.com/watch?v=…`, never `youtu.be`)
