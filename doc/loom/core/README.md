[loom](../README.md) / **core**

# loom.core

the core: geometry, color, width, cells, rendering, input, the session and the ui

every widget is built from these and nothing else, so a widget written
outside loom is a peer of the built-in ones. the names a frame loop needs
are forwarded here too, so `use core: loom.core;` reaches core.begin,
core.end, core.Ui and the session's enter, poll, draw and leave.

The directory's root module is [`loom.core`](../core.md).

| Module | |
| :--- | :--- |
| [`buffer`](buffer.md) | the cell buffer: a grid of cells a frame draws into |
| [`cell`](cell.md) | cells: what one position of the terminal grid holds |
| [`color`](color.md) | colors: the terminal's default, its 16 named colors, the 256-color palette and 24-bit rgb, and how each degrades to what a terminal can show |
| [`decode`](decode.md) | the input decoder: terminal bytes in, key presses, pointer events and pastes out |
| [`geom`](geom.md) | geometry in cells: rects on the terminal grid and the arithmetic layout needs |
| [`id`](id.md) | widget ids: 64-bit hashes of keys under a parent scope, never zero |
| [`io`](io.md) | the host contract: what a frame reads in and what it hands back |
| [`layout`](layout.md) | layout: where the next widget goes |
| [`lines`](lines.md) | line sets: the characters boxes and rules are drawn with |
| [`render`](render.md) | the renderer: a frame's cells in, the VT bytes that draw them out |
| [`session`](session.md) | the session: the terminal a program draws on, from enter to leave |
| [`state`](state.md) | state that outlives a frame, kept by widget id and type |
| [`theme`](theme.md) | the theme: a palette of color roles and the lines boxes are drawn with |
| [`ui`](ui.md) | the ui: one frame of input in, one buffer of cells and an output back |
| [`width`](width.md) | display width: how many terminal cells a code point, a character or a run of utf-8 takes |

| Directory | |
| :--- | :--- |
| [`width/`](width/README.md) | display width: how many terminal cells a code point, a character or a run of utf-8 takes |

