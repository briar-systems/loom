[loom](../README.md) / [core](README.md) / **render**

# loom.core.render

the renderer: a frame's cells in, the VT bytes that draw them out

the renderer keeps the cells the terminal shows (the front) and diffs each
frame's buffer against them, writing only the cells that changed: a cursor
move where the next changed cell is not where the last one left the cursor,
an SGR where its style differs from the pen, then the glyph. a frame's bytes
are one synchronized update (mode 2026), which a terminal without it
ignores. a resize, or invalidate, redraws every cell over a cleared screen.

some emoji take more or fewer cells in one terminal than in another, and there is
no asking which. around one the cells it is to have are blanked first, the cursor
is moved to what follows it, and the cells another terminal may have drawn it over
are written again, so that all is in its place whichever it is. against the right
edge there is nothing to write again, and only the first part of one is drawn.

the terminal is one that does not wrap at the right edge (mode 7 reset), as a
session leaves it. one that does not wrap leaves its cursor on the last column
after writing there, and some then combine a mark with the cell before, so wrapping
is on for as long as a character of several code points is written there.

colors degrade to the renderer's depth. on a mono terminal a cell with a
background draws in reverse video, so a selection still shows.

Source: [`src/core/render.mach`](../../../src/core/render.mach)

Uses types from [`loom.core.buffer`](buffer.md), [`loom.core.color`](color.md).

| Type | | |
| :--- | :--- | :--- |
| [`Cursor`](#cursor) | `rec` | where the terminal's cursor shows after a frame |
| [`Renderer`](#renderer) | `rec` | what the terminal shows, and the bytes of the last frame |

| Functions | |
| :--- | :--- |
| [`init`](#init) | set up a renderer for a terminal of a depth |
| [`free`](#free) | release what the renderer keeps |
| [`invalidate`](#invalidate) | forget what the terminal shows, so the next frame redraws every cell |
| [`bytes`](#bytes) | the bytes the last frame wrote |
| [`count`](#count) | how many bytes the last frame wrote |
| [`frame`](#frame) | diff a frame against the terminal and build the bytes that draw it |

---

## Types

### Cursor

```mach
pub rec Cursor {
    show: bool;
    x:    i32;
    y:    i32;
}
```

where the terminal's cursor shows after a frame

| Field | Type | |
| :--- | :--- | :--- |
| `show` | `bool` | the cursor is visible |
| `x` | `i32` | its column |
| `y` | `i32` | its row |

### Renderer

```mach
pub rec Renderer {
    front:  loom.core.buffer.Buffer;
    out:    std.collections.vector.Vector[u8];
    depth:  loom.core.color.Depth;
    fresh:  bool;
    shown:  bool;
    cursor: Cursor;
    oom:    bool;
}
```

what the terminal shows, and the bytes of the last frame

| Field | Type | |
| :--- | :--- | :--- |
| `front` | `loom.core.buffer.Buffer` | the cells on the terminal |
| `out` | `std.collections.vector.Vector[u8]` | the bytes the last frame wrote |
| `depth` | `loom.core.color.Depth` | the colors the terminal shows |
| `fresh` | `bool` | the front is unknown, so the next frame redraws every cell |
| `shown` | `bool` | the cursor is visible on the terminal |
| `cursor` | `Cursor` | where the terminal's cursor was left |
| `oom` | `bool` | an allocation was refused, so a frame was dropped |

## Functions

### init

```mach
pub fun init(r: *Renderer, a: *std.allocator.Allocator, d: loom.core.color.Depth)
```

set up a renderer for a terminal of a depth

| Parameter | |
| :--- | :--- |
| `r` | the renderer |
| `a` | the allocator |
| `d` | the terminal's depth |

### free

```mach
pub fun free(r: *Renderer) err[std.allocator.Error]
```

release what the renderer keeps

| Parameter | |
| :--- | :--- |
| `r` | the renderer |
| **returns** | the first error the allocator gave, if any |

### invalidate

```mach
pub fun invalidate(r: *Renderer)
```

forget what the terminal shows, so the next frame redraws every cell

for when something else drew on the terminal, as after a resume.

| Parameter | |
| :--- | :--- |
| `r` | the renderer |

### bytes

```mach
pub fun bytes(r: *Renderer) *u8
```

the bytes the last frame wrote

| Parameter | |
| :--- | :--- |
| `r` | the renderer |
| **returns** | the bytes, count of them |

### count

```mach
pub fun count(r: *Renderer) usize
```

how many bytes the last frame wrote

| Parameter | |
| :--- | :--- |
| `r` | the renderer |
| **returns** | the count, 0 when nothing changed |

### frame

```mach
pub fun frame(r: *Renderer, b: *loom.core.buffer.Buffer, cur: Cursor)
```

diff a frame against the terminal and build the bytes that draw it

the bytes are left in the renderer for the caller to write in one go, and
are empty when neither a cell nor the cursor changed.

| Parameter | |
| :--- | :--- |
| `r` | the renderer |
| `b` | the frame |
| `cur` | where the cursor should show |

