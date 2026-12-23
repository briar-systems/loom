[loom](README.md) / **core**

# loom.core

the core: geometry, color, width, cells, rendering, input, the session and the ui

every widget is built from these and nothing else, so a widget written
outside loom is a peer of the built-in ones. the names a frame loop needs
are forwarded here too, so `use core: loom.core;` reaches core.begin,
core.end, core.Ui and the session's enter, poll, draw and leave.

Source: [`src/core.mach`](../../src/core.mach)

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `geom` | `module` | [`loom.core.geom`](core/geom.md) | geometry in cells: rects on the terminal grid and the arithmetic layout needs |
| `color` | `module` | [`loom.core.color`](core/color.md) | colors: the terminal's default, its 16 named colors, the 256-color palette and 24-bit rgb, and how each degrades to what a terminal can show |
| `width` | `module` | [`loom.core.width`](core/width.md) | display width: how many terminal cells a code point, a character or a run of utf-8 takes |
| `cell` | `module` | [`loom.core.cell`](core/cell.md) | cells: what one position of the terminal grid holds |
| `lines` | `module` | [`loom.core.lines`](core/lines.md) | line sets: the characters boxes and rules are drawn with |
| `buffer` | `module` | [`loom.core.buffer`](core/buffer.md) | the cell buffer: a grid of cells a frame draws into |
| `render` | `module` | [`loom.core.render`](core/render.md) | the renderer: a frame's cells in, the VT bytes that draw them out |
| `io` | `module` | [`loom.core.io`](core/io.md) | the host contract: what a frame reads in and what it hands back |
| `decode` | `module` | [`loom.core.decode`](core/decode.md) | the input decoder: terminal bytes in, key presses, pointer events and pastes out |
| `session` | `module` | [`loom.core.session`](core/session.md) | the session: the terminal a program draws on, from enter to leave |
| `id` | `module` | [`loom.core.id`](core/id.md) | widget ids: 64-bit hashes of keys under a parent scope, never zero |
| `state` | `module` | [`loom.core.state`](core/state.md) | state that outlives a frame, kept by widget id and type |
| `theme` | `module` | [`loom.core.theme`](core/theme.md) | the theme: a palette of color roles and the lines boxes are drawn with |
| `ui` | `module` | [`loom.core.ui`](core/ui.md) | the ui: one frame of input in, one buffer of cells and an output back |
| `layout` | `module` | [`loom.core.layout`](core/layout.md) | layout: where the next widget goes |
| `Rect` | `rec` | [`loom.core.geom.Rect`](core/geom.md#rect) | a rect of cells |
| `Edges` | `rec` | [`loom.core.geom.Edges`](core/geom.md#edges) | space inside a rect's edges |
| `Color` | `tag` | [`loom.core.color.Color`](core/color.md#color) | a cell's foreground or background |
| `Style` | `rec` | [`loom.core.cell.Style`](core/cell.md#style) | how a cell is drawn |
| `Key` | `rec` | [`loom.core.io.Key`](core/io.md#key) | one key press |
| `Input` | `rec` | [`loom.core.io.Input`](core/io.md#input) | what the host gathered since the last frame |
| `Output` | `rec` | [`loom.core.io.Output`](core/io.md#output) | what the frame asks of the host |
| `Theme` | `rec` | [`loom.core.theme.Theme`](core/theme.md#theme) | a look: color roles and a line set |
| `Session` | `rec` | [`loom.core.session.Session`](core/session.md#session) | a terminal taken over by enter |
| `Options` | `rec` | [`loom.core.session.Options`](core/session.md#options) | what a session turns on |
| `enter` | `fun` | [`loom.core.session.enter`](core/session.md#enter) | take the terminal over |
| `leave` | `fun` | [`loom.core.session.leave`](core/session.md#leave) | give the terminal back as enter found it and release what the session keeps |
| `poll` | `fun` | [`loom.core.session.poll`](core/session.md#poll) | wait for input, decode it and ask the terminal its size |
| `draw` | `fun` | [`loom.core.session.draw`](core/session.md#draw) | draw a frame: diff its cells against the screen and write the change in one write |
| `supported` | `fun` | [`loom.core.session.supported`](core/session.md#supported) | whether this terminal can host a session, and why not |
| `Ui` | `rec` | [`loom.core.ui.Ui`](core/ui.md#ui) | one ui: its input, output, cells, state and the stacks a frame opens |
| `Response` | `rec` | [`loom.core.ui.Response`](core/ui.md#response) | what one widget did with the input this frame, the value every widget returns |
| `Size` | `tag` | [`loom.core.ui.Size`](core/ui.md#size) | a size a widget asks the layout for along one axis |
| `init` | `fun` | [`loom.core.ui.init`](core/ui.md#init) | open a ui with the default theme |
| `free` | `fun` | [`loom.core.ui.free`](core/ui.md#free) | release everything the ui keeps |
| `begin` | `fun` | [`loom.core.ui.begin`](core/ui.md#begin) | start a frame |
| `end` | `fun` | [`loom.core.ui.end`](core/ui.md#end) | finish the frame |
| `cells` | `fun` | [`loom.core.ui.cells`](core/ui.md#cells) | the frame's cells, for a host to draw after end |
| `interact` | `fun` | [`loom.core.ui.interact`](core/ui.md#interact) | claim the keyboard focus as a tab stop and report whether the id holds it |

