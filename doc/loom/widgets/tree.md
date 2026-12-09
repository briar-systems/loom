[loom](../README.md) / [widgets](README.md) / **tree**

# loom.widgets.tree

a tree over a caller's data, read lazily through a source, on rows

the tree copies and allocates nothing of the data. each frame it walks the
open nodes depth first through the source to count the rows and find the
selection, then walks again drawing only the rows inside the viewport. a
node is open while the state store holds a pinned entry for it, so a node
stays open while an ancestor is collapsed. the cost of a frame is linear in
the children of open nodes, never in the whole data.

up and down move the selection, right opens a group or steps into it, left
closes it or steps out to its parent, and enter opens or closes a group and
activates a leaf. right on a leaf and left on a closed node at the top have
nothing to do in the tree and are left untaken, so a host moves between its
panes on them as a file browser does.

Source: [`src/widgets/tree.mach`](../../../src/widgets/tree.mach)

Uses types from [`loom.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Node`](#node) | `rec` | one node as the source reports it |
| [`Source`](#source) | `rec` | the data a tree reads, through two calls on the caller's own value |

| Functions | |
| :--- | :--- |
| [`is_open`](#is_open) | whether a node of a tree is open |
| [`set_open`](#set_open) | open or close a node of a tree |
| [`view`](#view) | a tree view of a source's nodes, with one selected |

---

## Types

### Node

```mach
pub rec Node {
    key:   u64;
    label: str;
    leaf:  bool;
}
```

one node as the source reports it

| Field | Type | |
| :--- | :--- | :--- |
| `key` | `u64` | the node's key, unique in the tree and never 0, the root's |
| `label` | `str` | the text shown |
| `leaf` | `bool` | it has no children |

### Source

```mach
pub rec Source {
    self:  ptr;
    count: fun(ptr, u64) usize;
    child: fun(ptr, u64, usize) Node;
}
```

the data a tree reads, through two calls on the caller's own value

| Field | Type | |
| :--- | :--- | :--- |
| `self` | `ptr` | the caller's value, handed to both calls |
| `count` | `fun(ptr, u64) usize` | the number of children of a node, 0 the root |
| `child` | `fun(ptr, u64, usize) Node` | a node's child at an index |

## Functions

### is_open

```mach
pub fun is_open(u: *loom.core.ui.Ui, tid: u64, key: u64) bool
```

whether a node of a tree is open

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `tid` | the tree's id, the id of its response |
| `key` | the node's key |
| **returns** | it is open |

### set_open

```mach
pub fun set_open(u: *loom.core.ui.Ui, tid: u64, key: u64, on: bool)
```

open or close a node of a tree

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `tid` | the tree's id |
| `key` | the node's key |
| `on` | open or close |

### view

```mach
pub fun view(u: *loom.core.ui.Ui, key: str, src: *Source, selected: *u64, h: loom.core.ui.Size) loom.core.ui.Response
```

a tree view of a source's nodes, with one selected

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the tree's id |
| `src` | the data |
| `selected` | the selected node's key, 0 for none |
| `h` | the viewport's height |
| **returns** | the response: changed when the selection moved, activated on enter over a leaf |

