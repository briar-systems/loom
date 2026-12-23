[loom](../README.md) / [core](README.md) / **lines**

# loom.core.lines

line sets: the characters boxes and rules are drawn with

a theme carries one set. LIGHT and its kin draw with unicode box drawing,
and ASCII draws the same shapes with + - and | for a terminal that cannot
show them.

Source: [`src/core/lines.mach`](../../../src/core/lines.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Lines`](#lines) | `rec` | the characters of one line set, as code points |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `LIGHT` | `Lines` | `Lines{...}` | light lines with square corners: ─ │ ┌ ┐ └ ┘ ├ ┤ |
| `ROUNDED` | `Lines` | `Lines{...}` | light lines with round corners: ╭ ╮ ╰ ╯ |
| `HEAVY` | `Lines` | `Lines{...}` | heavy lines: ━ ┃ ┏ ┓ ┗ ┛ ┣ ┫ |
| `DOUBLE` | `Lines` | `Lines{...}` | double lines: ═ ║ ╔ ╗ ╚ ╝ ╠ ╣ |
| `ASCII` | `Lines` | `Lines{...}` | ascii only, for a terminal that shows no box drawing: - \| + #  |

## Types

### Lines

```mach
pub rec Lines {
    h:      u32;
    v:      u32;
    tl:     u32;
    tr:     u32;
    bl:     u32;
    br:     u32;
    left:   u32;
    right:  u32;
    fill:   u32;
    shade:  u32;
    open:   u32;
    closed: u32;
}
```

the characters of one line set, as code points

| Field | Type | |
| :--- | :--- | :--- |
| `h` | `u32` | a horizontal line |
| `v` | `u32` | a vertical line |
| `tl` | `u32` | the top-left corner |
| `tr` | `u32` | the top-right corner |
| `bl` | `u32` | the bottom-left corner |
| `br` | `u32` | the bottom-right corner |
| `left` | `u32` | a tee joining a horizontal line to a vertical one on its left |
| `right` | `u32` | a tee joining a horizontal line to a vertical one on its right |
| `fill` | `u32` | a solid block, the thumb of a scroll bar |
| `shade` | `u32` | a light shade, the track of a scroll bar |
| `open` | `u32` | the marker of an open tree node |
| `closed` | `u32` | the marker of a closed tree node |

