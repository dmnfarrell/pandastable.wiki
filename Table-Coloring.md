### Column colors

Column colors can be set by right clicking in the column header and choosing 'set color'. A color picker will open. The formatting is saved with the project file. You can clear the formatting from the table popup menu.

### Code

You can set column colors by setting the key in the `columncolors` dict to a valid hex color code or named html color. Then just redraw.

```
table.columncolors['mycol'] = '#dcf1fc' #color a specific column
table.redraw()
```

### Links

https://www.w3schools.com/colors/colors_names.asp