[loom](../README.md) / [widgets](README.md) / **confirm**

# loom.widgets.confirm

a yes or no question in a modal

the caller draws the dialog while its flag is set. a question too long for one line is
set on several, broken at its blanks, so all of it is read before it is answered. y or n answer at once,
the arrows and tab move between the two buttons, enter answers with the one
lit, and escape answers no. no is lit when the dialog opens, so a stray
enter never confirms.

Source: [`src/widgets/confirm.mach`](../../../src/widgets/confirm.mach)

Uses types from [`loom.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Answer`](#answer) | `tag` | what the dialog got this frame |

| Functions | |
| :--- | :--- |
| [`confirm`](#confirm) | a yes or no question while open is set, clearing open on an answer |

---

## Types

### Answer

```mach
pub tag Answer: u8 {
    undecided;
    yes;
    no;
}
```

what the dialog got this frame

| Case | Payload | |
| :--- | :--- | :--- |
| `undecided` |  | no answer yet |
| `yes` |  | confirmed |
| `no` |  | declined or dismissed |

## Functions

### confirm

```mach
pub fun confirm(u: *loom.core.ui.Ui, key: str, title: str, message: str, open: *bool) Answer
```

a yes or no question while open is set, clearing open on an answer

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the dialog's id |
| `title` | its title |
| `message` | the question |
| `open` | whether it is open, cleared when it answers |
| **returns** | the answer this frame |

