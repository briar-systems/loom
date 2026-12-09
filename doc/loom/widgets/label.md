[loom](../README.md) / [widgets](README.md) / **label**

# loom.widgets.label

labels: one row of text, quiet hints and full-width bars

Source: [`src/widgets/label.mach`](../../../src/widgets/label.mach)

Uses types from [`loom.core.cell`](../core/cell.md), [`loom.core.geom`](../core/geom.md), [`loom.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Hint`](#hint) | `rec` | one key and what it does, for a key-help bar |

| Functions | |
| :--- | :--- |
| [`label`](#label) | one row of body text as wide as the frame, cut with an ellipsis |
| [`label_styled`](#label_styled) | one row of text in a style |
| [`hint`](#hint-1) | one row of quiet text, as a description or a hint |
| [`bar`](#bar) | a full-width bar of one row, as a status line |
| [`keys`](#keys) | a full-width key-help bar: each key's name in the accent, then what it does |

---

## Types

### Hint

```mach
pub rec Hint {
    key:   str;
    label: str;
}
```

one key and what it does, for a key-help bar

| Field | Type | |
| :--- | :--- | :--- |
| `key` | `str` | the key's name, as "enter" or "^s" |
| `label` | `str` | what it does |

## Functions

### label

```mach
pub fun label(u: *loom.core.ui.Ui, s: str) loom.core.geom.Rect
```

one row of body text as wide as the frame, cut with an ellipsis

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `s` | the text |
| **returns** | the rect it took |

### label_styled

```mach
pub fun label_styled(u: *loom.core.ui.Ui, s: str, st: loom.core.cell.Style) loom.core.geom.Rect
```

one row of text in a style

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `s` | the text |
| `st` | the style |
| **returns** | the rect it took |

### hint

```mach
pub fun hint(u: *loom.core.ui.Ui, s: str) loom.core.geom.Rect
```

one row of quiet text, as a description or a hint

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `s` | the text |
| **returns** | the rect it took |

### bar

```mach
pub fun bar(u: *loom.core.ui.Ui, s: str) loom.core.geom.Rect
```

a full-width bar of one row, as a status line

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `s` | the text, after one cell of margin |
| **returns** | the rect it took |

### keys

```mach
pub fun keys(u: *loom.core.ui.Ui, hints: *Hint, n: usize) loom.core.geom.Rect
```

a full-width key-help bar: each key's name in the accent, then what it does

hints that do not fit are left off the end.

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `hints` | the hints |
| `n` | how many |
| **returns** | the rect it took |

