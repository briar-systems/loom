[loom](../README.md) / [lib](README.md) / **loom**

# loom.lib.loom

loom: an immediate-mode terminal ui toolkit

loom.core holds the base definitions every widget is built from, and
loom.widgets the widgets, one module each.

Source: [`src/lib/loom.mach`](../../../src/lib/loom.mach)

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `VERSION` | `str` | `$mach.project.version` | the library version |

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `core` | `module` | [`loom.core`](../core.md) | the core: geometry, color, width, cells, rendering, input, the session and the ui |
| `widgets` | `module` | [`loom.widgets`](../widgets.md) | the widgets, one module each, built on loom.core alone |

