[loom](README.md) / **widgets**

# loom.widgets

the widgets, one module each, built on loom.core alone

the basic widgets and containers are forwarded here by name, so
`use w: loom.widgets;` reaches w.label, w.field, w.begin_panel and the
rest. the larger components are modules of their own, imported as
`use tree: loom.widgets.tree;`.

Source: [`src/widgets.mach`](../../src/widgets.mach)

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `paint` | `module` | [`loom.widgets.paint`](widgets/paint.md) | shared drawing for the widgets: scroll bars and the probe tests drive frames with |
| `label` | `fun` | [`loom.widgets.label.label`](widgets/label.md#label) | one row of body text as wide as the frame, cut with an ellipsis |
| `label_styled` | `fun` | [`loom.widgets.label.label_styled`](widgets/label.md#label_styled) | one row of text in a style |
| `hint` | `fun` | [`loom.widgets.label.hint`](widgets/label.md#hint-1) | one row of quiet text, as a description or a hint |
| `bar` | `fun` | [`loom.widgets.label.bar`](widgets/label.md#bar) | a full-width bar of one row, as a status line |
| `keys` | `fun` | [`loom.widgets.label.keys`](widgets/label.md#keys) | a full-width key-help bar: each key's name in the accent, then what it does |
| `Hint` | `rec` | [`loom.widgets.label.Hint`](widgets/label.md#hint) | one key and what it does, for a key-help bar |
| `Panel` | `rec` | [`loom.widgets.panel.Panel`](widgets/panel.md#panel) | an open panel, handed back to end_panel |
| `begin_panel` | `fun` | [`loom.widgets.panel.begin_panel`](widgets/panel.md#begin_panel) | open a panel with a column inside its box, closed with end_panel |
| `end_panel` | `fun` | [`loom.widgets.panel.end_panel`](widgets/panel.md#end_panel) | close a panel, drawing its box in the accent when a widget inside holds the focus |
| `field` | `fun` | [`loom.widgets.field.field`](widgets/field.md#field) | a single-line text field over a caller's text |
| `Text` | `rec` | [`loom.widgets.field.Text`](widgets/field.md#text) | a caller's text: bytes, how many are used, and room |
| `text` | `fun` | [`loom.widgets.field.text`](widgets/field.md#text-1) | a text over a caller's buffer, holding the str it starts with |
| `Complete` | `rec` | [`loom.widgets.field.Complete`](widgets/field.md#complete) | the candidates a field completes from, through two calls on the caller's own value |
| `confirm` | `fun` | [`loom.widgets.confirm.confirm`](widgets/confirm.md#confirm) | a yes or no question while open is set, clearing open on an answer |
| `Answer` | `tag` | [`loom.widgets.confirm.Answer`](widgets/confirm.md#answer) | what the dialog got this frame |
| `picker` | `fun` | [`loom.widgets.picker.picker`](widgets/picker.md#picker) | a popup list of options while open is set, clearing open when it closes |
| `checklist` | `fun` | [`loom.widgets.picker.checklist`](widgets/picker.md#checklist) | a popup list of options that stays open on enter while open is set, for toggling one after another |
| `rows` | `module` | [`loom.widgets.rows`](widgets/rows.md) | rows: the viewport lists, trees and tables are built on |
| `tree` | `module` | [`loom.widgets.tree`](widgets/tree.md) | a tree over a caller's data, read lazily through a source, on rows |
| `table` | `module` | [`loom.widgets.table`](widgets/table.md) | a table: titled columns over rows, one row selected |
| `modal` | `module` | [`loom.widgets.modal`](widgets/modal.md) | a modal: a titled box over everything, holding the keyboard while open |
| `view` | `module` | [`loom.widgets.view`](widgets/view.md) | a scrollable view of text, as a diff or a log, each line tinted by the caller |

