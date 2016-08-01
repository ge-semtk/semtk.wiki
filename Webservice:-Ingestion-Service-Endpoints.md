The Ingestion Service is intended to simplify the insertion of triples into a W3C SPARQL 1.1-compliant triple store. It supports a number of endpoints which will be described briefly in this document. 

**Note:** The endpoints outlined in this document all respond to POST operations. Given the potentially huge size of incoming arguments, GET operations are not currently supported. 

**Note:** The endpoints outlined in this document all take Json input. XML is not currently supported. 

**Note:** The NodeGroup JSON format will be referenced repeatedly in this document. Its format and important features will be described in a separate section. When used in this context, it should be assumed that the NodeGroup JSON contains a serialized version of:

1. The subgraph which is used to load the data

2. All of the transformations to perform on inputs

3. The information regarding the triple store and graph to load into

4. The mapping from columns in the CSV to attributes in the model

## /ingestion/fromCsv

The fromCsv endpoint uses a request body containing both NodeGroup-based template and the contents of a CSV file to load data to the triple store. Both the template and the CSV input are presented as named strings. 
```
data
```
```
template
```

* **data** is the content from the CSV file, rendered as a single, long string.
* **template** is the NodeGroup which contains the template for loading. 

## /ingestion/fromCsvFile

The fromCsvFile endpoint takes its input from form data to load data to the triple store. 
```
data
```
```
template
```

* **data** is the content from the CSV file, rendered as a single, long string.
* **template** is the NodeGroup which contains the template for loading. 

## /ingestion/fromCsvFilePrecheck

The fromCsvFilePrecheck endpoint takes its input from form data to load data to the triple store. This variant performs pre-flight checking on the input data and only loads any triples if all of the input data is determined to be correct. If any of the data cannot be loaded, an error message is returned which contains a data structure indicating the rows which would have caused failures and the first failure encountered for each line. In the case that more than one error would occur in a given row, only the first error is returned. 
```
data
```
```
template
```

* **data** is the content from the CSV file, rendered as a single, long string.
* **template** is the NodeGroup which contains the template for loading. 

## /ingestion/fromCsvPrecheck

The fromCsvPrecheck endpoint uses a JSON object containing both NodeGroup-based template and the contents of a CSV file to load data to the triple store. Both the template and the CSV input are presented as named strings. This variant performs pre-flight checking on the input data and only loads any triples if all of the input data is determined to be correct. If any of the data cannot be loaded, an error message is returned which contains a data structure indicating the rows which would have caused failures and the first failure encountered for each line. In the case that more than one error would occur in a given row, only the first error is returned. 
```
{
  "data": "string",
  "template": "string"
}
```

* **data** is the content from the CSV file, rendered as a single, long string.
* **template** is the NodeGroup which contains the template for loading. 

## /ingestion/fromOracleODBC

The fromOracleODBC endpoint uses a NodeGroup and ODBC connection information to load data from a relational database (RDB) query into the triple store. The RDB query is run and the results are transformed according to the template encoded into the NodeGroup.
```
template
```
```
dbHost
```
```
dbPort
```
```
dbDatabase
```
```
dbUser
```
```
dbPassword
```
```
dbQuery
```

* **template** is the NodeGroup which contains the template for loading. 
* **dbHost** is the server hosting the RDB.
* **dbPort** is the port used to connect to the RDB.
* **dbDatabase** is the database to query during the ingestion operation.
* **dbUser** is the authorized RDB user.
* **dbPassword** is the authorized user password.
* **dbQuery** is the query to run against the RDB. The results of this query will be used as input data. This can be either a standard query or the execution of a stored procedure. 