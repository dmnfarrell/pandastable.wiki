Functions are applied columnwise over all rows using pd.eval. The same as for filtering, a string is entered like a formula and if it can be parsed a new column is created. For example entering 'x = a + b' will create a new column x that is the sum of a and b.

Local variable access is allowed by prefixing the label with '@'. So @df means the current table/DataFrame. Otherwise this is not that useful in the context of the GUI at the moment.

Examples:

    x = a+b  #sum a and b
    x = a*a  #a squared

See [pandas eval() method](http://pandas.pydata.org/pandas-docs/dev/enhancingperf.html#expression-evaluation-via-eval-experimental)