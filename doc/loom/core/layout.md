[loom](../README.md) / [core](README.md) / **layout**

# loom.core.layout

layout: where the next widget goes

the ui keeps a stack of frames. a widget asks next for a rect of a size per
axis and the top frame places it and moves its pen. a size is cells, fill
to take the rest or frac for a share of the frame. fill is greedy, so in a
row it belongs last, and shares split a frame in proportion. row and column
open a frame inside the current one over the space left, inset opens a
column inside padding, and end closes either and advances the parent by
what its items used. put pins the next rect, and size, width and height
override the next widget's own sizes. everything is in cells.

Source: [`src/core/layout.mach`](../../../src/core/layout.mach)

Uses types from [`loom.core.geom`](geom.md), [`loom.core.ui`](ui.md).

| Functions | |
| :--- | :--- |
| [`cells`](#cells) | a fixed size |
| [`fill`](#fill) | the rest of the frame |
| [`fill_min`](#fill_min) | the rest of the frame, needing at least least cells |
| [`frac`](#frac) | a share of the frame from 0 to 1, so frac(0.5) twice splits a row in two |
| [`next`](#next) | the rect for the next widget |
| [`put`](#put) | pin the rect the next widget takes, outside the flow |
| [`size`](#size) | override the next widget's own sizes |
| [`width`](#width) | override the next widget's own width, keeping its height |
| [`height`](#height) | override the next widget's own height, keeping its width |
| [`avail`](#avail) | the space left in the current frame |
| [`space`](#space) | leave n cells of space along the current axis |
| [`push`](#push) | open a frame over r, as a container does over its content box |
| [`pop`](#pop) | close a frame opened by push |
| [`row`](#row) | place the items until end side by side, with gap cells between them |
| [`column`](#column) | place the items until end one under another, with gap rows between them |
| [`inset`](#inset) | place the items until end in a column inside padding over the space left |
| [`end`](#end) | close a row, column or inset and advance the parent past what it took |

---

## Functions

### cells

```mach
pub fun cells(n: i32) loom.core.ui.Size
```

a fixed size

| Parameter | |
| :--- | :--- |
| `n` | cells |
| **returns** | the size |

### fill

```mach
pub fun fill() loom.core.ui.Size
```

the rest of the frame

| Parameter | |
| :--- | :--- |
| **returns** | the size |

### fill_min

```mach
pub fun fill_min(least: i32) loom.core.ui.Size
```

the rest of the frame, needing at least least cells

| Parameter | |
| :--- | :--- |
| `least` | the least its content needs |
| **returns** | the size |

### frac

```mach
pub fun frac(f: f32) loom.core.ui.Size
```

a share of the frame from 0 to 1, so frac(0.5) twice splits a row in two

| Parameter | |
| :--- | :--- |
| `f` | the share |
| **returns** | the size |

### next

```mach
pub fun next(u: *loom.core.ui.Ui, w: loom.core.ui.Size, h: loom.core.ui.Size) loom.core.geom.Rect
```

the rect for the next widget

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `w` | the widget's own width |
| `h` | the widget's own height |
| **returns** | where it goes |

### put

```mach
pub fun put(u: *loom.core.ui.Ui, r: loom.core.geom.Rect)
```

pin the rect the next widget takes, outside the flow

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `r` | the rect |

### size

```mach
pub fun size(u: *loom.core.ui.Ui, w: loom.core.ui.Size, h: loom.core.ui.Size)
```

override the next widget's own sizes

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `w` | the width to take |
| `h` | the height to take |

### width

```mach
pub fun width(u: *loom.core.ui.Ui, w: loom.core.ui.Size)
```

override the next widget's own width, keeping its height

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `w` | the width to take |

### height

```mach
pub fun height(u: *loom.core.ui.Ui, h: loom.core.ui.Size)
```

override the next widget's own height, keeping its width

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `h` | the height to take |

### avail

```mach
pub fun avail(u: *loom.core.ui.Ui) loom.core.geom.Rect
```

the space left in the current frame

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| **returns** | the rect from the pen to the frame's end |

### space

```mach
pub fun space(u: *loom.core.ui.Ui, n: i32)
```

leave n cells of space along the current axis

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `n` | the space |

### push

```mach
pub fun push(u: *loom.core.ui.Ui, r: loom.core.geom.Rect, axis: loom.core.ui.Axis, gap: i32)
```

open a frame over r, as a container does over its content box

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `r` | the content box |
| `axis` | the direction items advance in |
| `gap` | cells between items |

### pop

```mach
pub fun pop(u: *loom.core.ui.Ui) loom.core.geom.Rect
```

close a frame opened by push

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| **returns** | the columns and rows its items used |

### row

```mach
pub fun row(u: *loom.core.ui.Ui, gap: i32)
```

place the items until end side by side, with gap cells between them

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `gap` | cells between items |

### column

```mach
pub fun column(u: *loom.core.ui.Ui, gap: i32)
```

place the items until end one under another, with gap rows between them

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `gap` | rows between items |

### inset

```mach
pub fun inset(u: *loom.core.ui.Ui, e: loom.core.geom.Edges)
```

place the items until end in a column inside padding over the space left

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `e` | the padding |

### end

```mach
pub fun end(u: *loom.core.ui.Ui)
```

close a row, column or inset and advance the parent past what it took

a row takes the rows its tallest item used across the whole frame, a
column or an inset the rows its items used, and an inset its padding too.

| Parameter | |
| :--- | :--- |
| `u` | the ui |

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `Size` | `tag` | [`loom.core.ui.Size`](ui.md#size) | a size a widget asks the layout for along one axis |
| `Axis` | `tag` | [`loom.core.ui.Axis`](ui.md#axis) | the direction a layout frame places items in |
| `Frame` | `rec` | [`loom.core.ui.Frame`](ui.md#frame) | one level of layout: a content box and a pen moving through it |

