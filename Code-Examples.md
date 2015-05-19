Create a parent frame and then add the table to it:
```
from tkinter import *
from pandastable import Table
#assuming parent is the frame in which you want to place the table
pt = Table(parent)
pt.show()
```

Update the table:
```
#alter the DataFrame in some way, then update
pt.redraw()
```

Import a csv file:
```
pt.doImport('test.csv')
```