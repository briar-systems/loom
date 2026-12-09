[loom](../README.md) / [widgets](README.md) / **picker**

# loom.widgets.picker

a popup picker: one of a list of options, narrowed by typing

the caller draws the picker while its flag is set. typing narrows the list
to the options holding the typed text, any case, backspace widens it, the
arrows and page keys move the selection, enter chooses and escape closes
without choosing. the selection starts on the current choice. a checklist
is the same popup that stays open on enter, its text and selection kept, so
a caller toggles one option after another and escape is done.

Source: [`src/widgets/picker.mach`](../../../src/widgets/picker.mach)

Uses types from [`loom.core.ui`](../core/ui.md).

| Functions | |
| :--- | :--- |
| [`matches`](#matches) | whether an option holds the narrowing text, any case |
| [`picker`](#picker) | a popup list of options while open is set, clearing open when it closes |
| [`checklist`](#checklist) | a popup list of options that stays open on enter while open is set, for toggling one after another |

---

## Functions

### matches

```mach
pub fun matches(s: str, f: *u8, n: usize) bool
```

whether an option holds the narrowing text, any case

| Parameter | |
| :--- | :--- |
| `s` | the option |
| `f` | the text |
| `n` | its length |
| **returns** | it holds it, always for no text |

### picker

```mach
pub fun picker(u: *loom.core.ui.Ui, key: str, title: str, options: *str, n: usize, choice: *usize, open: *bool) loom.core.ui.Response
```

a popup list of options while open is set, clearing open when it closes

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the picker's id |
| `title` | its title |
| `options` | the options |
| `n` | how many |
| `choice` | the chosen option, set when one is chosen |
| `open` | whether it is open, cleared when it closes |
| **returns** | the response: activated when an option was chosen, changed when the choice changed |

### checklist

```mach
pub fun checklist(u: *loom.core.ui.Ui, key: str, title: str, options: *str, n: usize, choice: *usize, open: *bool) loom.core.ui.Response
```

a popup list of options that stays open on enter while open is set, for toggling one after another

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the checklist's id |
| `title` | its title |
| `options` | the options, which the caller may relabel between frames |
| `n` | how many |
| `choice` | the option enter was pressed on, set each time |
| `open` | whether it is open, cleared when escape closes it |
| **returns** | the response: activated on each enter, the narrowing text and selection kept |

