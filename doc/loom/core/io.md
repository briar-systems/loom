[loom](../README.md) / [core](README.md) / **io**

# loom.core.io

the host contract: what a frame reads in and what it hands back

a session (loom.core.session) fills an Input from the terminal before each
frame, and any other host may fill one itself: from a test, a recording or a
terminal of its own. keys are decoded presses, a character as its code point
and every other key as a KEY_ code above the last code point, so the two
never collide. the Output says where the cursor belongs and whether another
frame is wanted at once.

Source: [`src/core/io.mach`](../../../src/core/io.mach)

Uses types from [`loom.core.render`](render.md).

| Type | | |
| :--- | :--- | :--- |
| [`Key`](#key) | `rec` | one key press |
| [`Input`](#input) | `rec` | what the host gathered since the last frame |
| [`Output`](#output) | `rec` | what the frame asks of the host |

| Functions | |
| :--- | :--- |
| [`f`](#f) | the code of function key n |
| [`is_char`](#is_char) | whether a key is a character rather than a KEY_ code |
| [`is_text`](#is_text) | whether a key types its character: a character with no ctrl or alt held |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `MOD_SHIFT` | `u8` | `1` | modifier bits, for Key.mods, as xterm numbers them |
| `MOD_ALT` | `u8` | `2` |  |
| `MOD_CTRL` | `u8` | `4` |  |
| `KEY_ENTER` | `u32` | `0x110001` | key codes past the last code point |
| `KEY_TAB` | `u32` | `0x110002` |  |
| `KEY_BACKSPACE` | `u32` | `0x110003` |  |
| `KEY_ESCAPE` | `u32` | `0x110004` |  |
| `KEY_UP` | `u32` | `0x110005` |  |
| `KEY_DOWN` | `u32` | `0x110006` |  |
| `KEY_LEFT` | `u32` | `0x110007` |  |
| `KEY_RIGHT` | `u32` | `0x110008` |  |
| `KEY_HOME` | `u32` | `0x110009` |  |
| `KEY_END` | `u32` | `0x11000A` |  |
| `KEY_PAGE_UP` | `u32` | `0x11000B` |  |
| `KEY_PAGE_DOWN` | `u32` | `0x11000C` |  |
| `KEY_INSERT` | `u32` | `0x11000D` |  |
| `KEY_DELETE` | `u32` | `0x11000E` |  |
| `KEY_F1` | `u32` | `0x110011` | F2 to F12 follow it in order |
| `OPEN_FRAME` | `u8` | `1` | Output.open bits, one per stack a frame can leave unbalanced: a layout frame, an id scope, a layer or a clip |
| `OPEN_ID` | `u8` | `2` |  |
| `OPEN_LAYER` | `u8` | `4` |  |
| `OPEN_CLIP` | `u8` | `8` |  |

## Types

### Key

```mach
pub rec Key {
    code: u32;
    mods: u8;
}
```

one key press

| Field | Type | |
| :--- | :--- | :--- |
| `code` | `u32` | a code point, or a KEY_ code |
| `mods` | `u8` | modifiers held, MOD_ bits. a ctrl-letter is the lowercase letter with MOD_CTRL |

### Input

```mach
pub rec Input {
    keys:   *Key;
    nkeys:  usize;
    paste:  *u8;
    npaste: usize;
    cols:   i32;
    rows:   i32;
}
```

what the host gathered since the last frame

| Field | Type | |
| :--- | :--- | :--- |
| `keys` | `*Key` | key presses in order, nkeys of them |
| `nkeys` | `usize` | how many keys |
| `paste` | `*u8` | text pasted since the last frame, npaste bytes of utf-8, or nil |
| `npaste` | `usize` | how many bytes of paste |
| `cols` | `i32` | the terminal's columns now |
| `rows` | `i32` | the terminal's rows now |

### Output

```mach
pub rec Output {
    cursor: loom.core.render.Cursor;
    redraw: bool;
    open:   u8;
}
```

what the frame asks of the host

| Field | Type | |
| :--- | :--- | :--- |
| `cursor` | `loom.core.render.Cursor` | where the terminal's cursor should show, as a text field asks |
| `redraw` | `bool` | something changed that the next frame shows, so run it without waiting |
| `open` | `u8` | stacks the frame left open, OPEN_ bits, 0 when every begin met its end |

## Functions

### f

```mach
pub fun f(n: u32) u32
```

the code of function key n

| Parameter | |
| :--- | :--- |
| `n` | 1 to 12 |
| **returns** | the key code |

### is_char

```mach
pub fun is_char(k: Key) bool
```

whether a key is a character rather than a KEY_ code

| Parameter | |
| :--- | :--- |
| `k` | the key |
| **returns** | its code is a code point |

### is_text

```mach
pub fun is_text(k: Key) bool
```

whether a key types its character: a character with no ctrl or alt held

| Parameter | |
| :--- | :--- |
| `k` | the key |
| **returns** | it is text |

