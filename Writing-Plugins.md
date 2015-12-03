Plugins are for adding custom functionality that is not present in the main application. They are implemented by sub-classing the Plugin class in the plugin module. This is a python script that can generally contain any code you wish. Usually the idea will be to implement a dialog that the user interacts with. But this could also be a single method that runs on the current table or all sheets at once.

## Implementing a plugin

Plugins should inherit from the Plugin class. Though this is not strictly necessary for the plugin to function. 

`from pandastable.plugin import Plugin`

You can simply copy the example plugin to get started. The example plugin has a _doFrame method with the following lines:

```
self.table = self.parent.getCurrentTable() #get the current table
#add the plugin frame to the table parent
self.mainwin = Frame(self.table.parentframe) 
#pluginrow is 6 to make the frame appear below other widgets
self.mainwin.grid(row=pluginrow,column=0,columnspan=2,sticky='news')
```
