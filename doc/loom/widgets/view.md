[loom](../README.md) / [widgets](README.md) / **view**

# loom.widgets.view

a scrollable view of text, as a diff or a log, each line tinted by the caller

the view reads the caller's bytes in place, splitting lines at each line
feed every frame, so its cost is linear in the text. while it holds the
focus the arrows, page keys, home and end scroll it, and left and right
scroll it sideways for lines wider than the view. a tab advances to the
next multiple of four columns and other control bytes show as nothing.

Source: [`src/widgets/view.mach`](../../../src/widgets/view.mach)

Uses types from [`loom.core.cell`](../core/cell.md), [`loom.core.theme`](../core/theme.md), [`loom.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Tint`](#tint) | `rec` | how the caller styles each line |

| Functions | |
| :--- | :--- |
| [`lines`](#lines) | the lines in n bytes, a final line without a line feed counted |
| [`view`](#view) | a scrollable view of text |

---

## Types

### Tint

```mach
pub rec Tint {
    self:  ptr;
    style: fun(ptr, *loom.core.theme.Theme, *u8, usize) loom.core.cell.Style;
}
```

how the caller styles each line

| Field | Type | |
| :--- | :--- | :--- |
| `self` | `ptr` | the caller's value |
| `style` | `fun(ptr, *loom.core.theme.Theme, *u8, usize) loom.core.cell.Style` | the style of a line, from the theme and its bytes |

## Functions

### lines

```mach
pub fun lines(s: *u8, n: usize) usize
```

the lines in n bytes, a final line without a line feed counted

| Parameter | |
| :--- | :--- |
| `s` | the text |
| `n` | its length |
| **returns** | the line count |

### view

```mach
pub fun view(u: *loom.core.ui.Ui, key: str, s: *u8, n: usize, tint: *Tint, h: loom.core.ui.Size) loom.core.ui.Response
```

a scrollable view of text

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the view's id |
| `s` | the text |
| `n` | its length in bytes |
| `tint` | the line styles, or nil for body text |
| `h` | the view's height |
| **returns** | the response |

