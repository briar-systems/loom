[loom](../README.md) / [widgets](README.md) / **rows**

# loom.widgets.rows

rows: the viewport lists, trees and tables are built on

a rows view is a viewport over count rows of one cell each that visits only
the rows inside it, so a million rows cost what the visible ones cost. next
pins each row's rect in the layout, so a widget drawn after it lands in the
row. select is the shared single-selection model: it highlights the row and,
while the viewport holds the focus, moves the selection on the arrows, page
keys, home and end, scrolling it into view. the view is one tab stop. the
wheel scrolls the viewport, a press on a row selects it and a double click
activates it.

Source: [`src/widgets/rows.mach`](../../../src/widgets/rows.mach)

Uses types from [`loom.core.cell`](../core/cell.md), [`loom.core.geom`](../core/geom.md), [`loom.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Rows`](#rows) | `rec` | an open rows view |

| Functions | |
| :--- | :--- |
| [`begin`](#begin) | open a view of count rows in a viewport h rows tall |
| [`begin_id`](#begin_id) | open a view under an id already made, as a tree or table does |
| [`next`](#next) | move to the next visible row, pinning its rect in the layout, false when none remain |
| [`reveal`](#reveal) | scroll so row i is inside the viewport, from the next frame, which is asked for only when the viewport moved |
| [`apply`](#apply) | move the selection by this frame's keys, once per frame |
| [`style`](#style) | the text style of the current row: the selection's when it is selected, body text otherwise |
| [`select`](#select) | highlight the current row when it is the selection, moving the selection by this frame's keys first |
| [`end`](#end) | close the view and draw its scroll bar |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `WHEEL` | `usize` | `3` | rows one step of the wheel scrolls |

## Types

### Rows

```mach
pub rec Rows {
    id:      u64;
    area:    loom.core.geom.Rect;
    view:    loom.core.geom.Rect;
    rect:    loom.core.geom.Rect;
    count:   usize;
    first:   usize;
    last:    usize;
    index:   usize;
    started: bool;
    focused: bool;
    step:    i64;
    jump:    u8;
    applied: bool;
    moved:   bool;
}
```

an open rows view

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the view's id, the scope of its row ids |
| `area` | `loom.core.geom.Rect` | the viewport |
| `view` | `loom.core.geom.Rect` | the viewport less the scroll bar |
| `rect` | `loom.core.geom.Rect` | the current row's rect |
| `count` | `usize` | rows in all |
| `first` | `usize` | the first visible row |
| `last` | `usize` | one past the last visible row |
| `index` | `usize` | the current row |
| `started` | `bool` | whether next has run |
| `focused` | `bool` | the viewport holds the keyboard focus |
| `step` | `i64` | rows the keys moved the selection by this frame |
| `jump` | `u8` | 1 for home and 2 for end this frame, else 0 |
| `applied` | `bool` | whether select has applied the keys |
| `moved` | `bool` | the selection moved this frame |

## Functions

### begin

```mach
pub fun begin(u: *loom.core.ui.Ui, key: str, count: usize, h: loom.core.ui.Size) Rows
```

open a view of count rows in a viewport h rows tall

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the view's id |
| `count` | rows in all |
| `h` | the viewport's height |
| **returns** | the open view, before its first row |

### begin_id

```mach
pub fun begin_id(u: *loom.core.ui.Ui, id: u64, count: usize, h: loom.core.ui.Size) Rows
```

open a view under an id already made, as a tree or table does

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `id` | the view's id |
| `count` | rows in all |
| `h` | the viewport's height |
| **returns** | the open view, before its first row |

### next

```mach
pub fun next(u: *loom.core.ui.Ui, r: *Rows) bool
```

move to the next visible row, pinning its rect in the layout, false when none remain

| Parameter | |
| :--- | :--- |
| `u` | the ui the view is in |
| `r` | the view |
| **returns** | whether there is a row to draw |

### reveal

```mach
pub fun reveal(u: *loom.core.ui.Ui, r: *Rows, i: usize)
```

scroll so row i is inside the viewport, from the next frame, which is asked for only when
the viewport moved

| Parameter | |
| :--- | :--- |
| `u` | the ui the view is in |
| `r` | the view |
| `i` | the row to show |

### apply

```mach
pub fun apply(u: *loom.core.ui.Ui, r: *Rows, selected: *usize) bool
```

move the selection by this frame's keys, once per frame

the move lands on the frame after, when the rows are drawn again from the
new selection, so select highlights the row it settles on.

| Parameter | |
| :--- | :--- |
| `u` | the ui the view is in |
| `r` | the view holding the keys |
| `selected` | the selection, count or more for none |
| **returns** | whether the selection moved |

### style

```mach
pub fun style(u: *loom.core.ui.Ui, r: *Rows, selected: usize) loom.core.cell.Style
```

the text style of the current row: the selection's when it is selected, body text otherwise

| Parameter | |
| :--- | :--- |
| `u` | the ui the view is in |
| `r` | the view, on a row |
| `selected` | the selection |
| **returns** | the style |

### select

```mach
pub fun select(u: *loom.core.ui.Ui, r: *Rows, selected: *usize) loom.core.ui.Response
```

highlight the current row when it is the selection, moving the selection by this frame's keys first

a press on the row selects it, and the second press of a double click activates it. a
press of the right button selects it too and asks for its menu, and is not a click.

| Parameter | |
| :--- | :--- |
| `u` | the ui the view is in |
| `r` | the view, on the row to claim |
| `selected` | the selection, count or more for none |
| **returns** | the row's response: changed when the selection moved, activated on enter or a double click over it, clicked when a press landed on it, menu when the right button's did |

### end

```mach
pub fun end(u: *loom.core.ui.Ui, r: *Rows)
```

close the view and draw its scroll bar

| Parameter | |
| :--- | :--- |
| `u` | the ui the view is in |
| `r` | the view |

