[loom](../README.md) / [widgets](README.md) / **table**

# loom.widgets.table

a table: titled columns over rows, one row selected

a table is a rows view under a header row. each column asks for a width as
a layout size, cells, a share or fill, resolved against the view's width
every frame with one cell between columns. a row's cells are rects the
caller draws into, so a cell holds any text or style.

Source: [`src/widgets/table.mach`](../../../src/widgets/table.mach)

Uses types from [`loom.core.cell`](../core/cell.md), [`loom.core.geom`](../core/geom.md), [`loom.core.ui`](../core/ui.md), [`loom.widgets.rows`](rows.md).

| Type | | |
| :--- | :--- | :--- |
| [`Column`](#column) | `rec` | one column |
| [`Table`](#table) | `rec` | an open table |

| Functions | |
| :--- | :--- |
| [`begin`](#begin) | open a table of count rows under a header, closed with end |
| [`next`](#next) | move to the next visible row, false when none remain |
| [`index`](#index) | the index of the current row |
| [`select`](#select) | highlight the current row when it is the selection (see rows.select) |
| [`style`](#style) | the text style of the current row |
| [`cell_rect`](#cell_rect) | the rect of a column's cell in the current row |
| [`text`](#text) | draw text in a column's cell of the current row, cut to fit |
| [`end`](#end) | close the table |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `MAX_COLUMNS` | `usize` | `16` | the most columns a table has |

## Types

### Column

```mach
pub rec Column {
    title: str;
    width: loom.core.ui.Size;
}
```

one column

| Field | Type | |
| :--- | :--- | :--- |
| `title` | `str` | its header |
| `width` | `loom.core.ui.Size` | the width it asks for |

### Table

```mach
pub rec Table {
    rows:   loom.widgets.rows.Rows;
    n:      usize;
    x:      [16]i32;
    w:      [16]i32;
    header: loom.core.geom.Rect;
}
```

an open table

| Field | Type | |
| :--- | :--- | :--- |
| `rows` | `loom.widgets.rows.Rows` | the view under the header |
| `n` | `usize` | columns |
| `x` | `[16]i32` | each column's left edge |
| `w` | `[16]i32` | each column's width |
| `header` | `loom.core.geom.Rect` | the header row |

## Functions

### begin

```mach
pub fun begin(u: *loom.core.ui.Ui, key: str, cols: *Column, n: usize, count: usize, h: loom.core.ui.Size) Table
```

open a table of count rows under a header, closed with end

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the table's id |
| `cols` | the columns |
| `n` | how many, MAX_COLUMNS at most |
| `count` | rows in all |
| `h` | the table's height, the header's row counted |
| **returns** | the open table, before its first row |

### next

```mach
pub fun next(u: *loom.core.ui.Ui, t: *Table) bool
```

move to the next visible row, false when none remain

| Parameter | |
| :--- | :--- |
| `u` | the ui the table is in |
| `t` | the table |
| **returns** | whether there is a row to draw |

### index

```mach
pub fun index(t: *Table) usize
```

the index of the current row

| Parameter | |
| :--- | :--- |
| `t` | the table |
| **returns** | the row |

### select

```mach
pub fun select(u: *loom.core.ui.Ui, t: *Table, selected: *usize) loom.core.ui.Response
```

highlight the current row when it is the selection (see rows.select)

| Parameter | |
| :--- | :--- |
| `u` | the ui the table is in |
| `t` | the table, on a row |
| `selected` | the selection, count or more for none |
| **returns** | the row's response |

### style

```mach
pub fun style(u: *loom.core.ui.Ui, t: *Table, selected: usize) loom.core.cell.Style
```

the text style of the current row

| Parameter | |
| :--- | :--- |
| `u` | the ui the table is in |
| `t` | the table, on a row |
| `selected` | the selection |
| **returns** | the style |

### cell_rect

```mach
pub fun cell_rect(u: *loom.core.ui.Ui, t: *Table, c: usize) loom.core.geom.Rect
```

the rect of a column's cell in the current row

| Parameter | |
| :--- | :--- |
| `u` | the ui the table is in |
| `t` | the table, on a row |
| `c` | the column |
| **returns** | the cell's rect |

### text

```mach
pub fun text(u: *loom.core.ui.Ui, t: *Table, c: usize, s: str, st: loom.core.cell.Style)
```

draw text in a column's cell of the current row, cut to fit

| Parameter | |
| :--- | :--- |
| `u` | the ui the table is in |
| `t` | the table, on a row |
| `c` | the column |
| `s` | the text |
| `st` | the style |

### end

```mach
pub fun end(u: *loom.core.ui.Ui, t: *Table)
```

close the table

| Parameter | |
| :--- | :--- |
| `u` | the ui the table is in |
| `t` | the table |

