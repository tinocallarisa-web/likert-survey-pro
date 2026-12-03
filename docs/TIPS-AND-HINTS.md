# Likert Survey Pro — Tips & Hints (v1.1.1.0)

**TCViz** · support@tcviz.com
Demo video: https://www.youtube.com/watch?v=SzSs3gFReaY
Documentation: https://tinocallarisa-web.github.io/likert-survey-pro/support.html

---

## Getting Started

Likert Survey Pro draws survey answers as **diverging stacked bars**: every bar is centred
on the neutral response, so disagreement grows to the left of a shared axis and agreement to
the right. On a normal stacked bar every bar starts at zero and you cannot see which
questions lean negative without reading the numbers.

**Minimum to get a working chart:**

1. Add the visual to the canvas. The start screen lists the three fields it needs.
2. Drag your question text to **Question**.
3. Drag the answer text to **Response**.
4. Drag a count of answers — or any measure — to **Value**.
5. **Drag the numeric rank of each scale point to `Scale order`.** See the warning below.

While you edit, a **setup guide** in the corner ticks off the fields, lets you try features on
your own data and offers the styles. Close it with ✕; it comes back from
*Style template → Setup guide*.

> ⚠️ **`Scale order` is not optional in practice.** Without a defined order, Power BI hands
> the responses over alphabetically — *Agree, Disagree, Neutral, Strongly agree, Strongly
> disagree* — which is not a scale. A diverging chart built on that order is meaningless,
> and **the visual cannot detect it**, so it would draw it wrong without saying so. Either
> fill in `Scale order` with 1…5 (1 = leftmost, the most negative), or set **Sort by column**
> on the response column in the model. The field well keeps it inside the visual.

**Quick check:** remove `Scale order` and watch the scale scramble. Put it back and it
should snap into place. That is the proof the well is doing its job.

---

## Field Wells

| Field | Required | Kind | What it does |
|---|---|---|---|
| **Question** | Yes | Grouping | One diverging bar per value. A hierarchy (or several fields) gives **drilldown**. |
| **Response** | Yes | Grouping | The scale point. Up to 30. |
| **Value** | Yes | Measure | Count of answers, or any measure to distribute across the scale. |
| **Scale order** | Strongly recommended | Measure | Numeric rank per scale point, 1 = leftmost. Fixes the order of the scale, and feeds the mean. |
| **Group** *(Pro)* | No | Grouping | The block a question belongs to, drawn as a labelled section. |
| **Small multiples** *(Pro)* | No | Grouping | One Likert chart per value — region, year, team — with the same questions. |
| **Tooltips** | No | Measure | Extra measures in the hover tooltip, in their model format. |

**Data shape.** One row per question × response, with the count in `Value`. One row per answer
also works: set `Value` to *Count* and `Scale order` to *Minimum*. If each question is a separate
column, unpivot it first in Power Query.

**How many rows.** Power BI sends the rows (question × group × panel) in blocks of 1,000,
and the visual asks for the next blocks, in Desktop and in the service, up to 21,000 rows.
If rows are left out, a note under the chart and the warning
icon in the visual header say how many were used. Free and Pro have the same limits.

**Large selections.** A click filters the other visuals with up to 1,000 rows. A larger selection
is marked only inside the visual, and a note says so: select fewer segments or questions.

---

## Format Pane Settings

### Style template

- **Template** — *Report theme* (default, free): text and block colours follow the report
  theme; the scale keeps its red → grey → blue unless you change it. The six collection styles
  *(Pro)* — Boardroom, Ledger, Editorial, Signal, Aurora, Terrace — are the same looks as KPI
  Card, Pareto, Treemap and the rest of TCViz. Anything you set by hand wins over the style,
  except *Background → Color*, which applies only with Report theme.
- **Setup guide** — show or hide the guide while editing.

### Scale

- **Negative points** — how many scale points sit to the left of the centre. Default 2, for
  a 5-point scale. On a 7-point scale set 3.
- **Neutral point** — the one setting that changes what the chart says:
  - *Split across the centre* (default): half the neutral segment on each side. The axis
    sits at true indifference.
  - *Count as positive*: the neutral joins agreement. Use it when your scale has no true
    midpoint, or when "not dissatisfied" counts as a pass.
  - *Leave out of the bar*: the neutral is dropped and **the percentages recalculate over
    the remaining answers**, so they add to 100% without it. It needs a scale with a middle
    point (as many negative as positive points, plus one). This is the option that makes a
    weak question look decisive — use it deliberately.
- **Show as percentage** — the bars are always shares of each question, so questions with different
  response counts stay comparable. On, the labels show percentages; off, the values in the
  measure's format, including dynamic format strings.

### Colors

- **Negative / Neutral / Positive** — the three anchors of the diverging ramp. Every
  intermediate point is interpolated, so a 7-point scale needs no extra pickers.
- **Scale point → fx** — conditional formatting on the scale colour. **One fx button for the
  whole scale, not one per response.**

### Question table

- Font, size and colour for the question labels and for the block names, with optional bold for
  the block names.
- **Block colours** — one picker per block.
- **Block score** — the circle beside each block: mean, % positive or NPS. Set the font, size
  (0 = automatic), colour and bold of the figure, and the size, fill, border colour and border
  width of the circle (0 = no border).

### Labels

- **Hide labels under (%)** — the threshold below which a segment's number is dropped. Raise
  it when bars get busy; a label that does not fit is worse than no label.
- **Decimal places** — 0 for a summary, 1 when differences are small.
- **Question column width** and **Gap to the bars**.

### Top / Bottom box and Benchmark *(Pro)*

- **Top box / bottom box** — the share at each end, printed beside the bar, with the depth
  under your control.
- **NPS** — top minus bottom, drawn as a pill with its own colours and optional bold.
- **Benchmark** — a vertical line across every question, at a value you set. Use it for last
  wave's score or a company target.

### Layout

- **Row height** — *Automatic* (default): the rows share the height of the visual and the bars
  grow up to 64 px, so a tall visual is filled. *Fixed*: every row takes the height you type in
  *Fixed row height*.
- **Scroll when rows do not fit** — on, rows keep at least *Minimum row height* and the chart
  scrolls; off, Automatic rows shrink to fit; if they still do not fit, a note says how many questions are
  not shown.
- **Gap between rows** and **Gap between scale points**.

### Value axis, Category axis, Gridlines

- **Value axis** — percent marks either side of the centre and a title (empty text = "% of
  responses (left: negative · right: positive)"), with optional bold.
- **Category axis** — a title over the question column (empty text = the field name), with optional bold.
- **Gridlines** — every 10, 20, 25 or 50 %, colour, width, dashed or solid.

### Legend, Small multiples, Accessibility, Background

- **Legend** — top or bottom, text size (0 = same as the labels) and colour. When it does not
  fit it turns compact: all the swatches, with the two ends named.
- **Small multiples** *(Pro)* — columns (0 = automatic), space, title size, colour, bold and
  alignment, panel background and border.
- **Accessibility** — high contrast (Automatic or On), focus colour and width, minimum text
  size, patterns on the scale points.
- **Text sizes** — in points, like the native visuals. In a small visual the whole chart
  shrinks together, down to 40 %, with the same layout. Type a *Minimum text size* to set a limit.
- **Fonts** — every card with text has its own; until you choose one, it follows the style template.
- **Background** — a colour behind the chart (empty = transparent).

**On-object formatting.** With Power BI's on-object interaction on, click the bars, the
questions, the legend, an axis, the gridlines, a panel title or the background to format it
directly.

---

## Free vs Pro

| Feature | Free | Pro |
|---|---|---|
| Diverging stacked bars, centred | ✅ | ✅ |
| All three neutral-point modes | ✅ | ✅ |
| Percentages or values, dynamic format strings | ✅ | ✅ |
| Diverging colour ramp, conditional formatting on scale colour | ✅ | ✅ |
| Legend, tooltips, report page tooltips | ✅ | ✅ |
| Cross-filtering, multi-select, context menu, bookmarks | ✅ | ✅ |
| Drilldown on Question | ✅ | ✅ |
| Value axis, axis titles, gridlines | ✅ | ✅ |
| Row height Automatic / Fixed, layouts by size | ✅ | ✅ |
| Accessibility card, keyboard navigation, patterns | ✅ | ✅ |
| On-object formatting, setup guide, Report theme, 12 languages | ✅ | ✅ |
| Top box / bottom box | — | ✅ |
| NPS pill | — | ✅ |
| Benchmark line | — | ✅ |
| Question groups (blocks), block colours and block score circle | — | ✅ |
| Small multiples | — | ✅ |
| Six collection styles | — | ✅ |

**The free tier gives a correct result, not a cut-down one.** No question, no scale point and
no respondent is hidden, and nothing is watermarked in a published report. With a field in
Small multiples and no licence, the panels are added together into one correct chart.

**While you are editing the report without a licence**, Pro options render *working* under a
*Pro preview* watermark (small multiples: the first 4 panels), and Power BI shows its own
notice with the purchase option. In reading view — and wherever Power BI cannot check
licences, such as Publish to Web, embedding or export — the free result is drawn with no
watermark, and a note lists the Pro options not applied.

**There is a one-month free trial.** Start it from the Upgrade option in Power BI's own
notice, or from the plan on Microsoft AppSource. During the trial every Pro feature behaves
exactly as a paid licence, and when it ends the report falls back to the free result rather
than breaking. The visual draws no licensing UI of its own and has no licence key field.

---

## Tips and Best Practices

**Word every question in the same direction.** If some items are positive ("I am treated with
respect") and others negative ("I often feel overloaded"), agreement means the opposite thing
in each, the colours lie, and any mean over the scale is nonsense. Reverse-code the negative
items in the model before they reach the visual.

**Choose the neutral mode once, and say which one you used.** The three modes give three
different percentages from the same data. Put the choice in the report, not just in the format
pane.

**Put the best and worst at the ends.** The point of a diverging chart is the ranking. Sort
the questions (Sort axis in the visual header, or Sort by column in the model) so they read in
order.

**Use percentage for comparison, values for weight.** A question answered by 40 people and
one answered by 400 look identical in percentage. Put the response count in Tooltips so the
reader can check.

**Blocks earn their keep above about eight questions.** Below that they add chrome. Above it
they are the difference between a chart and a wall.

**Small multiples answer "where".** Region or team in Small multiples puts the same question
in the same row of every panel, so the eye reads across.

**Set the benchmark to the previous wave.** A single line turns "72% agree" into "up from
65%", which is the sentence people act on.

**Turn on patterns for print and for colour-blind readers.** The hatching direction tells the
side and the density the distance from neutral, so the chart survives a grey-scale printer.

**Know how the block score is weighted.** It is weighted by responses, not by questions.

---

## Example Configurations

### Employee engagement survey

- Question → item text · Response → agreement scale · Value → count of answers
- Scale order → 1–5 · Group → dimension (Engagement, Management, Workplace)
- Pro: top box over the two most positive points, benchmark at last year's favourable score

### Customer satisfaction

- Question → touchpoint · Response → satisfaction scale · Value → responses
- Neutral point = *Leave out of the bar*, to report satisfied against dissatisfied only
- Tooltips → response count, so small samples stay visible

### Course evaluation

- Question → course and statement as a hierarchy, to drill from course to statement
- Response → 7-point agreement scale · Negative points = 3
- Value axis and gridlines every 25 %

---

## Troubleshooting

**The scale is in the wrong order**
`Scale order` is empty, or it is not a number — a text column will not work. The order
comes from the `Scale order` number of each response. Alternative: set *Sort by column*
on the response column in the model.

**The scale is out of order, or a note says the order may be wrong**
`Scale order` needs one fixed number per response (1, 2, 3…), set to *Minimum*. A field such as points ×
answers only works as *Sum*. When `Scale order` is summarised as *Sum*, Power BI sends code × answers
instead of the code. The visual divides it by `Value` when Value is the count of answers, and reads
evenly spaced values (50, 100 … 250) as 1 … 5;
otherwise scores the points 1, 2, 3 in scale order. Top/Bottom box and NPS depend on the order too.

**Top and bottom box percentages look different from another report**
Check *Top / Bottom box → Box size*: the default is Top-2 / Bottom-2 (the two most positive and
the two most negative points). Top-1 / Bottom-1 counts only the end point of each side.

**The block band disappears when I drill or expand**
With two levels showing, the first is the block and the second the question. Drilled down to the
last level, the bars are the questions alone, without blocks; drill up to get them back.

**Ten questions fill only half of a tall visual**
Set *Layout → Row height* to *Automatic* (the default since 1.1). With *Fixed*, the row height
is the one you typed.

**"N questions do not fit"**
Scrolling is off and the rows do not fit at their height. Turn on *Scroll when rows do not
fit*, use *Row height: Automatic*, or make the visual taller.

**"Showing the first N rows Power BI sent"**
Your data has more rows than the visual can load (21,000), or Power BI stopped sending them.
Reduce the rows: fewer questions, groups or panels.

**"Too many rows to filter other visuals"**
The selection has more than 1,000 rows, so it is marked only in this visual. Select fewer items.

**The text looks larger since 1.1.1**
Sizes are now in points, like the native visuals. A size typed by hand looks about a third
larger: for the old 12, type 9.

**A style or small multiples disappear in reading view**
They are Pro. Without a licence they show only while you edit, under the watermark.

**Everything is one colour**
Only one scale point has data, or the Response field has a single distinct value.

**Percentages do not add up to 100**
Labels are rounded, and segments under *Hide labels under (%)* have no label. Raise *Decimal
places* or lower that threshold.

**Labels have disappeared**
*Hide labels under (%)* is above those segments' share, or the segment is narrower or
thinner than the text.

**Only 30 scale points show**
That is the cap, and it applies to Free and Pro alike.

**Clicking a segment breaks my slicers**
Click an empty area, or press Escape, to deselect.
