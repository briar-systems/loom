[loom](../README.md) / [widgets](README.md) / **field**

# loom.widgets.field

a single-line text field with completion

the field edits a caller's byte buffer in place and keeps its caret and
scroll in the state store. while it holds the focus it reads every key: a
plain character types, the arrows, home and end move, backspace and delete
erase, and the readline keys work (ctrl-e, ctrl-b, ctrl-f, ctrl-d, ctrl-u, ctrl-k,
ctrl-w). control or alt with backspace or delete takes a word, and control with left or
right moves by one. a bracketed paste inserts with its line breaks dropped. enter activates.
keys it does not use, escape among them, are left for the app.

completion reads candidates through a source. tab completes the longest
prefix the candidates share, then cycles through them, and while the caret
is at the end the rest of the first candidate shows faint after it. with no
candidate, tab is left to move the focus.

Source: [`src/widgets/field.mach`](../../../src/widgets/field.mach)

Uses types from [`loom.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Text`](#text) | `rec` | a caller's text: bytes, how many are used, and room |
| [`Complete`](#complete) | `rec` | the candidates a field completes from, through two calls on the caller's own value |

| Functions | |
| :--- | :--- |
| [`text`](#text-1) | a text over a caller's buffer, holding the str it starts with |
| [`select_all`](#select_all) | have a text's field select all of it, so typing replaces what it starts with |
| [`set`](#set) | replace a text's bytes, cut at a code point to fit |
| [`prev`](#prev) | the offset of the character before i, as a reader sees characters |
| [`next`](#next) | the offset of the character after i, as a reader sees characters |
| [`insert`](#insert) | insert bytes at an offset when they fit whole |
| [`remove`](#remove) | remove the bytes from lo up to hi |
| [`field`](#field) | a single-line text field over a caller's text |

---

## Types

### Text

```mach
pub rec Text {
    data: *u8;
    len:  usize;
    cap:  usize;
    all:  bool;
}
```

a caller's text: bytes, how many are used, and room

the field keeps data[len] a zero byte, so the text also reads as a str, and
so holds at most cap - 1 bytes.

| Field | Type | |
| :--- | :--- | :--- |
| `data` | `*u8` | the bytes |
| `len` | `usize` | bytes used |
| `cap` | `usize` | bytes of room, the zero byte counted |
| `all` | `bool` | the field selects the whole text when it next draws, as select_all asks |

### Complete

```mach
pub rec Complete {
    self:  ptr;
    count: fun(ptr, *u8, usize) usize;
    item:  fun(ptr, *u8, usize, usize) str;
}
```

the candidates a field completes from, through two calls on the caller's own value

| Field | Type | |
| :--- | :--- | :--- |
| `self` | `ptr` | the caller's value, handed to both calls |
| `count` | `fun(ptr, *u8, usize) usize` | how many candidates complete the given bytes |
| `item` | `fun(ptr, *u8, usize, usize) str` | the candidate at an index for the given bytes |

## Functions

### text

```mach
pub fun text(data: *u8, cap: usize, s: str) Text
```

a text over a caller's buffer, holding the str it starts with

| Parameter | |
| :--- | :--- |
| `data` | the buffer |
| `cap` | its size in bytes |
| `s` | the starting text, or nil, cut to fit |
| **returns** | the text |

### select_all

```mach
pub fun select_all(t: *Text)
```

have a text's field select all of it, so typing replaces what it starts with

### set

```mach
pub fun set(t: *Text, s: *u8, n: usize)
```

replace a text's bytes, cut at a code point to fit

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `s` | the bytes |
| `n` | how many |

### prev

```mach
pub fun prev(t: *Text, i: usize) usize
```

the offset of the character before i, as a reader sees characters

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `i` | an offset |
| **returns** | the start of the character before it, 0 at the start |

### next

```mach
pub fun next(t: *Text, i: usize) usize
```

the offset of the character after i, as a reader sees characters

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `i` | an offset |
| **returns** | the start of the character after it, len at the end |

### insert

```mach
pub fun insert(t: *Text, at: usize, s: *u8, n: usize) bool
```

insert bytes at an offset when they fit whole

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `at` | the offset |
| `s` | the bytes |
| `n` | how many |
| **returns** | whether they fit |

### remove

```mach
pub fun remove(t: *Text, lo: usize, hi: usize)
```

remove the bytes from lo up to hi

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `lo` | the first offset removed |
| `hi` | the offset after the last removed |

### field

```mach
pub fun field(u: *loom.core.ui.Ui, key: str, t: *Text, hint: str, c: *Complete) loom.core.ui.Response
```

a single-line text field over a caller's text

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the field's id |
| `t` | the text it edits |
| `hint` | faint text shown while it is empty, or nil |
| `c` | the candidates tab completes from, or nil for none |
| **returns** | the response: changed when the text changed, activated on enter |

