[loom](../README.md) / [core](README.md) / **session**

# loom.core.session

the session: the terminal a program draws on, from enter to leave

enter takes the terminal over: raw mode with every key arriving as bytes,
escape-sequence output, the alternate screen, the cursor hidden, line wrap
off and, when asked, bracketed paste. leave puts back every part of that
enter changed, whatever it got through, so a caller pairs the two with
`fin { session.leave(?s); }` right after a successful enter.

each frame, poll waits for input up to a timeout, reads what came, decodes
it and asks the terminal its size, and draw diffs the frame's cells against
the screen and writes the change in one write. an ESC that may begin a
sequence is held a short while for the rest before it is taken as the
escape key. a resize shows in the next poll's size: there are no signals.

a target with no terminal (freestanding, uefi, wasi) builds to a stub where
supported reports no_backend and enter refuses, so a program can carry a
terminal ui and decide at run time.

Source: [`src/core/session.mach`](../../../src/core/session.mach)

Uses types from [`loom.core.buffer`](buffer.md), [`loom.core.color`](color.md), [`loom.core.decode`](decode.md), [`loom.core.io`](io.md), [`loom.core.render`](render.md).

| Type | | |
| :--- | :--- | :--- |
| [`Unsupported`](#unsupported) | `tag` | why a terminal cannot host a session |
| [`Error`](#error) | `tag` | how a session failed |
| [`Options`](#options) | `rec` | what a session turns on |
| [`Caps`](#caps) | `rec` | what the terminal can show, read from the environment |
| [`Session`](#session) | `rec` | a terminal taken over by enter |

| Functions | |
| :--- | :--- |
| [`watch`](#watch) | end every poll's wait as well when `w` is ready, such as the waitable of the process's events: a host that watches more than the terminal then polls with no timeout, and a poll that `w` ended returns no keys, the size read again |
| [`capabilities`](#capabilities) | what the terminal can show, from NO_COLOR, COLORTERM, TERM and the locale |
| [`supported`](#supported) | whether this terminal can host a session, and why not |
| [`reason`](#reason) | a short text for why a terminal cannot host a session |
| [`write`](#write) | write bytes to the terminal |
| [`enter`](#enter) | take the terminal over |
| [`leave`](#leave) | give the terminal back as enter found it and release what the session keeps |
| [`poll`](#poll) | wait for input, decode it and ask the terminal its size |
| [`draw`](#draw) | draw a frame: diff its cells against the screen and write the change in one write |
| [`invalidate`](#invalidate) | redraw every cell on the next draw, as after something else wrote to the screen |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `ESC_MS` | `i64` | `25` | milliseconds an ESC waits for the rest of a sequence |
| `READ_CAP` | `usize` | `1024` | bytes read from the terminal at a time |

## Types

### Unsupported

```mach
pub tag Unsupported: u8 {
    no_backend;
    not_terminal;
    dumb;
    vt_refused;
}
```

why a terminal cannot host a session

| Case | Payload | |
| :--- | :--- | :--- |
| `no_backend` |  | the target has no terminal at all |
| `not_terminal` |  | standard input or output is not a terminal |
| `dumb` |  | TERM is dumb, a terminal that moves no cursor |
| `vt_refused` |  | the terminal refused escape-sequence output, as a console older than windows 10 does |

### Error

```mach
pub tag Error: u8 {
    unsupported: Unsupported;
    native:      std.terminal.error.TermError;
    alloc:       std.allocator.Error;
}
```

how a session failed

| Case | Payload | |
| :--- | :--- | :--- |
| `unsupported` | `Unsupported` | the terminal cannot host one |
| `native` | `std.terminal.error.TermError` | a terminal call failed |
| `alloc` | `std.allocator.Error` | the allocator refused |

### Options

```mach
pub rec Options {
    paste: bool;
}
```

what a session turns on

| Field | Type | |
| :--- | :--- | :--- |
| `paste` | `bool` | bracketed paste, so a paste arrives whole rather than as keys |

### Caps

```mach
pub rec Caps {
    depth:   loom.core.color.Depth;
    unicode: bool;
}
```

what the terminal can show, read from the environment

| Field | Type | |
| :--- | :--- | :--- |
| `depth` | `loom.core.color.Depth` | the colors it shows |
| `unicode` | `bool` | it shows box drawing and other non-ascii characters |

### Session

```mach
pub rec Session {
    a:     *std.allocator.Allocator;
    dec:   loom.core.decode.Decoder;
    keys:  std.collections.vector.Vector[loom.core.io.Key];
    ren:   loom.core.render.Renderer;
    caps:  Caps;
    cols:  i32;
    rows:  i32;
    on:    u8;
    wake:  std.system.os.Waitable;
    woken: bool;
}
```

a terminal taken over by enter

| Field | Type | |
| :--- | :--- | :--- |
| `a` | `*std.allocator.Allocator` | the allocator |
| `dec` | `loom.core.decode.Decoder` | the input decoder |
| `keys` | `std.collections.vector.Vector[loom.core.io.Key]` | this poll's keys |
| `ren` | `loom.core.render.Renderer` | the renderer, holding what the screen shows |
| `caps` | `Caps` | what the terminal shows |
| `cols` | `i32` | the terminal's columns at the last poll |
| `rows` | `i32` | the terminal's rows at the last poll |
| `on` | `u8` | what enter turned on, ON_ bits |
| `wake` | `std.system.os.Waitable` | what else ends a poll's wait, while woken is set |
| `woken` | `bool` | a poll waits on wake beside the terminal |

## Functions

### watch

```mach
pub fun watch(s: *Session, w: std.system.os.Waitable)
```

end every poll's wait as well when `w` is ready, such as the waitable of the process's
events: a host that watches more than the terminal then polls with no timeout, and a poll
that `w` ended returns no keys, the size read again

| Parameter | |
| :--- | :--- |
| `s` | the session |
| `w` | what else ends the wait, borrowed while the session polls |

### capabilities

```mach
pub fun capabilities() Caps
```

what the terminal can show, from NO_COLOR, COLORTERM, TERM and the locale

NO_COLOR set to anything is mono. COLORTERM truecolor or 24bit, or a TERM
naming direct color, is truecolor, a TERM naming 256color the palette, and
any other the 16 named colors. a windows console shows truecolor. the
locale (LC_ALL, then LC_CTYPE, then LANG) decides unicode: C and POSIX are
ascii, an unset locale and any utf-8 one are unicode, and the windows
console always is.

| Parameter | |
| :--- | :--- |
| **returns** | the capabilities |

### supported

```mach
pub fun supported() err[Unsupported]
```

whether this terminal can host a session, and why not

on windows this turns escape-sequence output on and off again, the only way
to learn whether the console takes it.

| Parameter | |
| :--- | :--- |
| **returns** | ok, or why it cannot |

### reason

```mach
pub fun reason(u: Unsupported) str
```

a short text for why a terminal cannot host a session

| Parameter | |
| :--- | :--- |
| `u` | the reason |
| **returns** | the text |

### write

```mach
pub fun write(s: *Session, b: *u8, n: usize) err[Error]
```

write bytes to the terminal

| Parameter | |
| :--- | :--- |
| `s` | the session |
| `b` | the bytes |
| `n` | how many |
| **returns** | ok, or the terminal's refusal |

### enter

```mach
pub fun enter(s: *Session, a: *std.allocator.Allocator, opts: Options) err[Error]
```

take the terminal over

on failure everything enter turned on is turned off again before it returns.

| Parameter | |
| :--- | :--- |
| `s` | the session |
| `a` | the allocator for what it keeps |
| `opts` | what to turn on |
| **returns** | ok, or why not: the terminal cannot host a session, or a terminal call failed |

### leave

```mach
pub fun leave(s: *Session)
```

give the terminal back as enter found it and release what the session keeps

turns off exactly what enter turned on, in reverse, and is safe to call more
than once or after a failed enter.

| Parameter | |
| :--- | :--- |
| `s` | the session |

### poll

```mach
pub fun poll(s: *Session, timeout_ms: i64) res[loom.core.io.Input, Error]
```

wait for input, decode it and ask the terminal its size

returns once input has come or the timeout has passed. the input holds
pointers into the session, valid until the next poll.

| Parameter | |
| :--- | :--- |
| `s` | the session |
| `timeout_ms` | milliseconds to wait at most, 0 to only look, negative to wait without limit |
| **returns** | the frame's input, or a terminal call's failure |

### draw

```mach
pub fun draw(s: *Session, b: *loom.core.buffer.Buffer, cur: loom.core.render.Cursor) err[Error]
```

draw a frame: diff its cells against the screen and write the change in one write

| Parameter | |
| :--- | :--- |
| `s` | the session |
| `b` | the frame's cells |
| `cur` | where the cursor should show |
| **returns** | ok, or the write's failure |

### invalidate

```mach
pub fun invalidate(s: *Session)
```

redraw every cell on the next draw, as after something else wrote to the screen

| Parameter | |
| :--- | :--- |
| `s` | the session |

