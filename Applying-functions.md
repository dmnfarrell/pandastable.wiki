Unlike a spreadsheet there are no cell based formulas since such functionality is not supported by pandas. Rather functions are applied to columns over all rows. This can be done in two ways, either by evaluating a simple text formula or by applying pre-defined formulas (supported by pandas).

## Evaluating arithmetic expressions

Access by pressing the 'calculate column' button on the toolbar which creates a panel for entering expressions. This uses pd.eval and requires the numexpr library which should be present by default. The same as for filtering, a string is entered like a formula and if it can be parsed a new column is created. For example entering 'x = a + b' will create a new column x that is the sum of a and b.

Local variable access is allowed by prefixing the label with '@'. So @df means the current table/DataFrame. Otherwise this is not that useful in the context of the GUI at the moment.

Examples:

    x = a+b  #sum a and b
    x = a*a  #a squared

See [pandas eval() method](http://pandas.pydata.org/pandas-docs/dev/enhancingperf.html#expression-evaluation-via-eval-experimental)

## Predefined functions

Accessed by right lick on the column header and choosing 'Apply Function'. A dialog is shown where functions can be selected with the option to name the new column etc. When the function is chosen another dialog pops up that allows you to enter the parameters. Only a subset of functions are present that have been tested. This feature is experimental.