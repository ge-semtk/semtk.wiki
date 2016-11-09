
`
This page is in progress
`

# Type checking

Ingestion template rows that are named in **?Bold_with_question_mark** are URI's corresponding to a box on the query tab.  Other rows are properties.

After the row is processed and a value is assembled, the type is checked against the owl model as specified [here](Ingestion-type-handling)

# Text

Text may be created and dragged into a row in any position.  
```
Note the special case where the first text field in a URI row contains "#".  

This will become the URI prefix.
```

# Transforms
Transforms may be dropped onto individual columns in order to clean up input data.

## Hash
Applies SHA-1 hash. 

This is meant to allow long text fields to be converted into a legal URI in a repeatable way such that different loads might access the same URI.   

A 'z' is prepended to the hash as a convenience such that the resulting string will always begin with a letter and can be used as a URI.

## Replace All

Applies Java [String.replaceAll](http://docs.oracle.com/javase/7/docs/api/java/lang/String.html#replaceAll(java.lang.String,%20java.lang.String))(arg1, arg2)

## To Uppercase / To Lowercase

Applies the Java [String.toUpperCase()](http://docs.oracle.com/javase/7/docs/api/java/lang/String.html#toUpperCase()) or [String.toLowerCase()](http://docs.oracle.com/javase/7/docs/api/java/lang/String.html#toLowerCase()) function, respectively
