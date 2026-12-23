[loom](../README.md) / [core](README.md) / **ui**

# loom.core.ui

the ui: one frame of input in, one buffer of cells and an output back

a frame runs begin, the widgets, then end. widgets place themselves through
the layout frame stack (loom.core.layout), claim the keyboard through
interact and the key functions, draw into buf and keep what must outlive a
frame in the state store under their id. the ui owns no terminal: a session
(loom.core.session) draws buf after end, or any host may read it.

the keyboard has one focus. a widget that claims it with interact is a tab
stop, tab and shift-tab move the focus through the stops of the frame
before, and a widget acts on keys only while it holds the focus. a popup or
dialog opens a layer: while a layer is open, keys go only to widgets drawn
inside the topmost one, and the focus moves into it and comes back to where
it was when it closes. a widget takes the keys it acts on, so nothing drawn
after it acts on them again: an app checks its own shortcuts after the
widgets. while a text field holds the focus, plain characters are typing
and key never reports them.

the pointer follows the same rules. its events reach only the widgets of the
topmost layer, a widget takes the ones it acts on, and a press over a tab
stop gives that stop the focus. a widget that follows a drag captures the
pointer on the press, and the moves and the release are then its own
wherever the pointer goes.

Source: [`src/core/ui.mach`](../../../src/core/ui.mach)

Uses types from [`loom.core.buffer`](buffer.md), [`loom.core.cell`](cell.md), [`loom.core.geom`](geom.md), [`loom.core.io`](io.md), [`loom.core.state`](state.md), [`loom.core.theme`](theme.md).

| Type | | |
| :--- | :--- | :--- |
| [`Response`](#response) | `rec` | what one widget did with the input this frame, the value every widget returns |
| [`Size`](#size) | `tag` | a size a widget asks the layout for along one axis |
| [`Axis`](#axis) | `tag` | the direction a layout frame places items in |
| [`Frame`](#frame) | `rec` | one level of layout: a content box and a pen moving through it |
| [`Stop`](#stop) | `rec` | a tab stop: an id that took the focus and the layer it was drawn in |
| [`Ui`](#ui) | `rec` | one ui: its input, output, cells, state and the stacks a frame opens |

| Functions | |
| :--- | :--- |
| [`init`](#init) | open a ui with the default theme |
| [`free`](#free) | release everything the ui keeps |
| [`frame_of`](#frame_of) | a fresh layout frame over a box |
| [`begin`](#begin) | start a frame |
| [`end`](#end) | finish the frame |
| [`cells`](#cells) | the frame's cells, for a host to draw after end |
| [`interact`](#interact) | claim the keyboard focus as a tab stop and report whether the id holds it |
| [`focus`](#focus) | give the focus to an id, from the next frame |
| [`focused`](#focused) | whether an id holds the keyboard focus |
| [`active`](#active) | whether the widgets drawn now receive keys: they are in the topmost layer |
| [`typing`](#typing) | mark that a text field holds the focus, so plain characters are typing |
| [`chord`](#chord) | whether a key was pressed this frame with these exact modifiers, and is still untaken |
| [`key`](#key) | whether a key was pressed this frame with no modifiers, and is still untaken |
| [`take_chord`](#take_chord) | take a key pressed with these exact modifiers, so nothing after acts on it |
| [`take`](#take) | take a key pressed with no modifiers |
| [`key_at`](#key_at) | the untaken key at an index of this frame's input, for a widget that reads every key, as a field does |
| [`take_at`](#take_at) | take the key at an index of this frame's input |
| [`mouse_at`](#mouse_at) | the untaken pointer event at an index of this frame's input, for a widget that reads them all |
| [`take_mouse`](#take_mouse) | take the pointer event at an index of this frame's input |
| [`pressed`](#pressed) | take a press of a button inside a rect, so nothing after acts on it |
| [`wheel`](#wheel) | take every turn of the wheel over a rect |
| [`capture`](#capture) | hold the pointer for an id from a press it took until the release: every move and the release are then that id's, through drag, wherever the pointer goes |
| [`captured`](#captured) | whether an id holds the pointer |
| [`drag`](#drag) | take the next move or release of a pointer an id holds |
| [`hovered`](#hovered) | whether the pointer was last seen over a rect, known only as well as the host tracks it |
| [`begin_layer`](#begin_layer) | open a layer drawn above everything before it, as a popup or dialog does |
| [`end_layer`](#end_layer) | close a layer begin_layer opened |
| [`push_clip`](#push_clip) | draw only inside a rect until pop_clip |
| [`pop_clip`](#pop_clip) | restore the clip push_clip replaced |
| [`push_theme`](#push_theme) | draw with t until pop_theme |
| [`pop_theme`](#pop_theme) | restore the theme push_theme replaced |
| [`id`](#id) | the id of a key under the current scope |
| [`shown`](#shown) | the bytes of a label that show, those before any ## |
| [`id_int`](#id_int) | the id of an integer key under the current scope |
| [`push_id`](#push_id) | scope the ids made until pop_id under a key, so repeated labels stay distinct |
| [`push_scope`](#push_scope) | scope ids under an id already made |
| [`pop_id`](#pop_id) | close the scope a push_id or push_scope opened |
| [`get`](#get) | the T an id keeps across frames (see loom.core.state) |
| [`redraw`](#redraw) | ask for another frame right away, as a widget does when its state moved |
| [`set_cursor`](#set_cursor) | show the terminal's cursor at a cell, as a text field does at its caret |
| [`text_width`](#text_width) | the columns the shown part of a label takes |
| [`print_n`](#print_n) | draw n bytes of text from a cell, cut at the clip |
| [`print`](#print) | draw the shown part of a label from a cell, cut at the clip |
| [`print_fit`](#print_fit) | draw n bytes of text on the first row of a rect, cut to fit with an ellipsis |
| [`print_in`](#print_in) | draw the shown part of a label on the first row of a rect, cut to fit with an ellipsis |
| [`fill`](#fill) | fill a rect with blanks in a style |
| [`paint`](#paint) | restyle a rect, keeping its glyphs |
| [`box`](#box) | a box along a rect's edge in the theme's lines, with a title in its top edge |

---

## Types

### Response

```mach
pub rec Response {
    id:        u64;
    rect:      loom.core.geom.Rect;
    focused:   bool;
    changed:   bool;
    activated: bool;
    clicked:   bool;
    menu:      bool;
}
```

what one widget did with the input this frame, the value every widget returns

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the widget's id |
| `rect` | `loom.core.geom.Rect` | the rect it took |
| `focused` | `bool` | it holds the keyboard focus |
| `changed` | `bool` | it changed the value it edits |
| `activated` | `bool` | enter was pressed on it, or it was chosen |
| `clicked` | `bool` | a button was pressed over it |
| `menu` | `bool` | the right button was pressed over it, which asks what can be done with it |

### Size

```mach
pub tag Size: u8 {
    cells: i32;
    fill:  i32;
    frac:  f32;
}
```

a size a widget asks the layout for along one axis

| Case | Payload | |
| :--- | :--- | :--- |
| `cells` | `i32` | exactly this many cells |
| `fill` | `i32` | the rest of the frame, needing at least this many cells to show its content |
| `frac` | `f32` | this share of the frame, gaps counted so shares summing to 1 fill it exactly |

### Axis

```mach
pub tag Axis: u8 {
    column;
    row;
}
```

the direction a layout frame places items in

| Case | Payload | |
| :--- | :--- | :--- |
| `column` |  | one under another |
| `row` |  | side by side |

### Frame

```mach
pub rec Frame {
    area:   loom.core.geom.Rect;
    axis:   Axis;
    gap:    i32;
    pen:    i32;
    used_w: i32;
    used_h: i32;
    put:    loom.core.geom.Rect;
    pinned: bool;
    want_w: Size;
    want_h: Size;
    has_w:  bool;
    has_h:  bool;
}
```

one level of layout: a content box and a pen moving through it

| Field | Type | |
| :--- | :--- | :--- |
| `area` | `loom.core.geom.Rect` | the content box |
| `axis` | `Axis` | the direction items advance in |
| `gap` | `i32` | cells between items |
| `pen` | `i32` | offset of the next item from the box's start along the axis |
| `used_w` | `i32` | columns the items took |
| `used_h` | `i32` | rows the items took |
| `put` | `loom.core.geom.Rect` | a rect pinned for the next item |
| `pinned` | `bool` | whether put holds |
| `want_w` | `Size` | a width overriding the next item's own |
| `want_h` | `Size` | a height overriding the next item's own |
| `has_w` | `bool` | whether want_w holds |
| `has_h` | `bool` | whether want_h holds |

### Stop

```mach
pub rec Stop {
    id:    u64;
    layer: u64;
}
```

a tab stop: an id that took the focus and the layer it was drawn in

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the widget's id |
| `layer` | `u64` | the layer's id, 0 for the base |

### Ui

```mach
pub rec Ui {
    a:      *std.allocator.Allocator;
    in:     loom.core.io.Input;
    out:    loom.core.io.Output;
    buf:    loom.core.buffer.Buffer;
    theme:  loom.core.theme.Theme;
    store:  loom.core.state.Store;
    themes: std.collections.vector.Vector[loom.core.theme.Theme];
    ids:    std.collections.vector.Vector[u64];
    frames: std.collections.vector.Vector[Frame];
    clips:  std.collections.vector.Vector[loom.core.geom.Rect];
    layers: std.collections.vector.Vector[u64];
    stops:  std.collections.vector.Vector[Stop];
    before: std.collections.vector.Vector[Stop];
    taken:  std.collections.vector.Vector[bool];
    grabs:  std.collections.vector.Vector[bool];
    held:   u64;
    px:     i32;
    py:     i32;
    screen: loom.core.geom.Rect;
    frame:  u64;
    focus:  u64;
    began:  u64;
    seen:   bool;
    layer:  u64;
    top:    u64;
    opened: u64;
    typing: bool;
    typed:  bool;
    open:   u8;
}
```

one ui: its input, output, cells, state and the stacks a frame opens

| Field | Type | |
| :--- | :--- | :--- |
| `a` | `*std.allocator.Allocator` | the allocator |
| `in` | `loom.core.io.Input` | this frame's input |
| `out` | `loom.core.io.Output` | what this frame asks of the host |
| `buf` | `loom.core.buffer.Buffer` | the frame's cells |
| `theme` | `loom.core.theme.Theme` | the theme drawn with now |
| `store` | `loom.core.state.Store` | state kept by id |
| `themes` | `std.collections.vector.Vector[loom.core.theme.Theme]` | the themes push_theme replaced |
| `ids` | `std.collections.vector.Vector[u64]` | the id scope stack |
| `frames` | `std.collections.vector.Vector[Frame]` | the layout frame stack |
| `clips` | `std.collections.vector.Vector[loom.core.geom.Rect]` | the clips push_clip replaced |
| `layers` | `std.collections.vector.Vector[u64]` | the open layers |
| `stops` | `std.collections.vector.Vector[Stop]` | tab stops this frame |
| `before` | `std.collections.vector.Vector[Stop]` | tab stops the frame before, which tab moves through |
| `taken` | `std.collections.vector.Vector[bool]` | per key of this frame's input, whether a widget took it |
| `grabs` | `std.collections.vector.Vector[bool]` | per pointer event of this frame's input, whether a widget took it |
| `held` | `u64` | the id that captured the pointer, 0 for none |
| `px` | `i32` | the column the pointer was last seen at |
| `py` | `i32` | the row the pointer was last seen at |
| `screen` | `loom.core.geom.Rect` | the whole terminal |
| `frame` | `u64` | frames run so far |
| `focus` | `u64` | the id holding the keyboard focus, 0 for none |
| `began` | `u64` | the id holding it when the frame began |
| `seen` | `bool` | the focused id took a stop this frame |
| `layer` | `u64` | the layer drawn in now, 0 for the base |
| `top` | `u64` | the topmost layer the frame before, which keys go to |
| `opened` | `u64` | the topmost layer opened this frame |
| `typing` | `bool` | a text field holds the focus this frame |
| `typed` | `bool` | a text field held the focus the frame before |
| `open` | `u8` | the OPEN_ bits the last frame left |

## Functions

### init

```mach
pub fun init(ui: *Ui, a: *std.allocator.Allocator)
```

open a ui with the default theme

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `a` | the allocator for everything it keeps |

### free

```mach
pub fun free(ui: *Ui) err[std.allocator.Error]
```

release everything the ui keeps

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| **returns** | the first error the allocator gave, if any |

### frame_of

```mach
pub fun frame_of(area: loom.core.geom.Rect, axis: Axis, gap: i32) Frame
```

a fresh layout frame over a box

| Parameter | |
| :--- | :--- |
| `area` | the content box |
| `axis` | the direction items advance in |
| `gap` | cells between items |
| **returns** | the frame |

### begin

```mach
pub fun begin(ui: *Ui, in: loom.core.io.Input)
```

start a frame

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `in` | what the host gathered since the last frame, the terminal's size with it |

### end

```mach
pub fun end(ui: *Ui) loom.core.io.Output
```

finish the frame

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| **returns** | what the frame asks of the host |

### cells

```mach
pub fun cells(ui: *Ui) *loom.core.buffer.Buffer
```

the frame's cells, for a host to draw after end

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| **returns** | the buffer |

### interact

```mach
pub fun interact(ui: *Ui, id: u64, r: loom.core.geom.Rect) Response
```

claim the keyboard focus as a tab stop and report whether the id holds it

a press over the rect gives the id the focus at once and is left untaken, for the widget
to act on.

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `id` | the widget's id |
| `r` | the rect it took |
| **returns** | its response, focused and clicked filled in |

### focus

```mach
pub fun focus(ui: *Ui, id: u64)
```

give the focus to an id, from the next frame

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `id` | the id to focus |

### focused

```mach
pub fun focused(ui: *Ui, id: u64) bool
```

whether an id holds the keyboard focus

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `id` | the id |
| **returns** | it holds the focus, never for id 0 |

### active

```mach
pub fun active(ui: *Ui) bool
```

whether the widgets drawn now receive keys: they are in the topmost layer

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| **returns** | keys reach them |

### typing

```mach
pub fun typing(ui: *Ui)
```

mark that a text field holds the focus, so plain characters are typing

| Parameter | |
| :--- | :--- |
| `ui` | the ui |

### chord

```mach
pub fun chord(ui: *Ui, code: u32, mods: u8) bool
```

whether a key was pressed this frame with these exact modifiers, and is still untaken

a plain character while a text field holds the focus is typing, not a key.

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `code` | the key code |
| `mods` | the MOD_ bits that must be held, and no others |
| **returns** | it was pressed so |

### key

```mach
pub fun key(ui: *Ui, code: u32) bool
```

whether a key was pressed this frame with no modifiers, and is still untaken

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `code` | the key code |
| **returns** | it was pressed |

### take_chord

```mach
pub fun take_chord(ui: *Ui, code: u32, mods: u8) bool
```

take a key pressed with these exact modifiers, so nothing after acts on it

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `code` | the key code |
| `mods` | the MOD_ bits |
| **returns** | it was pressed and is now taken |

### take

```mach
pub fun take(ui: *Ui, code: u32) bool
```

take a key pressed with no modifiers

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `code` | the key code |
| **returns** | it was pressed and is now taken |

### key_at

```mach
pub fun key_at(ui: *Ui, i: usize) *loom.core.io.Key
```

the untaken key at an index of this frame's input, for a widget that reads every key, as a field does

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `i` | the index, below in.nkeys |
| **returns** | the key, or nil when taken or outside the topmost layer |

### take_at

```mach
pub fun take_at(ui: *Ui, i: usize)
```

take the key at an index of this frame's input

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `i` | the index |

### mouse_at

```mach
pub fun mouse_at(ui: *Ui, i: usize) *loom.core.io.Mouse
```

the untaken pointer event at an index of this frame's input, for a widget that reads them all

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `i` | the index, below in.nmouse |
| **returns** | the event, or nil when taken or outside the topmost layer |

### take_mouse

```mach
pub fun take_mouse(ui: *Ui, i: usize)
```

take the pointer event at an index of this frame's input

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `i` | the index |

### pressed

```mach
pub fun pressed(ui: *Ui, r: loom.core.geom.Rect, button: u8) *loom.core.io.Mouse
```

take a press of a button inside a rect, so nothing after acts on it

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the rect, as much of it as the clip shows |
| `button` | the button, BUTTON_NONE for any |
| **returns** | the press, or nil when there is none |

### wheel

```mach
pub fun wheel(ui: *Ui, r: loom.core.geom.Rect) i32
```

take every turn of the wheel over a rect

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the rect, as much of it as the clip shows |
| **returns** | the steps turned, down counted positive and up negative |

### capture

```mach
pub fun capture(ui: *Ui, id: u64)
```

hold the pointer for an id from a press it took until the release: every move and the
release are then that id's, through drag, wherever the pointer goes

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `id` | the id holding it |

### captured

```mach
pub fun captured(ui: *Ui, id: u64) bool
```

whether an id holds the pointer

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `id` | the id |
| **returns** | it captured the pointer and no release has come since, never for id 0 |

### drag

```mach
pub fun drag(ui: *Ui, id: u64) *loom.core.io.Mouse
```

take the next move or release of a pointer an id holds

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `id` | the id holding it |
| **returns** | the event, or nil when there is none or the id does not hold the pointer |

### hovered

```mach
pub fun hovered(ui: *Ui, r: loom.core.geom.Rect) bool
```

whether the pointer was last seen over a rect, known only as well as the host tracks it

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the rect, as much of it as the clip shows |
| **returns** | it is over the rect and the widgets drawn now receive it |

### begin_layer

```mach
pub fun begin_layer(ui: *Ui, key: u64) u64
```

open a layer drawn above everything before it, as a popup or dialog does

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `key` | the layer's id |
| **returns** | the layer it opened over, for end_layer |

### end_layer

```mach
pub fun end_layer(ui: *Ui, under: u64)
```

close a layer begin_layer opened

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `under` | what begin_layer returned |

### push_clip

```mach
pub fun push_clip(ui: *Ui, r: loom.core.geom.Rect)
```

draw only inside a rect until pop_clip

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the rect, cut to the current clip |

### pop_clip

```mach
pub fun pop_clip(ui: *Ui)
```

restore the clip push_clip replaced

| Parameter | |
| :--- | :--- |
| `ui` | the ui |

### push_theme

```mach
pub fun push_theme(ui: *Ui, t: loom.core.theme.Theme)
```

draw with t until pop_theme

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `t` | the theme |

### pop_theme

```mach
pub fun pop_theme(ui: *Ui)
```

restore the theme push_theme replaced

| Parameter | |
| :--- | :--- |
| `ui` | the ui |

### id

```mach
pub fun id(ui: *Ui, key: str) u64
```

the id of a key under the current scope

text after ## in a label keeps its id apart without showing, and ### makes
only the text after it the id, so a label can change while its id holds.

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `key` | the key, often a label |
| **returns** | the id |

### shown

```mach
pub fun shown(s: str) usize
```

the bytes of a label that show, those before any ##

| Parameter | |
| :--- | :--- |
| `s` | the label |
| **returns** | how many bytes show |

### id_int

```mach
pub fun id_int(ui: *Ui, n: u64) u64
```

the id of an integer key under the current scope

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `n` | the key |
| **returns** | the id |

### push_id

```mach
pub fun push_id(ui: *Ui, key: str)
```

scope the ids made until pop_id under a key, so repeated labels stay distinct

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `key` | the scope's key |

### push_scope

```mach
pub fun push_scope(ui: *Ui, sid: u64)
```

scope ids under an id already made

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `sid` | the scope's id |

### pop_id

```mach
pub fun pop_id(ui: *Ui)
```

close the scope a push_id or push_scope opened

| Parameter | |
| :--- | :--- |
| `ui` | the ui |

### get

```mach
pub fun get[T](ui: *Ui, id: u64) *T
```

the T an id keeps across frames (see loom.core.state)

| Parameter | |
| :--- | :--- |
| `[T]` | the type kept |
| `ui` | the ui |
| `id` | the id |
| **returns** | the kept T |

### redraw

```mach
pub fun redraw(ui: *Ui)
```

ask for another frame right away, as a widget does when its state moved

| Parameter | |
| :--- | :--- |
| `ui` | the ui |

### set_cursor

```mach
pub fun set_cursor(ui: *Ui, x: i32, y: i32)
```

show the terminal's cursor at a cell, as a text field does at its caret

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `x` | the column |
| `y` | the row |

### text_width

```mach
pub fun text_width(s: str) i32
```

the columns the shown part of a label takes

| Parameter | |
| :--- | :--- |
| `s` | the label |
| **returns** | its display width |

### print_n

```mach
pub fun print_n(ui: *Ui, x: i32, y: i32, s: *u8, n: usize, st: loom.core.cell.Style) i32
```

draw n bytes of text from a cell, cut at the clip

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `x` | the first column |
| `y` | the row |
| `s` | the text |
| `n` | how many bytes |
| `st` | the style |
| **returns** | the column after the text |

### print

```mach
pub fun print(ui: *Ui, x: i32, y: i32, s: str, st: loom.core.cell.Style) i32
```

draw the shown part of a label from a cell, cut at the clip

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `x` | the first column |
| `y` | the row |
| `s` | the label |
| `st` | the style |
| **returns** | the column after the text |

### print_fit

```mach
pub fun print_fit(ui: *Ui, r: loom.core.geom.Rect, s: *u8, n: usize, st: loom.core.cell.Style) i32
```

draw n bytes of text on the first row of a rect, cut to fit with an ellipsis

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the rect |
| `s` | the text |
| `n` | how many bytes |
| `st` | the style |
| **returns** | the column after the text |

### print_in

```mach
pub fun print_in(ui: *Ui, r: loom.core.geom.Rect, s: str, st: loom.core.cell.Style) i32
```

draw the shown part of a label on the first row of a rect, cut to fit with an ellipsis

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the rect |
| `s` | the label |
| `st` | the style |
| **returns** | the column after the text |

### fill

```mach
pub fun fill(ui: *Ui, r: loom.core.geom.Rect, st: loom.core.cell.Style)
```

fill a rect with blanks in a style

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the rect |
| `st` | the style |

### paint

```mach
pub fun paint(ui: *Ui, r: loom.core.geom.Rect, st: loom.core.cell.Style)
```

restyle a rect, keeping its glyphs

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the rect |
| `st` | the style |

### box

```mach
pub fun box(ui: *Ui, r: loom.core.geom.Rect, title: str, focused: bool)
```

a box along a rect's edge in the theme's lines, with a title in its top edge

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the rect |
| `title` | the title, or nil |
| `focused` | the box holds the focus, drawn in the accent |

