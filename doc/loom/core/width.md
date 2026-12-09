[loom](../README.md) / [core](README.md) / **width**

# loom.core.width

display width: how many terminal cells a code point or a run of utf-8 takes

east asian wide and fullwidth characters take two cells, combining marks,
format characters and joining jamo take none, and the rest take one, by the
tables in loom.core.width.table that tools/width.py generates from the
unicode character database. controls take none here: a cell never holds one.

Source: [`src/core/width.mach`](../../../src/core/width.mach)

| Functions | |
| :--- | :--- |
| [`is_control`](#is_control) | whether a code point is a control, C0, DEL or C1 |
| [`of`](#of) | the cells a code point takes |
| [`text`](#text) | the cells n bytes of utf-8 take, a malformed byte counting one as the replacement character it is drawn as |

---

## Functions

### is_control

```mach
pub fun is_control(cp: u32) bool
```

whether a code point is a control, C0, DEL or C1

| Parameter | |
| :--- | :--- |
| `cp` | the code point |
| **returns** | it is a control |

### of

```mach
pub fun of(cp: u32) u8
```

the cells a code point takes

| Parameter | |
| :--- | :--- |
| `cp` | the code point |
| **returns** | 0, 1 or 2 |

### text

```mach
pub fun text(s: *u8, n: usize) i32
```

the cells n bytes of utf-8 take, a malformed byte counting one as the
replacement character it is drawn as

| Parameter | |
| :--- | :--- |
| `s` | the text |
| `n` | how many bytes |
| **returns** | the cells |

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `UNICODE` | `val` | [`loom.core.width.table.UNICODE`](width/table.md#constants) | the unicode version the tables follow |

