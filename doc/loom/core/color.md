[loom](../README.md) / [core](README.md) / **color**

# loom.core.color

colors: the terminal's default, its 16 named colors, the 256-color palette
and 24-bit rgb, and how each degrades to what a terminal can show

a zeroed Color is the terminal's own default, so a theme that sets nothing
draws in the user's colors. the 16 named colors follow the user's palette
too, where index and rgb colors are exact. a renderer degrades every color
to its Depth before writing it.

Source: [`src/core/color.mach`](../../../src/core/color.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Rgb`](#rgb) | `rec` | a 24-bit color |
| [`Color`](#color) | `tag` | a cell's foreground or background |
| [`Depth`](#depth) | `tag` | the colors a terminal can show |

| Functions | |
| :--- | :--- |
| [`rgb`](#rgb-1) | a 24-bit color |
| [`hex`](#hex) | a 24-bit color from 0xRRGGBB |
| [`ansi`](#ansi) | one of the 16 named colors |
| [`index`](#index) | one of the 256 palette colors |
| [`same`](#same) | whether two colors are the same |
| [`palette_rgb`](#palette_rgb) | the rgb a palette index stands for |
| [`nearest_index`](#nearest_index) | the palette index nearest a color, from the cube and the gray ramp |
| [`nearest_ansi`](#nearest_ansi) | the named color nearest a color |
| [`degrade`](#degrade) | a color as a terminal of a depth can show it |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `DEFAULT` | `Color` | `Color.none{...}` |  |
| `BLACK` | `Color` | `Color.ansi{...}` |  |
| `RED` | `Color` | `Color.ansi{...}` |  |
| `GREEN` | `Color` | `Color.ansi{...}` |  |
| `YELLOW` | `Color` | `Color.ansi{...}` |  |
| `BLUE` | `Color` | `Color.ansi{...}` |  |
| `MAGENTA` | `Color` | `Color.ansi{...}` |  |
| `CYAN` | `Color` | `Color.ansi{...}` |  |
| `WHITE` | `Color` | `Color.ansi{...}` |  |
| `BRIGHT_BLACK` | `Color` | `Color.ansi{...}` |  |
| `BRIGHT_RED` | `Color` | `Color.ansi{...}` |  |
| `BRIGHT_GREEN` | `Color` | `Color.ansi{...}` |  |
| `BRIGHT_YELLOW` | `Color` | `Color.ansi{...}` |  |
| `BRIGHT_BLUE` | `Color` | `Color.ansi{...}` |  |
| `BRIGHT_MAGENTA` | `Color` | `Color.ansi{...}` |  |
| `BRIGHT_CYAN` | `Color` | `Color.ansi{...}` |  |
| `BRIGHT_WHITE` | `Color` | `Color.ansi{...}` |  |

## Types

### Rgb

```mach
pub rec Rgb {
    r: u8;
    g: u8;
    b: u8;
}
```

a 24-bit color

| Field | Type | |
| :--- | :--- | :--- |
| `r` | `u8` | red |
| `g` | `u8` | green |
| `b` | `u8` | blue |

### Color

```mach
pub tag Color: u8 {
    none;
    ansi:  u8;
    index: u8;
    rgb:   Rgb;
}
```

a cell's foreground or background

| Case | Payload | |
| :--- | :--- | :--- |
| `none` |  | the terminal's default |
| `ansi` | `u8` | one of the 16 named colors, 0 to 15, the bright ones from 8 |
| `index` | `u8` | one of the 256 palette colors |
| `rgb` | `Rgb` | a 24-bit color |

### Depth

```mach
pub tag Depth: u8 {
    mono;
    ansi;
    index;
    truecolor;
}
```

the colors a terminal can show

| Case | Payload | |
| :--- | :--- | :--- |
| `mono` |  | none, so only attributes tell cells apart |
| `ansi` |  | the 16 named colors |
| `index` |  | the 256-color palette |
| `truecolor` |  | 24-bit rgb |

## Functions

### rgb

```mach
pub fun rgb(r: u8, g: u8, b: u8) Color
```

a 24-bit color

| Parameter | |
| :--- | :--- |
| `r` | red |
| `g` | green |
| `b` | blue |
| **returns** | the color |

### hex

```mach
pub fun hex(v: u32) Color
```

a 24-bit color from 0xRRGGBB

| Parameter | |
| :--- | :--- |
| `v` | the color |
| **returns** | the color |

### ansi

```mach
pub fun ansi(n: u8) Color
```

one of the 16 named colors

| Parameter | |
| :--- | :--- |
| `n` | 0 to 15, held to 15 |
| **returns** | the color |

### index

```mach
pub fun index(n: u8) Color
```

one of the 256 palette colors

| Parameter | |
| :--- | :--- |
| `n` | the palette index |
| **returns** | the color |

### same

```mach
pub fun same(a: Color, b: Color) bool
```

whether two colors are the same

| Parameter | |
| :--- | :--- |
| `a` | one color |
| `b` | the other |
| **returns** | they name the same color the same way |

### palette_rgb

```mach
pub fun palette_rgb(n: u8) Rgb
```

the rgb a palette index stands for

| Parameter | |
| :--- | :--- |
| `n` | the palette index |
| **returns** | its color as xterm draws it |

### nearest_index

```mach
pub fun nearest_index(c: Rgb) u8
```

the palette index nearest a color, from the cube and the gray ramp

| Parameter | |
| :--- | :--- |
| `c` | the color |
| **returns** | the index |

### nearest_ansi

```mach
pub fun nearest_ansi(c: Rgb) u8
```

the named color nearest a color

| Parameter | |
| :--- | :--- |
| `c` | the color |
| **returns** | 0 to 15 |

### degrade

```mach
pub fun degrade(c: Color, d: Depth) Color
```

a color as a terminal of a depth can show it

| Parameter | |
| :--- | :--- |
| `c` | the color |
| `d` | the terminal's depth |
| **returns** | c, or the nearest color it can show, or the default on a mono terminal |

