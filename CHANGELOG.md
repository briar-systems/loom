# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.2] - 2026-12-28

### Fixed

- Keys, pastes and pointer events that are read at once reach the program in the order they came: a poll gives a run of one kind, and the next poll what came after it, without waiting. An enter right behind a paste came before it, so a chat box sent nothing (#18).

## [0.4.1] - 2026-12-24

### Fixed

- With `Options.keys` the keys of the keypad arrive as what they stand for, where a terminal with the kitty keyboard protocol had them typed as invisible characters, enter among them (#16).

## [0.4.0] - 2026-12-23

### Added

- `width.next` finds the character a text starts with as a reader sees characters, its bytes and its cells: a letter and its marks, a flag, an emoji with a skin tone or joined from others (#13). `buffer.char` draws one.

### Changed

- **Breaking:** `field.prev_cp` and `field.next_cp` are `field.prev` and `field.next`, and step over a whole character. The caret, backspace and delete of a text field go by them, so an emoji is erased whole (#13).
- **Breaking:** a `Cell` holds up to 40 bytes, room for the longest emoji, and has `reach`, the most columns a terminal may draw it in (#13).

### Fixed

- An emoji of several code points takes two cells, where a family took eight and a symbol made an emoji, as a warning sign, took one. What follows one is drawn in its place in every terminal, those that draw it in more or fewer cells among them (#13).
- A combining mark in the last column is drawn on its letter, where tmux put it on the letter before (#13).
- A tab counts as the one cell it is drawn in by `buffer.text` when a text is measured (#13).

## [0.3.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.

## [0.2.1] - 2026-12-18

### Fixed

- `rows.reveal` asks for a frame only when the viewport moved, so a view that keeps its selection in view each frame lets its host sleep (#9).

## [0.2.0] - 2026-12-14

### Added

- Pointer input. `session.enter` takes `mouse`, a `Track` of `off`, `press`, `drag` or `motion`, and each poll's `Input.mouse` holds `io.Mouse` events: press, release, move and the wheel, with the button, modifiers, cell and a click count that runs while presses come within `CLICK_MS` of each other on one cell.
- `keys` in the session options asks the terminal to report keys it otherwise sends alike apart, such as ctrl-i and tab, where it can.
- In the ui, `pressed`, `wheel`, `hovered`, `capture`, `captured` and `drag` for pointer input over a rect, `mouse_at` and `take_mouse`, and `Response.clicked` and `Response.menu`. A press of the right button selects a list row or a tree node and sets `menu`.
- `rows` and `view` scroll on the wheel, and a press selects a row of `rows`, a node of `tree` and an item of `picker`. `tree.width` says how wide the widest open row is, `tree.reveal` brings the selection into view after the host moved it, and a tree node can carry a `Tone`.
- A selection in the text field, by shift with the movement keys, the pointer, and `field.select_all`. Ctrl with backspace or delete takes a word, as alt does.
- `modal.begin_at` opens a modal over a rect of the caller's choosing, as a menu beside the pointer, and `modal.outside` says a press landed outside it.
- `theme.Tone` and `theme.toned`, a color for what a piece of text is.
- `session.push_key`, `push_mouse` and `push_paste` put input into a session from somewhere other than the terminal, and `session.input` is what the next frame reads.
- A question too long for one line of the `confirm` box is set on several, broken at its blanks.

### Changed

- The theme has `selected`, `on_selected` and `idle` for the selected row, apart from the accent `primary`. An app that set only `primary` to color its selected rows sets these as well.
- Ctrl-a in the text field selects all of it, in place of going to the start of the line.

## [0.1.3] - 2026-12-11

### Changed

- The compiler range is `^8`, and dependencies are pinned in `mach.toml` (mach#5311).

## [0.1.2] - 2026-12-11

### Changed

- The compiler range admits mach 8: `mach = ">=7.17.0, <9"`.
- The std dependency moves to 10.8.3, the first std release that admits mach 8.

## [0.1.1] - 2026-12-09

### Fixed
- Imports only tests use are `#[testing]`, so the library no longer carries `std.allocator.page` and the other test-only imports, and imports nothing used are gone.

## [0.1.0] - 2026-12-09

The first release.

### Added
- The terminal session: `session.enter` puts the terminal in raw mode with VT output, the alternate screen, a hidden cursor and optional bracketed paste, and `session.leave` restores all of it, idempotent and paired with `fin`. `session.supported` names why a terminal UI cannot run (`Unsupported.not_terminal`, `dumb`, `vt_refused`, `no_backend`), and targets with no terminal build a stub arm that reports `no_backend`. `session.poll` waits for input, decodes it and reports the terminal's size, and `session.draw` writes a frame in one write. `session.watch` ends each poll's wait when another waitable is ready as well, so a host that waits on more than the terminal polls with no timeout.
- The input decoder: UTF-8 text, CSI and SS3 keys with xterm modifiers, CSI u, control letters, alt as an escape prefix, a lone escape told apart by a 25 ms timeout, and bracketed paste split across reads.
- Cell buffers and the renderer: a back buffer of styled cells with clipping, wide characters and combining marks, a front buffer the renderer diffs against, cursor moves only where cells changed, SGR in truecolor, 256 colors, 16 colors or attributes alone, and synchronized output around each frame.
- Display width from Unicode 16.0.0, in a table `tools/width.py` generates from the Unicode data files.
- Box drawing line sets (`lines.LIGHT`, `ROUNDED`, `HEAVY`, `DOUBLE` and `ASCII`).
- The immediate-mode ui in blit's idiom: `ui.begin` and `ui.end`, ids and id scopes, the state store, a theme of color roles, one keyboard focus moved by tab and shift-tab, layers that hold the keys while a modal is open, key taking, clipping and a cursor request. A frame that took input or moved the focus sets `Output.redraw`, asking for the next frame at once.
- Layout in cells: rows, columns and insets, with fixed sizes, shares and fill.
- Widgets: `label`, `hint`, `bar` and `keys` with `Hint`, `begin_panel` and `end_panel`, `rows`, `tree` over a caller's `Source`, which leaves right on a leaf and left on a closed top-level node to the host, `table` with sized columns, `field` with readline keys, paste and tab completion through `Complete`, `picker` narrowed by typing, `checklist`, a picker that stays open on enter with its narrowing text kept, `confirm` returning an `Answer`, `modal`, and `view`, a scrollable text view with a per-line `Tint`.
- A demo, a mock manifest editor that uses every widget.
