[loom](../README.md) / [widgets](README.md) / **paint**

# loom.widgets.paint

shared drawing for the widgets: scroll bars and the probe tests drive frames with

Source: [`src/widgets/paint.mach`](../../../src/widgets/paint.mach)

Uses types from [`loom.core.geom`](../core/geom.md), [`loom.core.ui`](../core/ui.md).

| Functions | |
| :--- | :--- |
| [`scrollbar`](#scrollbar) | a vertical scroll bar down a column: a shaded track and a solid thumb |

---

## Functions

### scrollbar

```mach
pub fun scrollbar(u: *loom.core.ui.Ui, r: loom.core.geom.Rect, total: usize, first: usize, shown: usize)
```

a vertical scroll bar down a column: a shaded track and a solid thumb

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `r` | the column, one cell wide |
| `total` | rows in all |
| `first` | the first row shown |
| `shown` | rows shown at once |

