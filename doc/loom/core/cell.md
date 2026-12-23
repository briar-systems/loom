[loom](../README.md) / [core](README.md) / **cell**

# loom.core.cell

cells: what one position of the terminal grid holds

a cell holds one character as utf-8 (a base and the marks combining with it, or
an emoji of several parts), how many columns it takes, and its style. a wide
character takes its own cell and the one after it, which holds no glyph and
a width of 0, so a renderer skips it and a writer over either half clears
the other.

Source: [`src/core/cell.mach`](../../../src/core/cell.mach)

Uses types from [`loom.core.color`](color.md).

| Type | | |
| :--- | :--- | :--- |
| [`Style`](#style) | `rec` | how a cell is drawn |
| [`Cell`](#cell) | `rec` | one position of the grid |

| Functions | |
| :--- | :--- |
| [`style`](#style-1) | a style of a foreground, a background and attributes |
| [`ink`](#ink) | a style that only sets the foreground |
| [`with`](#with) | a style with more attribute bits set |
| [`same_style`](#same_style) | whether two styles draw the same |
| [`blank`](#blank) | a space in a style |
| [`same`](#same) | whether two cells draw the same |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `BOLD` | `u8` | `1` | attribute bits, for Style.attrs |
| `DIM` | `u8` | `2` |  |
| `ITALIC` | `u8` | `4` |  |
| `UNDERLINE` | `u8` | `8` |  |
| `REVERSE` | `u8` | `16` |  |
| `STRIKE` | `u8` | `32` |  |
| `GLYPH` | `usize` | `40` | bytes of utf-8 a cell's character holds, room for the longest emoji, the marks past it dropped |

## Types

### Style

```mach
pub rec Style {
    fg:    loom.core.color.Color;
    bg:    loom.core.color.Color;
    attrs: u8;
}
```

how a cell is drawn

| Field | Type | |
| :--- | :--- | :--- |
| `fg` | `loom.core.color.Color` | the foreground |
| `bg` | `loom.core.color.Color` | the background |
| `attrs` | `u8` | attribute bits, BOLD and the rest |

### Cell

```mach
pub rec Cell {
    glyph: [GLYPH]u8;
    len:   u8;
    width: u8;
    reach: u8;
    style: Style;
}
```

one position of the grid

| Field | Type | |
| :--- | :--- | :--- |
| `glyph` | `[GLYPH]u8` | the character's utf-8, len bytes of it |
| `len` | `u8` | how many bytes of glyph hold it, 0 for the second half of a wide character |
| `width` | `u8` | columns it takes: 1, 2 for a wide character, 0 for a wide character's second half |
| `reach` | `u8` | the most columns a terminal may draw it in, 0 when all draw it in width |
| `style` | `Style` | how it is drawn |

## Functions

### style

```mach
pub fun style(fg: loom.core.color.Color, bg: loom.core.color.Color, attrs: u8) Style
```

a style of a foreground, a background and attributes

| Parameter | |
| :--- | :--- |
| `fg` | the foreground |
| `bg` | the background |
| `attrs` | attribute bits |
| **returns** | the style |

### ink

```mach
pub fun ink(fg: loom.core.color.Color) Style
```

a style that only sets the foreground

| Parameter | |
| :--- | :--- |
| `fg` | the foreground |
| **returns** | the style |

### with

```mach
pub fun with(s: Style, attrs: u8) Style
```

a style with more attribute bits set

| Parameter | |
| :--- | :--- |
| `s` | the style |
| `attrs` | the bits to add |
| **returns** | the style with them |

### same_style

```mach
pub fun same_style(a: Style, b: Style) bool
```

whether two styles draw the same

| Parameter | |
| :--- | :--- |
| `a` | one style |
| `b` | the other |
| **returns** | same colors and attributes |

### blank

```mach
pub fun blank(s: Style) Cell
```

a space in a style

| Parameter | |
| :--- | :--- |
| `s` | the style |
| **returns** | the cell |

### same

```mach
pub fun same(a: *Cell, b: *Cell) bool
```

whether two cells draw the same

| Parameter | |
| :--- | :--- |
| `a` | one cell |
| `b` | the other |
| **returns** | the same glyph, width and style |

