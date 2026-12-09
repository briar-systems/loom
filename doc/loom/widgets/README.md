[loom](../README.md) / **widgets**

# loom.widgets

the widgets, one module each, built on loom.core alone

the basic widgets and containers are forwarded here by name, so
`use w: loom.widgets;` reaches w.label, w.field, w.begin_panel and the
rest. the larger components are modules of their own, imported as
`use tree: loom.widgets.tree;`.

The directory's root module is [`loom.widgets`](../widgets.md).

| Module | |
| :--- | :--- |
| [`confirm`](confirm.md) | a yes or no question in a modal |
| [`field`](field.md) | a single-line text field with completion |
| [`label`](label.md) | labels: one row of text, quiet hints and full-width bars |
| [`modal`](modal.md) | a modal: a titled box over everything, holding the keyboard while open |
| [`paint`](paint.md) | shared drawing for the widgets: scroll bars and the probe tests drive frames with |
| [`panel`](panel.md) | a panel: a titled box holding a column of widgets |
| [`picker`](picker.md) | a popup picker: one of a list of options, narrowed by typing |
| [`rows`](rows.md) | rows: the viewport lists, trees and tables are built on |
| [`table`](table.md) | a table: titled columns over rows, one row selected |
| [`tree`](tree.md) | a tree over a caller's data, read lazily through a source, on rows |
| [`view`](view.md) | a scrollable view of text, as a diff or a log, each line tinted by the caller |

