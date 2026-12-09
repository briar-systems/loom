[loom](../README.md) / [core](README.md) / **geom**

# loom.core.geom

geometry in cells: rects on the terminal grid and the arithmetic layout needs

x grows right and y grows down from the top-left cell at 0, 0. a rect with no
width or height is empty and holds no cell.

Source: [`src/core/geom.mach`](../../../src/core/geom.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Rect`](#rect) | `rec` | a rect of cells |
| [`Edges`](#edges) | `rec` | space inside a rect's edges |

| Functions | |
| :--- | :--- |
| [`rect`](#rect-1) | a rect from its corner and size |
| [`edges`](#edges-1) | the same space on every edge |
| [`min`](#min) | the smaller of two integers |
| [`max`](#max) | the larger of two integers |
| [`clamp`](#clamp) | v held between lo and hi, lo winning when they cross |
| [`empty`](#empty) | whether a rect holds no cell |
| [`contains`](#contains) | whether a cell lies in a rect |
| [`intersect`](#intersect) | the cells two rects share |
| [`pad`](#pad) | a rect shrunk by edges, never below empty |
| [`inset`](#inset) | a rect shrunk by n cells on every edge |
| [`centered`](#centered) | a w by h rect centred in another, cut to fit it |
| [`cut_left`](#cut_left) | cut n columns off the left of a rect |
| [`cut_right`](#cut_right) | cut n columns off the right of a rect |
| [`cut_top`](#cut_top) | cut n rows off the top of a rect |
| [`cut_bottom`](#cut_bottom) | cut n rows off the bottom of a rect |

---

## Types

### Rect

```mach
pub rec Rect {
    x: i32;
    y: i32;
    w: i32;
    h: i32;
}
```

a rect of cells

| Field | Type | |
| :--- | :--- | :--- |
| `x` | `i32` | the left column |
| `y` | `i32` | the top row |
| `w` | `i32` | columns across |
| `h` | `i32` | rows down |

### Edges

```mach
pub rec Edges {
    top:    i32;
    right:  i32;
    bottom: i32;
    left:   i32;
}
```

space inside a rect's edges

| Field | Type | |
| :--- | :--- | :--- |
| `top` | `i32` | rows off the top |
| `right` | `i32` | columns off the right |
| `bottom` | `i32` | rows off the bottom |
| `left` | `i32` | columns off the left |

## Functions

### rect

```mach
pub fun rect(x: i32, y: i32, w: i32, h: i32) Rect
```

a rect from its corner and size

| Parameter | |
| :--- | :--- |
| `x` | the left column |
| `y` | the top row |
| `w` | columns across |
| `h` | rows down |
| **returns** | the rect |

### edges

```mach
pub fun edges(n: i32) Edges
```

the same space on every edge

| Parameter | |
| :--- | :--- |
| `n` | cells off each edge |
| **returns** | the edges |

### min

```mach
pub fun min(a: i32, b: i32) i32
```

the smaller of two integers

### max

```mach
pub fun max(a: i32, b: i32) i32
```

the larger of two integers

### clamp

```mach
pub fun clamp(v: i32, lo: i32, hi: i32) i32
```

v held between lo and hi, lo winning when they cross

| Parameter | |
| :--- | :--- |
| `v` | the value |
| `lo` | the floor |
| `hi` | the ceiling |
| **returns** | v clamped |

### empty

```mach
pub fun empty(r: Rect) bool
```

whether a rect holds no cell

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| **returns** | its width or height is not positive |

### contains

```mach
pub fun contains(r: Rect, x: i32, y: i32) bool
```

whether a cell lies in a rect

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| `x` | the cell's column |
| `y` | the cell's row |
| **returns** | it lies inside |

### intersect

```mach
pub fun intersect(a: Rect, b: Rect) Rect
```

the cells two rects share

| Parameter | |
| :--- | :--- |
| `a` | one rect |
| `b` | the other |
| **returns** | their overlap, empty at a's corner when they do not meet |

### pad

```mach
pub fun pad(r: Rect, e: Edges) Rect
```

a rect shrunk by edges, never below empty

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| `e` | the space to take off each edge |
| **returns** | what is left inside |

### inset

```mach
pub fun inset(r: Rect, n: i32) Rect
```

a rect shrunk by n cells on every edge

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| `n` | cells off each edge |
| **returns** | what is left inside |

### centered

```mach
pub fun centered(outer: Rect, w: i32, h: i32) Rect
```

a w by h rect centred in another, cut to fit it

| Parameter | |
| :--- | :--- |
| `outer` | the rect to centre in |
| `w` | columns across |
| `h` | rows down |
| **returns** | the centred rect |

### cut_left

```mach
pub fun cut_left(r: *Rect, n: i32) Rect
```

cut n columns off the left of a rect

| Parameter | |
| :--- | :--- |
| `r` | the rect, left with what remains |
| `n` | columns to cut, held to its width |
| **returns** | the columns cut |

### cut_right

```mach
pub fun cut_right(r: *Rect, n: i32) Rect
```

cut n columns off the right of a rect

| Parameter | |
| :--- | :--- |
| `r` | the rect, left with what remains |
| `n` | columns to cut, held to its width |
| **returns** | the columns cut |

### cut_top

```mach
pub fun cut_top(r: *Rect, n: i32) Rect
```

cut n rows off the top of a rect

| Parameter | |
| :--- | :--- |
| `r` | the rect, left with what remains |
| `n` | rows to cut, held to its height |
| **returns** | the rows cut |

### cut_bottom

```mach
pub fun cut_bottom(r: *Rect, n: i32) Rect
```

cut n rows off the bottom of a rect

| Parameter | |
| :--- | :--- |
| `r` | the rect, left with what remains |
| `n` | rows to cut, held to its height |
| **returns** | the rows cut |

