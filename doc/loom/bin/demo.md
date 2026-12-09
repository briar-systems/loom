[loom](../README.md) / [bin](README.md) / **demo**

# loom.bin.demo

loom's demo: a mock of an interactive manifest editor using every widget

the left panel is a tree of manifest sections, the right a table of the
selected section's settings. enter edits a setting: a text field with
completion, a picker for a fixed set of choices, or a toggle. r resets a
setting after a confirm, v shows the edits as a diff, tab moves between the
panels and q or ctrl-c quits, asking first when there are edits. the status
line shows the command line that would make the selected setting. pass
--ascii to draw with ascii lines.

Source: [`src/bin/demo.mach`](../../../src/bin/demo.mach)

Uses types from [`loom.widgets.field`](../widgets/field.md).

| Type | | |
| :--- | :--- | :--- |
| [`App`](#app) | `rec` | the demo's whole state |

---

## Types

### App

```mach
pub rec App {
    entries:   [48]Entry;
    nentries:  usize;
    sections:  [24]Section;
    nsect:     usize;
    section:   u64;
    row:       usize;
    editing:   bool;
    draft:     [64]u8;
    text:      loom.widgets.field.Text;
    picking:   bool;
    choice:    usize;
    resetting: bool;
    quitting:  bool;
    diffing:   bool;
    diff:      [8192]u8;
    ndiff:     usize;
    quit:      bool;
    status:    Line;
}
```

the demo's whole state

| Field | Type | |
| :--- | :--- | :--- |
| `entries` | `[48]Entry` | the settings |
| `nentries` | `usize` | how many |
| `sections` | `[24]Section` | the sections |
| `nsect` | `usize` | how many |
| `section` | `u64` | the selected section's key |
| `row` | `usize` | the selected setting's row |
| `editing` | `bool` | the edit dialog is open |
| `draft` | `[64]u8` | the edit dialog's bytes |
| `text` | `loom.widgets.field.Text` | the text over draft |
| `picking` | `bool` | the picker is open |
| `choice` | `usize` | the picker's choice |
| `resetting` | `bool` | the reset dialog is open |
| `quitting` | `bool` | the quit dialog is open |
| `diffing` | `bool` | the diff is open |
| `diff` | `[8192]u8` | the diff's bytes |
| `ndiff` | `usize` | bytes of diff |
| `quit` | `bool` | the loop ends after this frame |
| `status` | `Line` | the last thing done |

