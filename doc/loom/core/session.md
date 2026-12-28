[loom](../README.md) / [core](README.md) / **session**

# loom.core.session

the session: the terminal a program draws on, from enter to leave

enter takes the terminal over: raw mode with every key arriving as bytes,
escape-sequence output, the alternate screen, the cursor hidden, line wrap
off and, when asked, bracketed paste, pointer reports and keys told apart by
their modifiers. leave puts back every part of that
enter changed, whatever it got through, so a caller pairs the two with
`fin { session.leave(?s); }` right after a successful enter.

each frame, poll waits for input up to a timeout, reads what came, decodes
it and asks the terminal its size, and draw diffs the frame's cells against
the screen and writes the change in one write. keys, pointer events and pastes
keep the order they came in: a poll gives a run of one of them, and what came
after it is for the next poll, which then does not wait. an ESC that may begin a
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
| [`Track`](#track) | `tag` | how much of the pointer a session asks the terminal to report |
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
| [`input`](#input) | what the last poll gave, with anything pushed since |
| [`push_key`](#push_key) | add a key to what this poll gathered, as though the terminal had sent it |
| [`push_mouse`](#push_mouse) | add a pointer event to what this poll gathered |
| [`push_paste`](#push_paste) | add pasted text to what this poll gathered |
| [`draw`](#draw) | draw a frame: diff its cells against the screen and write the change in one write |
| [`invalidate`](#invalidate) | redraw every cell on the next draw, as after something else wrote to the screen |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `ESC_MS` | `i64` | `25` | milliseconds an ESC waits for the rest of a sequence |
| `READ_CAP` | `usize` | `1024` | bytes read from the terminal at a time |
| `CLICK_MS` | `i64` | `400` | milliseconds between presses that still count as one run of clicks |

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

### Track

```mach
pub tag Track: u8 {
    off;
    press;
    drag;
    motion;
}
```

how much of the pointer a session asks the terminal to report

| Case | Payload | |
| :--- | :--- | :--- |
| `off` |  | nothing |
| `press` |  | presses, releases and the wheel |
| `drag` |  | those, and moves while a button is held |
| `motion` |  | those, and every move |

### Options

```mach
pub rec Options {
    paste: bool;
    mouse: Track;
    keys:  bool;
}
```

what a session turns on

| Field | Type | |
| :--- | :--- | :--- |
| `paste` | `bool` | bracketed paste, so a paste arrives whole rather than as keys |
| `mouse` | `Track` | pointer reports, as Input.mouse |
| `keys` | `bool` | keys a terminal otherwise sends alike arrive apart where it can tell them: ctrl-i from tab, ctrl-m from enter, and ctrl-shift-p from ctrl-p. a terminal that cannot ignores it |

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
    queue: std.collections.vector.Vector[Queued];
    taken: usize;
    text:  std.collections.vector.Vector[u8];
    read:  usize;
    keys:  std.collections.vector.Vector[loom.core.io.Key];
    mouse: std.collections.vector.Vector[loom.core.io.Mouse];
    paste: std.collections.vector.Vector[u8];
    last:  Press;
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
| `queue` | `std.collections.vector.Vector[Queued]` | what was read, in the order it came |
| `taken` | `usize` | how much of queue the polls gave out |
| `text` | `std.collections.vector.Vector[u8]` | the pasted text of the queue, one paste after the other |
| `read` | `usize` | how much of text the polls gave out |
| `keys` | `std.collections.vector.Vector[loom.core.io.Key]` | this poll's keys |
| `mouse` | `std.collections.vector.Vector[loom.core.io.Mouse]` | this poll's pointer events |
| `paste` | `std.collections.vector.Vector[u8]` | this poll's pasted text |
| `last` | `Press` | the last press, for counting clicks |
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

returns once input has come or the timeout has passed. the input is a run of one
kind, keys, pointer events or pasted text, so that nothing overtakes what came before
it. when more was read, the next poll returns that at once. the input holds pointers
into the session, valid until the next poll.

| Parameter | |
| :--- | :--- |
| `s` | the session |
| `timeout_ms` | milliseconds to wait at most, 0 to only look, negative to wait without limit |
| **returns** | the frame's input, or a terminal call's failure |

### input

```mach
pub fun input(s: *Session) loom.core.io.Input
```

what the last poll gave, with anything pushed since

the input holds pointers into the session, valid until the next poll or push.

| Parameter | |
| :--- | :--- |
| `s` | the session |
| **returns** | the frame's input |

### push_key

```mach
pub fun push_key(s: *Session, k: loom.core.io.Key)
```

add a key to what this poll gathered, as though the terminal had sent it

a host that takes input from somewhere other than the terminal, a script or another
program, pushes it after a poll and reads the frame's input again with input.

| Parameter | |
| :--- | :--- |
| `s` | the session |
| `k` | the key |

### push_mouse

```mach
pub fun push_mouse(s: *Session, m: loom.core.io.Mouse)
```

add a pointer event to what this poll gathered. a press is counted against the one
before it as the terminal's are, so two on a cell are a double click

| Parameter | |
| :--- | :--- |
| `s` | the session |
| `m` | the event, its clicks filled in here |

### push_paste

```mach
pub fun push_paste(s: *Session, text: *u8, n: usize)
```

add pasted text to what this poll gathered

| Parameter | |
| :--- | :--- |
| `s` | the session |
| `text` | the bytes, utf-8 |
| `n` | how many |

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

