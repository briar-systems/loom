[loom](../README.md) / [core](README.md) / **width**

# loom.core.width

display width: how many terminal cells a code point, a character or a run of utf-8 takes

east asian wide and fullwidth characters take two cells, combining marks,
format characters and joining jamo take none, and the rest take one, by the
tables in loom.core.width.table that tools/width.py generates from the
unicode character database. controls take none here: a cell never holds one.

what a reader sees as one character can be several code points: a letter and
its marks, a flag, or an emoji with a skin tone or joined from others. next
finds where it ends and its cells, and whatever measures, draws or edits text
goes by it, so all of them agree.

terminals do not agree on every emoji. one may draw a family as one emoji and
another as four. such a character is given the cells the newer ones draw it in,
and says how far another may, so that the renderer can put right what follows.

Source: [`src/core/width.mach`](../../../src/core/width.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Char`](#char) | `rec` | what a reader sees as one character |

| Functions | |
| :--- | :--- |
| [`is_control`](#is_control) | whether a code point is a control, C0, DEL or C1 |
| [`of`](#of) | the cells a code point takes |
| [`is_picture`](#is_picture) | whether a code point is a picture, which a zero width joiner joins to others |
| [`next`](#next) | the character that n bytes of utf-8 start with |
| [`part`](#part) | the first part of a character: an emoji before what is joined to it, or all of one that has no parts |
| [`text`](#text) | the cells n bytes of utf-8 take, a malformed byte counting one as the replacement character it is drawn as |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `JOINER` | `u32` | `0x200D` | zero width joiner |

## Types

### Char

```mach
pub rec Char {
    len:   usize;
    width: u8;
    reach: u8;
}
```

what a reader sees as one character

| Field | Type | |
| :--- | :--- | :--- |
| `len` | `usize` | the bytes it takes, 0 only at the end of the text |
| `width` | `u8` | the cells it takes: 0 for a control or marks with nothing to combine with, 1 or 2. a tab is 1, as one is drawn as a space where nothing sets it further |
| `reach` | `u8` | the most cells a terminal may draw it in, 0 when all draw it in width |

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

### is_picture

```mach
pub fun is_picture(cp: u32) bool
```

whether a code point is a picture, which a zero width joiner joins to others

### next

```mach
pub fun next(s: *u8, n: usize) Char
```

the character that n bytes of utf-8 start with

a malformed byte is one of its own, of one cell, as the replacement character
it is drawn as.

| Parameter | |
| :--- | :--- |
| `s` | the text |
| `n` | how many bytes |
| **returns** | its bytes and cells |

### part

```mach
pub fun part(s: *u8, n: usize) usize
```

the first part of a character: an emoji before what is joined to it, or all of one that has no parts

| Parameter | |
| :--- | :--- |
| `s` | the character |
| `n` | its bytes |
| **returns** | the bytes of the part, its marks among them |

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

