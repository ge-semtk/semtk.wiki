Data validation is performed in its own first pass over the input data.  This occurs before any ingestion begins.  If any errors are found, the entire ingestion process is halted and a table of errors is provided.

```
Note: Another type-checking occurs later in the ingestion process, 
      after column values' optional transformation and assembly into input values. 
      The types of these final input values are checked against the model.
```

## Data validations

For all validations, column names are type insensitive.   Further, leading and trailing whitespace is stripped from all column names and cell values before validation.

For **regular expressions** note that they apply to the entire cell.  They are applied with the Java match() function, and not the find() function.

### The following data validations are available:

* **mustExist** - column must be present `Note: All other validations will pass on missing column`
* **notEmpty** - the cell must contain a value.
* **regexMatches** - the entire cell must match this regular expression after whitespace trimming.
* **regexNoMatch** - the entire cell must not match this regular expression after whitespace trimming.  
* **type** - the cell must be one of these types:
    * int
    * float
    * date
    * datetime
    * time
* **lt, gt, lte, gte, ne** - the cell must be < > <= >= or != the given value.   These operations are only available after a type has been specified.  Note also that an empty cell will pass these arithmetic validations.  (see **notEmpty**)

### More on types

The **parameter values provided for arithmetic operations** must match the given **type**.  For date, time, and datetime formats these must be [ISO form](https://en.wikipedia.org/wiki/ISO_8601) but **without timezones**.   Examples include:
* 2020-05-20T16:31:19
* 2020-01-20
* 16:31:19

In contrast, the format of the **types that must appear in the input data** (and those which are checked during ingestion)  both use the much broader type checking described in 
[ingestion type handling](Ingestion-type-handling).