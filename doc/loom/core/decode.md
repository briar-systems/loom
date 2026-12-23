[loom](../README.md) / [core](README.md) / **decode**

# loom.core.decode

the input decoder: terminal bytes in, key presses, pointer events and pastes out

a terminal sends a key as utf-8, a control byte, or an escape sequence: CSI
(ESC [) and SS3 (ESC O) for the arrows, home and end, page up and down,
insert and delete and the function keys, with xterm's modifier parameter,
the linux console's ESC [ [ A for F1, and CSI u for keys a terminal reports
that way. ESC before a key is alt held with it. a bracketed paste arrives
between CSI 200 ~ and CSI 201 ~ and is collected whole, never read as keys.
the pointer arrives in the SGR encoding, CSI \< button ; column ; row and a
final M for a press or a move and m for a release.

bytes are fed as they are read and events taken one at a time. a read can
end inside a sequence or a character, so next waits for the rest. an ESC on
its own is either the escape key or the start of a sequence whose next bytes
are on the way, which only time tells apart: a caller that has waited a
short while with no more input calls next with idle set, and whatever is
pending is then taken as it stands, a lone ESC as the escape key.

Source: [`src/core/decode.mach`](../../../src/core/decode.mach)

Uses types from [`loom.core.io`](io.md).

| Type | | |
| :--- | :--- | :--- |
| [`Event`](#event) | `tag` | one decoded event |
| [`Step`](#step) | `tag` | what one look at the pending bytes found |
| [`Decoder`](#decoder) | `rec` | the decoder: bytes not yet decoded, and pasted text |

| Functions | |
| :--- | :--- |
| [`init`](#init) | set up an empty decoder |
| [`free`](#free) | release the pasted text |
| [`room`](#room) | room for more bytes |
| [`feed`](#feed) | add read bytes after those pending |
| [`pending`](#pending) | whether bytes are pending, so a caller should wait briefly and then go idle |
| [`take_paste`](#take_paste) | empty the pasted text, as a frame does once it has handed it out |
| [`next`](#next) | take the next event from the pending bytes |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `CAP` | `usize` | `4096` | bytes of undecoded input held |

## Types

### Event

```mach
pub tag Event: u8 {
    key: loom.core.io.Key;
    paste;
    mouse: loom.core.io.Mouse;
}
```

one decoded event

| Case | Payload | |
| :--- | :--- | :--- |
| `key` | `loom.core.io.Key` | a key press |
| `paste` |  | a bracketed paste ended, its text appended to the decoder's paste |
| `mouse` | `loom.core.io.Mouse` | a pointer event, its clicks left for the host to count |

### Step

```mach
pub tag Step: u8 {
    wait;
    skip;
    event: Event;
}
```

what one look at the pending bytes found

| Case | Payload | |
| :--- | :--- | :--- |
| `wait` |  | the bytes start a sequence or character still arriving |
| `skip` |  | the bytes were consumed and gave nothing, as a sequence loom drops |
| `event` | `Event` | the bytes made an event |

### Decoder

```mach
pub rec Decoder {
    buf:     [CAP]u8;
    len:     usize;
    pasting: bool;
    paste:   std.collections.vector.Vector[u8];
    oom:     bool;
}
```

the decoder: bytes not yet decoded, and pasted text

| Field | Type | |
| :--- | :--- | :--- |
| `buf` | `[CAP]u8` | undecoded bytes, len of them |
| `len` | `usize` | how many |
| `pasting` | `bool` | inside a bracketed paste |
| `paste` | `std.collections.vector.Vector[u8]` | text of the pastes ended since take_paste cleared it |
| `oom` | `bool` | pasted text was lost to a refused allocation |

## Functions

### init

```mach
pub fun init(d: *Decoder, a: *std.allocator.Allocator)
```

set up an empty decoder

| Parameter | |
| :--- | :--- |
| `d` | the decoder |
| `a` | the allocator pasted text is kept with |

### free

```mach
pub fun free(d: *Decoder) err[std.allocator.Error]
```

release the pasted text

| Parameter | |
| :--- | :--- |
| `d` | the decoder |
| **returns** | the allocator's error, if any |

### room

```mach
pub fun room(d: *Decoder) usize
```

room for more bytes

| Parameter | |
| :--- | :--- |
| `d` | the decoder |
| **returns** | how many bytes feed would take now |

### feed

```mach
pub fun feed(d: *Decoder, s: *u8, n: usize) usize
```

add read bytes after those pending

| Parameter | |
| :--- | :--- |
| `d` | the decoder |
| `s` | the bytes |
| `n` | how many |
| **returns** | how many it took, at most room |

### pending

```mach
pub fun pending(d: *Decoder) bool
```

whether bytes are pending, so a caller should wait briefly and then go idle

| Parameter | |
| :--- | :--- |
| `d` | the decoder |
| **returns** | bytes wait to be decoded |

### take_paste

```mach
pub fun take_paste(d: *Decoder)
```

empty the pasted text, as a frame does once it has handed it out

| Parameter | |
| :--- | :--- |
| `d` | the decoder |

### next

```mach
pub fun next(d: *Decoder, idle: bool) Step
```

take the next event from the pending bytes

| Parameter | |
| :--- | :--- |
| `d` | the decoder |
| `idle` | no more input is coming soon, so a sequence cut short is taken as it stands |
| **returns** | the event, skip when bytes were dropped, or wait when nothing is ready |

