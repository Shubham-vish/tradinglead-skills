# Drawings on the active chart

Part of [tl-charts](SKILL.md); exact fields in [commands.md](commands.md).
These commands cover the left drawing toolbar and user drawings on the
**active pane** only (select it first with `layout.set`; see
[layouts-grid.md](layouts-grid.md)). Every `drawings.*` write is `mutates:true`:
sign-in, the general local write grant and a retry key. Commands are refused
while the chart context changes; reread after any uncertain write.

## What counts as a user drawing

`drawings.list` and `drawings.update` see only user-editable drawings. They
exclude indicator/study shapes and managed chart visuals: shapes owned by a
study, not user-editable, hidden from the object tree or not saved with the
chart. They are never a way to remove
studies; use `studies.*` for native studies.

## Recipe: open a chart and draw an analysis

1. `chart.open {"symbol":"NSE:TCS-EQ","feed":"default","interval":"1D"}` (or `layout.set` to
   pick a split pane), then `chart.getState` until the chart is ready. Draw on
   the interval the analysis is for; points snap to that interval's candles.
2. Read candles with `marketData.getBars` (see tl-markets) and compute levels,
   swings and zones from them. Never invent prices.
3. Draw everything in **one** `drawings.create` with `items` (1-50). The batch
   is all-or-nothing: if any item fails, the drawings it already created are
   removed and the error names the failing item.
4. Check with `drawings.list {"name":"ai:"}` and a `chart.snapshot`.
5. Drawings persist only in a saved layout. Results carry `layout`; when
   `saved:false`, tell the user or save with
   `layout.saved {"action":"save","name":"..."}`.

```json
{"type":"drawings.create","params":{"items":[
 {"tool":"horizontal_line","points":[{"time":1733097600,"price":4210}],"text":"Resistance","name":"ai:resistance",
  "style":{"color":"#ef4444","width":2,"lineStyle":"dashed","labelAlign":"right","textColor":"#ef4444"}},
 {"tool":"horizontal_line","points":[{"time":1733097600,"price":3880}],"text":"Support","name":"ai:support",
  "style":{"color":"#22c55e","width":2,"lineStyle":"dashed","labelAlign":"right","textColor":"#22c55e"}},
 {"tool":"trend_line","points":[{"time":1725148800,"price":3650},{"time":1730419200,"price":3890}],"text":"Rising trend",
  "name":"ai:trend","style":{"color":"#3b82f6","width":3,"extendRight":true}},
 {"tool":"fib_retracement","points":[{"time":1725148800,"price":3650},{"time":1731628800,"price":4300}],"name":"ai:fib",
  "levels":[0,0.382,{"value":0.5,"color":"#f59e0b"},0.618,1],"visibleOn":"daily-and-above"},
 {"tool":"long_position","points":[{"time":1731628800,"price":3900}],"position":{"stop":3820,"target":4150},"name":"ai:trade plan"},
 {"tool":"rectangle","points":[{"time":1730419200,"price":3860},{"time":1733097600,"price":3920}],"text":"Demand zone",
  "name":"ai:zone","style":{"color":"#22c55e","fillColor":"#22c55e","fillOpacity":15}},
 {"tool":"callout","points":[{"time":1731628800,"price":4150},{"time":1732492800,"price":4260}],"text":"Retest of resistance",
  "name":"ai:note","style":{"color":"#7c3aed","textColor":"#ffffff"}}
]},"idempotencyKey":"draw-analysis-001"}
```

Drawings that read well: one colour per meaning (red resistance, green
support, blue trend), width 1-3, dashed lines for levels, short labels aligned
right so they sit clear of the candles, `fillOpacity` 10-20 for zones, solid
fills behind white callout text, and an `ai:` name prefix so you can find and
replace your own drawings later.

## Tool catalog

`drawings.list {"catalog":true}` (optional `group`) returns every drawable
tool by toolbar group as `{tool, label, points, text?}`, plus `styleKeys`,
`lineStyles`, `visibleOnPresets` and `visibleOnUnits`. `points` is an exact
count or a range such as `"2-50"` (polyline, path). Tools with `text:true`
accept a label. Freehand brush/highlighter strokes and screen-anchored notes
cannot be created by command.

| Points | Examples |
| --- | --- |
| 1 | `horizontal_line`, `horizontal_ray`, `vertical_line`, `cross_line`, `text`, `note`, `price_label`, `signpost`, `flag`, arrows, `anchored_vwap` |
| 2 | `trend_line`, `ray`, `extended`, `info_line`, `trend_angle`, `fib_retracement`, gann tools, `rectangle`, `circle`, `callout`, `price_range`, `date_range`, `long_position`, `short_position` |
| 3 | `parallel_channel`, `flat_bottom`, pitchforks, `fib_trend_ext`, `fib_channel`, `ellipse`, `triangle`, `rotated_rectangle`, `arc` |
| 4-7 | `abcd_pattern`, `xabcd_pattern`, `cypher_pattern`, Elliott waves, `head_and_shoulders`, `3divers_pattern` |

Read the catalog for the exact count rather than guessing.

## Create fields

Each point is `{time, price}`: `time` is integer epoch **seconds**, `price`
finite. Choose times inside loaded history; they snap to the chart's bars, so on
intraday charts use in-session bar times (a daily 00:00 UTC time lands on the
previous session's last bar). Optional fields (single drawing or
each `items` entry):

| Field | Meaning |
| --- | --- |
| `text` | Label (max 500) for `text:true` tools; turns the label on. |
| `name` | Object-tree name (max 80). Use an `ai:` prefix. |
| `style` | `color`, `width` 1-10, `lineStyle` solid/dotted/dashed, `extendLeft`, `extendRight`, `fillColor`, `fillOpacity` 0-100, `textColor`, `fontSize` 6-72, `bold`, `italic`, `labelAlign` left/center/right, `labelPosition` top/middle/bottom, `showPrice`, `borderColor`. Colours are `#RRGGBB[AA]` or `rgb[a]()`. |
| `levels` | Fib tools and pitchforks: numbers or `{value,color}`, filling the tool's own levels in order (pitchforks start at level 0); unused levels are hidden, and more than the tool has fails `STYLE_UNSUPPORTED`. |
| `position` | `long_position`/`short_position` only: `{stop, target}` prices (one or both). The entry is the first point; a long needs stop < entry < target, a short the reverse. |
| `visibleOn` | Which timeframes show the drawing (below). |
| `template` | A saved drawing template for this tool (style only), applied before `style`. |
| `locked` | Boolean. |

`STYLE_UNSUPPORTED` means that tool has no such property (for example
`fillColor` on a line); the message lists the tool's style keys and nothing is
left on the chart. `color` sets every line colour the tool has, and the label
colour too unless `textColor` is given. That includes nested lines: fib
trend line and every level, pitchfork median and levels, regression channel
lines, anchored VWAP and the flag; `width`/`lineStyle` reach them too. On
`arrow_marker`, `color` is the marker fill. `gannbox_fixed`, `gannbox_square`
and `fixed_range_volume_profile` have no style keys. On `callout` and `comment`, `color`
fills the bubble and its border; `textColor` is the text. `labelPosition` is
where the label sits: `top` above the line or box, `bottom` below it. Single creates
return the drawing projection; batches return `{items, created}`. Both include
`symbol`, `interval` and `layout`.

## Timeframe visibility

`visibleOn` is a preset or an object. Presets are relative to the chart's
current interval:

| Preset | Shows on |
| --- | --- |
| `all` | every interval (default) |
| `intraday` | seconds, minutes, hours |
| `daily-and-above` | days, weeks, months |
| `current-only` | only the interval you are on (e.g. 15m) |
| `current-and-above` | the current interval and every larger one |
| `current-and-below` | ticks up to the current interval |

The object form lists units; units you leave out are hidden:
`{"minutes":[5,30],"hours":true}` (a range is `[from,to]`; one interval is `[15,15]`). Ranges: seconds/minutes 1-59, hours 1-24,
days 1-366, weeks 1-52, months 1-12, plus `ticks` and `ranges` booleans.
Intervals that are not a single unit, such as 90 minutes, fail
`INTERVAL_UNSUPPORTED` for the `current-*` presets.

To check, read `drawings.list`: each item has `visibleOn` (`"all"` or the
object) and `shownOnCurrentInterval`. To draw for one timeframe, switch with
`chart.open {"symbol":SAME,"feed":SAME,"interval":"60"}` (all three are required), compute from that interval's bars, then create
with `visibleOn:"current-only"` (or `current-and-below` for intraday detail
that would clutter higher timeframes).

## List

```json
{"type":"drawings.list","params":{"name":"ai:","offset":0,"limit":50}}
```

Filters `tool` (exact) and `name` (case-insensitive contains); `offset`
0-10000, `limit` 1-50. Items are `{id, tool, name?, text?, points,
pointsTruncated, visible, locked, style, visibleOn, shownOnCurrentInterval}`
(positions add `position: {entry, stop, target}` as prices). `style` reads back colour, width, line style, extends, fill, text
colour, font size, bold/italic, `labelAlign`, `labelPosition` and `showPrice`
in the same words you set them with
with at most 10 points, plus `total`, `truncated`, `symbol`, `interval` and
`layout`. Page until `truncated` is false before claiming a full inventory.

## Update, move, restyle or remove

```json
{"type":"drawings.update","params":{"ids":["EXACT_ID"],"points":[{"time":1725148800,"price":3640},{"time":1730419200,"price":3890}],"text":"Trend support","style":{"color":"#0ea5e9"},"zOrder":"front"},"idempotencyKey":"draw-move-001"}
```

`ids` is 1-50 unique IDs from `drawings.list`. Any mix of `visible`,
`locked`, `text`, `name`, `style`, `levels`, `visibleOn`, `template`,
`position`, `zOrder` (front/back) and `points` (one ID, same point count). All targets are
preflighted, and the batch rolls back if a later write fails.
`CHART_UPDATE_UNCONFIRMED` names the property the chart did not accept.
`remove:true` must be alone. Remove only drawings the user asked to remove.

## Drawing templates

Templates are named per-tool styles saved to the account (the drawing toolbar
template menu). They never carry points, text or lock state.

- List any tool's templates without selecting anything:
  `drawingTemplates.list {"tool":"horizontal_line"}`.
- Use one while drawing: `drawings.create {..., "template":"Support"}`, or on
  existing drawings with `drawings.update {"ids":[...],"template":"Support"}`.
  Explicit `style` is applied after the template.
- Save a drawing's current style as a template:
  `drawings.update {"ids":["ID"],"saveTemplate":{"name":"Thin green"}}`. An
  existing name fails `TEMPLATE_EXISTS` unless `"replace":true`.
- `drawingTemplates.state/list/apply` with `entityId`/`type` still restyle a
  drawing the user selected.

Errors: `TEMPLATE_NOT_FOUND` (nothing drawn), `TEMPLATE_INVALID` (the library
no longer supports any saved field), `SIGN_IN_REQUIRED`, `TEMPLATES_UNAVAILABLE`.

## Toolbar modes and remove-all

`drawings.setMode` mirrors the left drawing toolbar:

- `tool`: any catalog tool, or `cursor`, `dot`, `arrow_cursor`, `eraser`,
  `measure`, `zoom`, `brush`, `highlighter`.
- `magnet`, `lockAll`, `hideAll`: booleans.

```json
{"type":"drawings.setMode","params":{"tool":"cursor","magnet":false},"idempotencyKey":"draw-mode-001"}
```

The result reports the observed `magnet`/`lockAll`/`hideAll` values
(`CHART_UPDATE_UNCONFIRMED` if they differ) and, for a tool, `requestedTool`
with `confirmed` (whether the toolbar now shows it). Selecting a tool only arms interactive drawing; it does not
create a drawing (use `drawings.create`). `hideAll`/`lockAll` are view toggles
and do not edit individual drawings.

Remove-all is a separate, exact request: `{"removeAll":true,"confirm":true}` and
no other fields. It deletes every user drawing (no count cap; it yields every 50
removals and stops if the chart context changes), never studies or managed
visuals, and returns `{removed (first 50 IDs), removedCount, truncated}`. If any
user drawing remains it fails `CHART_UPDATE_UNCONFIRMED`; list before retrying.
Use it only when the user explicitly asked to clear all drawings; list first and
report the count.

## Favorite drawing tools order

`chart.viewState.favorites` returns `{available, tools, truncated,
membershipEditable:false}` for the favorite drawings toolbar. Reorder it with an
exclusive request listing **every** current favorite exactly once (max 50):

```json
{"type":"drawings.setMode","params":{"favoriteOrder":["LineToolTrendLine","LineToolHorzLine"]},"idempotencyKey":"draw-fav-order-001"}
```

Use the exact IDs from `chart.viewState`; adding or removing favorites fails
`INVALID_PARAMS`. `FAVORITES_UNAVAILABLE` means the toolbar is not shown or a
drag is in progress; `FAVORITES_STORAGE_UNAVAILABLE` means nothing changed. The
order is stored locally in this app, not synced. Changing which tools are
favorites has no public API and stays UI-only.

## Read toolbar state

`chart.viewState.drawingMode` returns the selected tool and the magnet,
lock-all and hide-all states without a retry key.

## UI-only

Template rename/delete/reorder, freehand stroke content, screen-anchored
notes, favorite-tool membership and object-tree reordering remain interactive.
