Filtering tables is currently done using string based queries that are made up fairly intuitive expressions. The one caveat is that column names cannot contain spaces to be used in an expression. It is best in these cases to convert column names (i.e. replace spaces with an underscore '_').
Pressing the filtering button will bring up a text entry box below the table. When filtered results are found the current data is replaced with the filtered set which can be treated as usual (i.e. plots made etc). Closing the query box restores the full table.

Simple examples:

find all rows in which the value of column a is less than b and b less than c

    a < b & b < c

can also be written as:

    a < b and b < c

see the [pandas query() method](http://pandas.pydata.org/pandas-docs/stable/indexing.html#the-query-method-experimental) page for more details. Note that using query requires the numexpr library.