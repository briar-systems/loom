[loom](../README.md) / [widgets](README.md) / **panel**

# loom.widgets.panel

a panel: a titled box holding a column of widgets

a panel takes the next rect of the flow, all the room left unless a size
override or a pinned rect says otherwise. its box is drawn in the accent
while a widget inside it holds the focus.

Source: [`src/widgets/panel.mach`](../../../src/widgets/panel.mach)

Uses types from [`loom.core.geom`](../core/geom.md), [`loom.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Panel`](#panel) | `rec` | an open panel, handed back to end_panel |

| Functions | |
| :--- | :--- |
| [`begin_panel`](#begin_panel) | open a panel with a column inside its box, closed with end_panel |
| [`end_panel`](#end_panel) | close a panel, drawing its box in the accent when a widget inside holds the focus |

---

## Types

### Panel

```mach
pub rec Panel {
    rect:  loom.core.geom.Rect;
    title: str;
    stops: usize;
}
```

an open panel, handed back to end_panel

| Field | Type | |
| :--- | :--- | :--- |
| `rect` | `loom.core.geom.Rect` | the panel's outer rect |
| `title` | `str` | its title |
| `stops` | `usize` | the tab stops made before it opened |

## Functions

### begin_panel

```mach
pub fun begin_panel(u: *loom.core.ui.Ui, title: str) Panel
```

open a panel with a column inside its box, closed with end_panel

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `title` | the title in its top edge, or nil |
| **returns** | the open panel |

### end_panel

```mach
pub fun end_panel(u: *loom.core.ui.Ui, p: Panel)
```

close a panel, drawing its box in the accent when a widget inside holds the focus

| Parameter | |
| :--- | :--- |
| `u` | the ui the panel is in |
| `p` | the panel begin_panel opened |

