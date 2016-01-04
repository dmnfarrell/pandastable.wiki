Unlike a spreadsheet there are no cell based formulas. Rather functions are applied to columns over all rows. This can be done in several ways, either by evaluating a simple text expression or by applying a supported set of pre-defined formulas.

## Evaluating arithmetic expressions

Access by pressing the 'calculate column' button on the toolbar which creates a panel for entering expressions. This uses pd.eval and requires the numexpr library which should be present by default. The same as for filtering, a string is entered like a formula and if it can be parsed a new column is created. For example entering 'x = a + b' will create a new column x that is the sum of a and b.

Examples:

    x = a+b  #sum a and b
    x = a*a  #a squared
    x = sin(a)
    x = sqrt(a+b)/log(c)

See [pandas eval() method](http://pandas.pydata.org/pandas-docs/dev/enhancingperf.html#expression-evaluation-via-eval-experimental)

## Predefined functions

Accessed by right lick on the column header and choosing 'Apply Function'. A dialog is shown where functions can be selected with the option to name the new column etc. When the function is chosen another dialog pops up that allows you to enter the parameters. Only a subset of functions are present that have been tested. This feature is experimental.