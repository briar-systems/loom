[loom](../README.md) / [core](README.md) / **theme**

# loom.core.theme

the theme: a palette of color roles and the lines boxes are drawn with

widgets draw from roles, never from colors of their own, and derive the
style of a state (focused, selected, muted) from the roles by fixed rules,
the functions below. a theme is a plain value: assign fields to restyle,
copy and push one to restyle part of a frame. the default draws in the
terminal's own colors and its 16 named ones, so it follows the user's
palette, light or dark.

Source: [`src/core/theme.mach`](../../../src/core/theme.mach)

Uses types from [`loom.core.cell`](cell.md), [`loom.core.color`](color.md), [`loom.core.lines`](lines.md).

| Type | | |
| :--- | :--- | :--- |
| [`Theme`](#theme) | `rec` | a look: color roles and a line set |
| [`Tone`](#tone) | `tag` | what a piece of text is, which a theme gives a color |

| Functions | |
| :--- | :--- |
| [`ascii`](#ascii) | a theme drawn with ascii lines, for a terminal that shows no box drawing |
| [`text`](#text) | body text |
| [`muted`](#muted) | quiet text: hints and descriptions |
| [`toned`](#toned) | text of a tone |
| [`title`](#title) | a title over a box |
| [`border`](#border) | box lines |
| [`selected`](#selected) | a selected row, told apart by whether its widget holds the focus |
| [`bar`](#bar) | a status or key-help bar |
| [`key`](#key) | a key's name on a key-help bar |
| [`overlay`](#overlay) | the inside of a popup or dialog |
| [`field`](#field) | a text field |
| [`tint`](#tint) | text in a role's color on the background |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `DEFAULT` | `Theme` | `Theme{...}` | the theme every ui starts with: the terminal's colors, a blue accent and light lines |

## Types

### Theme

```mach
pub rec Theme {
    background:  loom.core.color.Color;
    overlay:     loom.core.color.Color;
    raised:      loom.core.color.Color;
    primary:     loom.core.color.Color;
    on_primary:  loom.core.color.Color;
    selected:    loom.core.color.Color;
    on_selected: loom.core.color.Color;
    idle:        loom.core.color.Color;
    text:        loom.core.color.Color;
    muted:       loom.core.color.Color;
    border:      loom.core.color.Color;
    bar:         loom.core.color.Color;
    on_bar:      loom.core.color.Color;
    success:     loom.core.color.Color;
    warning:     loom.core.color.Color;
    danger:      loom.core.color.Color;
    lines:       loom.core.lines.Lines;
}
```

a look: color roles and a line set

| Field | Type | |
| :--- | :--- | :--- |
| `background` | `loom.core.color.Color` | behind everything |
| `overlay` | `loom.core.color.Color` | behind popups and dialogs |
| `raised` | `loom.core.color.Color` | behind a text field |
| `primary` | `loom.core.color.Color` | the accent: the border and title of the focused widget, and a key's name |
| `on_primary` | `loom.core.color.Color` | text drawn over primary |
| `selected` | `loom.core.color.Color` | behind the selected row of the widget with the focus |
| `on_selected` | `loom.core.color.Color` | text drawn over selected |
| `idle` | `loom.core.color.Color` | behind the selected row of a widget without the focus |
| `text` | `loom.core.color.Color` | body text |
| `muted` | `loom.core.color.Color` | hints, descriptions and other quiet text |
| `border` | `loom.core.color.Color` | box lines of widgets without the focus |
| `bar` | `loom.core.color.Color` | behind status and key-help bars |
| `on_bar` | `loom.core.color.Color` | text drawn over bar |
| `success` | `loom.core.color.Color` | good news, and added lines of a diff |
| `warning` | `loom.core.color.Color` | caution |
| `danger` | `loom.core.color.Color` | destructive actions, errors, and removed lines of a diff |
| `lines` | `loom.core.lines.Lines` | the line set boxes and rules are drawn with |

### Tone

```mach
pub tag Tone: u8 {
    text;
    muted;
    accent;
    success;
    warning;
    danger;
}
```

what a piece of text is, which a theme gives a color

| Case | Payload | |
| :--- | :--- | :--- |
| `text` |  | body text |
| `muted` |  | quiet, of less account |
| `accent` |  | the one in use or in question |
| `success` |  | gone well, or added |
| `warning` |  | wants attention |
| `danger` |  | gone wrong, or removed |

## Functions

### ascii

```mach
pub fun ascii(t: Theme) Theme
```

a theme drawn with ascii lines, for a terminal that shows no box drawing

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| **returns** | the same colors on lines.ASCII |

### text

```mach
pub fun text(t: *Theme) loom.core.cell.Style
```

body text

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| **returns** | the style |

### muted

```mach
pub fun muted(t: *Theme) loom.core.cell.Style
```

quiet text: hints and descriptions

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| **returns** | the style |

### toned

```mach
pub fun toned(t: *Theme, tone: Tone) loom.core.cell.Style
```

text of a tone

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| `tone` | what the text is |
| **returns** | the style |

### title

```mach
pub fun title(t: *Theme, focused: bool) loom.core.cell.Style
```

a title over a box

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| `focused` | the box holds the focus |
| **returns** | the style |

### border

```mach
pub fun border(t: *Theme, focused: bool) loom.core.cell.Style
```

box lines

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| `focused` | the box holds the focus |
| **returns** | the style |

### selected

```mach
pub fun selected(t: *Theme, focused: bool) loom.core.cell.Style
```

a selected row, told apart by whether its widget holds the focus

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| `focused` | its widget holds the focus |
| **returns** | the style |

### bar

```mach
pub fun bar(t: *Theme) loom.core.cell.Style
```

a status or key-help bar

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| **returns** | the style |

### key

```mach
pub fun key(t: *Theme) loom.core.cell.Style
```

a key's name on a key-help bar

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| **returns** | the style |

### overlay

```mach
pub fun overlay(t: *Theme) loom.core.cell.Style
```

the inside of a popup or dialog

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| **returns** | the style |

### field

```mach
pub fun field(t: *Theme, focused: bool) loom.core.cell.Style
```

a text field

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| `focused` | it holds the focus |
| **returns** | the style |

### tint

```mach
pub fun tint(t: *Theme, c: loom.core.color.Color) loom.core.cell.Style
```

text in a role's color on the background

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| `c` | the role's color |
| **returns** | the style |

