# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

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
