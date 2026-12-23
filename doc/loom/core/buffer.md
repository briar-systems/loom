[loom](../README.md) / [core](README.md) / **buffer**

# loom.core.buffer

the cell buffer: a grid of cells a frame draws into

every write lands inside the clip, which starts as the whole buffer, and a
write over half of a wide character clears its other half. text is utf-8:
each character takes the cells its display width says, a combining mark
joins the cell before it, a tab draws as a space, other controls draw
nothing, and a malformed byte draws as U+FFFD.

Source: [`src/core/buffer.mach`](../../../src/core/buffer.mach)

Uses types from [`loom.core.cell`](cell.md), [`loom.core.geom`](geom.md), [`loom.core.lines`](lines.md), [`loom.core.width`](width.md).

| Type | | |
| :--- | :--- | :--- |
| [`Buffer`](#buffer) | `rec` | a grid of cells |

| Functions | |
| :--- | :--- |
| [`init`](#init) | set up an empty buffer |
| [`free`](#free) | release the cells |
| [`reset`](#reset) | size the buffer to w by h and fill it with blanks in a style |
| [`clear`](#clear) | fill the whole buffer with blanks in a style, ignoring the clip |
| [`at`](#at) | the cell at a position |
| [`bounds`](#bounds) | the whole buffer as a rect |
| [`push_clip`](#push_clip) | narrow the clip to its overlap with a rect |
| [`set_clip`](#set_clip) | set the clip, cut to the buffer |
| [`put`](#put) | write one code point at a position in a style |
| [`char`](#char) | write one character at a position in a style |
| [`text_to`](#text_to) | write n bytes of utf-8 text from a position, stopping at a column |
| [`text`](#text) | write n bytes of utf-8 text from a position to the edge of the clip |
| [`fill`](#fill) | fill a rect with one code point in a style |
| [`paint`](#paint) | restyle the cells of a rect, keeping their glyphs |
| [`hline`](#hline) | a horizontal run of one code point |
| [`vline`](#vline) | a vertical run of one code point |
| [`frame`](#frame) | a box drawn along a rect's edge |

---

## Types

### Buffer

```mach
pub rec Buffer {
    a:     *std.allocator.Allocator;
    cells: *loom.core.cell.Cell;
    w:     i32;
    h:     i32;
    cap:   usize;
    clip:  loom.core.geom.Rect;
}
```

a grid of cells

| Field | Type | |
| :--- | :--- | :--- |
| `a` | `*std.allocator.Allocator` | the allocator the cells come from |
| `cells` | `*loom.core.cell.Cell` | w * h cells, row by row |
| `w` | `i32` | columns |
| `h` | `i32` | rows |
| `cap` | `usize` | cells allocated |
| `clip` | `loom.core.geom.Rect` | the rect writes land in |

## Functions

### init

```mach
pub fun init(b: *Buffer, a: *std.allocator.Allocator)
```

set up an empty buffer

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `a` | the allocator its cells come from |

### free

```mach
pub fun free(b: *Buffer) err[std.allocator.Error]
```

release the cells

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| **returns** | the allocator's error, if any |

### reset

```mach
pub fun reset(b: *Buffer, w: i32, h: i32, s: loom.core.cell.Style) err[std.allocator.Error]
```

size the buffer to w by h and fill it with blanks in a style

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `w` | columns, negative taken as 0 |
| `h` | rows, negative taken as 0 |
| `s` | the style of the blanks |
| **returns** | the allocator's error, the buffer left empty, if any |

### clear

```mach
pub fun clear(b: *Buffer, s: loom.core.cell.Style)
```

fill the whole buffer with blanks in a style, ignoring the clip

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `s` | the style |

### at

```mach
pub fun at(b: *Buffer, x: i32, y: i32) *loom.core.cell.Cell
```

the cell at a position

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `x` | the column |
| `y` | the row |
| **returns** | the cell, or nil outside the buffer |

### bounds

```mach
pub fun bounds(b: *Buffer) loom.core.geom.Rect
```

the whole buffer as a rect

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| **returns** | its rect at 0, 0 |

### push_clip

```mach
pub fun push_clip(b: *Buffer, r: loom.core.geom.Rect) loom.core.geom.Rect
```

narrow the clip to its overlap with a rect

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `r` | the rect |
| **returns** | the clip it replaced, for set_clip to restore |

### set_clip

```mach
pub fun set_clip(b: *Buffer, r: loom.core.geom.Rect)
```

set the clip, cut to the buffer

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `r` | the clip |

### put

```mach
pub fun put(b: *Buffer, x: i32, y: i32, cp: u32, s: loom.core.cell.Style) i32
```

write one code point at a position in a style

a wide character needs both its cells inside the clip, and draws as a
space in its visible half when it has only one.

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `x` | the column |
| `y` | the row |
| `cp` | the code point, of width 1 or 2 |
| `s` | the style |
| **returns** | the columns it advances, its display width |

### char

```mach
pub fun char(b: *Buffer, x: i32, y: i32, t: *u8, c: loom.core.width.Char, s: loom.core.cell.Style) i32
```

write one character at a position in a style

a wide character needs both its cells inside the clip, and draws as a
space in its visible half when it has only one.

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `x` | the column |
| `y` | the row |
| `t` | its utf-8 |
| `c` | its bytes and cells, as width.next measured it |
| `s` | the style |
| **returns** | the columns it advances, its display width |

### text_to

```mach
pub fun text_to(b: *Buffer, x: i32, y: i32, s: *u8, n: usize, st: loom.core.cell.Style, end: i32) i32
```

write n bytes of utf-8 text from a position, stopping at a column

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `x` | the first column |
| `y` | the row |
| `s` | the text |
| `n` | how many bytes |
| `st` | the style |
| `end` | the column it stops before, a character that would cross it left out |
| **returns** | the column after the last character written |

### text

```mach
pub fun text(b: *Buffer, x: i32, y: i32, s: *u8, n: usize, st: loom.core.cell.Style) i32
```

write n bytes of utf-8 text from a position to the edge of the clip

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `x` | the first column |
| `y` | the row |
| `s` | the text |
| `n` | how many bytes |
| `st` | the style |
| **returns** | the column after the last character written |

### fill

```mach
pub fun fill(b: *Buffer, r: loom.core.geom.Rect, cp: u32, s: loom.core.cell.Style)
```

fill a rect with one code point in a style

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `r` | the rect |
| `cp` | the code point, of width 1 |
| `s` | the style |

### paint

```mach
pub fun paint(b: *Buffer, r: loom.core.geom.Rect, s: loom.core.cell.Style)
```

restyle the cells of a rect, keeping their glyphs

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `r` | the rect |
| `s` | the style |

### hline

```mach
pub fun hline(b: *Buffer, x: i32, y: i32, w: i32, cp: u32, s: loom.core.cell.Style)
```

a horizontal run of one code point

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `x` | the first column |
| `y` | the row |
| `w` | columns |
| `cp` | the code point |
| `s` | the style |

### vline

```mach
pub fun vline(b: *Buffer, x: i32, y: i32, h: i32, cp: u32, s: loom.core.cell.Style)
```

a vertical run of one code point

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `x` | the column |
| `y` | the first row |
| `h` | rows |
| `cp` | the code point |
| `s` | the style |

### frame

```mach
pub fun frame(b: *Buffer, r: loom.core.geom.Rect, ls: *loom.core.lines.Lines, s: loom.core.cell.Style)
```

a box drawn along a rect's edge

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| `r` | the rect, at least 2 by 2 for corners to show |
| `ls` | the line set |
| `s` | the style |

