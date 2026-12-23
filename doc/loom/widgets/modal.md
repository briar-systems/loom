[loom](../README.md) / [widgets](README.md) / **modal**

# loom.widgets.modal

a modal: a titled box over everything, holding the keyboard while open

a modal opens a layer, so the keys go only to the widgets inside it from
the frame after it opens and come back to where they were when it stops
being drawn. it is open while the caller draws it: the caller keeps the
flag. escape inside it reports dismissed.

Source: [`src/widgets/modal.mach`](../../../src/widgets/modal.mach)

Uses types from [`loom.core.geom`](../core/geom.md), [`loom.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Modal`](#modal) | `rec` | an open modal, handed back to end |

| Functions | |
| :--- | :--- |
| [`begin`](#begin) | open a modal of a size centered on the terminal, closed with end |
| [`begin_at`](#begin_at) | open a modal over a rect of the caller's choosing, as a menu beside the pointer is |
| [`dismissed`](#dismissed) | whether escape was pressed inside the modal, taking it |
| [`outside`](#outside) | whether a button was pressed outside the modal's box, taking the press |
| [`end`](#end) | close a modal begin opened |

---

## Types

### Modal

```mach
pub rec Modal {
    id:    u64;
    rect:  loom.core.geom.Rect;
    inner: loom.core.geom.Rect;
    under: u64;
}
```

an open modal, handed back to end

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the modal's id, its layer's key |
| `rect` | `loom.core.geom.Rect` | the box |
| `inner` | `loom.core.geom.Rect` | the content box inside its lines |
| `under` | `u64` | the layer it opened over |

## Functions

### begin

```mach
pub fun begin(u: *loom.core.ui.Ui, key: str, title: str, w: i32, h: i32) Modal
```

open a modal of a size centered on the terminal, closed with end

the size is held inside the terminal, so a small terminal shows a smaller box.

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the modal's id |
| `title` | the title in its top edge, or nil |
| `w` | columns, the lines counted |
| `h` | rows, the lines counted |
| **returns** | the open modal, its column of content open |

### begin_at

```mach
pub fun begin_at(u: *loom.core.ui.Ui, key: str, title: str, rect: loom.core.geom.Rect) Modal
```

open a modal over a rect of the caller's choosing, as a menu beside the pointer is

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the modal's id |
| `title` | the title in its top edge, or nil |
| `rect` | the box, its lines counted |
| **returns** | the open modal, its column of content open |

### dismissed

```mach
pub fun dismissed(u: *loom.core.ui.Ui) bool
```

whether escape was pressed inside the modal, taking it

| Parameter | |
| :--- | :--- |
| `u` | the ui the modal is in |
| **returns** | it was pressed |

### outside

```mach
pub fun outside(u: *loom.core.ui.Ui, m: Modal) bool
```

whether a button was pressed outside the modal's box, taking the press

| Parameter | |
| :--- | :--- |
| `u` | the ui the modal is in |
| `m` | the modal |
| **returns** | it was pressed |

### end

```mach
pub fun end(u: *loom.core.ui.Ui, m: Modal)
```

close a modal begin opened

| Parameter | |
| :--- | :--- |
| `u` | the ui the modal is in |
| `m` | the modal |

