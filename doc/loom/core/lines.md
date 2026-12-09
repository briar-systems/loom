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
| `LIGHT` | `Lines` | `Lines{ h: 0x2500, v: 0x2502, tl: 0x250C, tr: 0x2510, bl: 0x2514, br: 0x2518, left: 0x251C, right: 0x2524, fill: 0x2588, shade: 0x2591, open: 0x25BE, closed: 0x25B8 }` | light lines with square corners: ─ │ ┌ ┐ └ ┘ ├ ┤ |
| `ROUNDED` | `Lines` | `Lines{ h: 0x2500, v: 0x2502, tl: 0x256D, tr: 0x256E, bl: 0x2570, br: 0x256F, left: 0x251C, right: 0x2524, fill: 0x2588, shade: 0x2591, open: 0x25BE, closed: 0x25B8 }` | light lines with round corners: ╭ ╮ ╰ ╯ |
| `HEAVY` | `Lines` | `Lines{ h: 0x2501, v: 0x2503, tl: 0x250F, tr: 0x2513, bl: 0x2517, br: 0x251B, left: 0x2523, right: 0x252B, fill: 0x2588, shade: 0x2591, open: 0x25BE, closed: 0x25B8 }` | heavy lines: ━ ┃ ┏ ┓ ┗ ┛ ┣ ┫ |
| `DOUBLE` | `Lines` | `Lines{ h: 0x2550, v: 0x2551, tl: 0x2554, tr: 0x2557, bl: 0x255A, br: 0x255D, left: 0x2560, right: 0x2563, fill: 0x2588, shade: 0x2591, open: 0x25BE, closed: 0x25B8 }` | double lines: ═ ║ ╔ ╗ ╚ ╝ ╠ ╣ |
| `ASCII` | `Lines` | `Lines{ h: '-', v: '\|', tl: '+', tr: '+', bl: '+', br: '+', left: '+', right: '+', fill: '#', shade: '.', open: 'v', closed: '>' }` | ascii only, for a terminal that shows no box drawing: - \| + #  |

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

