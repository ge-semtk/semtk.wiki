The Query Service supports a number of endpoints. This page will describe each briefly, including expected inputs, outputs and failure conditions.

**Note:** The endpoints outlined in this document all respond to POST operations. Given the potentially huge size of incoming arguments, GET operations are not currently supported. 

**Note:** The endpoints outlined in this document all take Json input. XML is not currently supported. 

## /sparqlQueryService/clearAll

The ClearAll operation removes all of the triples from a given graph. The input to this operation are:
```
{
"dataset": "string",
"password": "string",
"serverAndPort": "string",
"serverType": "string",
"user": "string"
}
```
* **dataset** is the name of the graph to operate on.
* **password** is the password to use when altering the triple store contents. If none is set, please make this value blank.
* **serverAndPort** is the colon-separated server and port information for the triple store to target. For example: http://fakeServer:2420
* **serverType** is a string representing the type of triple store server in use. This value is used to determine how to format requests to the server. Currently, VIRTUOSO and FUSEKI are supported values.
* **user** is the user name to use when altering the triple store contents. If none is set, please make this value blank.

Both Success and Failure result in the same sort of message being generated. The Json format for the SimpleResultSet is covered <a href=broken>here</a>.

## /sparqlQueryService/clearPrefix

The ClearPrefix operation removes all triples whose URI contains the given prefix. This only operates on a single, named graph at a time. 

```
{
  "dataset": "string",
  "password": "string",
  "prefix": "string",
  "serverAndPort": "string",
  "serverType": "string",
  "user": "string"
}
```

* **dataset** is the name of the graph to operate on.
* **password** is the password to use when altering the triple store contents. If none is set, please make this value blank.
* **prefix** is the URI prefix for which all associated data in the graph will be deleted. For example: "http://this/is/a/fake/prefix"
* **serverAndPort** is the colon-separated server and port information for the triple store to target. For example: http://fakeServer:2420
* **serverType** is a string representing the type of triple store server in use. This value is used to determine how to format requests to the server. Currently, VIRTUOSO and FUSEKI are supported values.
* **user** is the user name to use when altering the triple store contents. If none is set, please make this value blank.

Both Success and Failure result in the same sort of message being generated. The Json format for the SimpleResultSet is covered <a href=broken>here</a>.

## /sparqlQueryService/dropGraph

The DropGraph operation destroys the named graph, removing all content.

```
{
  "dataset": "string",
  "password": "string",
  "serverAndPort": "string",
  "serverType": "string",
  "user": "string"
}
```
* **dataset** is the name of the graph to operate on.
* **password** is the password to use when altering the triple store contents. If none is set, please make this value blank.
* **serverAndPort** is the colon-separated server and port information for the triple store to target. For example: http://fakeServer:2420
* **serverType** is a string representing the type of triple store server in use. This value is used to determine how to format requests to the server. Currently, VIRTUOSO and FUSEKI are supported values.
* **user** is the user name to use when altering the triple store contents. If none is set, please make this value blank.

Both Success and Failure result in the same sort of message being generated. The Json format for the SimpleResultSet is covered <a href=broken>here</a>.

## /sparqlQueryService/parallelQuery


## /sparqlQueryService/query

The Query operation performs a SPARQL query against the named graph. 
```
{
  "dataset": "string",
  "query": "string",
  "resultType": "string",
  "serverAndPort": "string",
  "serverType": "string"
}
```
* **dataset** is the name of the graph to operate on.
* **query** is the SPARQL query to run.
* **resultType** is the expected format in which to return the query result. Please see the list below for details. 
* **serverAndPort** is the colon-separated server and port information for the triple store to target. For example: http://fakeServer:2420
* **serverType** is a string representing the type of triple store server in use. This value is used to determine how to format requests to the server. Currently, VIRTUOSO and FUSEKI are supported values.

The results of the query are returned in one of three formats. 

1. **Simple Result Set:** used in the event the operation encounters an error

2. **Table Result Set:** used in the event the operation requested a SELECT query and did not result in an error.

3. **Nodegroup Result Set:** used when the event requested a CONSTRUCT query and did not result in an error. 

## /sparqlQueryService/queryAuth

The QueryAuth operation performs a SPARQL query against the named graph. This is expected to be used in cases where the operation requires authorization to complete. Examples of these operations are: INSERT, DELETE, CLEAR.
```
{
  "dataset": "string",
  "password": "string",
  "query": "string",
  "resultType": "string",
  "serverAndPort": "string",
  "serverType": "string",
  "user": "string"
}
```

* **dataset** is the name of the graph to operate on.
* **password** is the password to use when altering the triple store contents. If none is set, please make this value blank.
* **query** is the SPARQL query to run.
* **resultType** is the expected format in which to return the query result. Please see the list below for details. 
* **serverAndPort** is the colon-separated server and port information for the triple store to target. For example: http://fakeServer:2420
* **serverType** is a string representing the type of triple store server in use. This value is used to determine how to format requests to the server. Currently, VIRTUOSO and FUSEKI are supported values.
* **user** is the user name to use when altering the triple store contents. If none is set, please make this value blank.

The results of the query are returned in one of three formats. 

1. **Simple Result Set:** used in the event the operation encounters an error

2. **Table Result Set:** used in the event the operation requested a SELECT query and did not result in an error.

3. **Nodegroup Result Set:** used when the event requested a CONSTRUCT query and did not result in an error. 

## /sparqlQueryService/uploadOwl

The UploadOwl operation inserts an owl file into the triple store. Unlike the other endpoints described, uploadOwl takes a collection of individual arguments as opposed to a JSON object.

```
* **serverAndPort** 
* **serverType** 
* **dataset** 
* **user** 
* **password**
* **owlFile**
```

* **serverAndPort** is the colon-separated server and port information for the triple store to target. For example: http://fakeServer:2420
* **serverType** is a string representing the type of triple store server in use. This value is used to determine how to format requests to the server. Currently, VIRTUOSO and FUSEKI are supported values.
* **dataset** is the name of the graph to operate on.
* **user** is the user name to use when altering the triple store contents. If none is set, please make this value blank.
* **password** is the password to use when altering the triple store contents. If none is set, please make this value blank.
* **owlFile** is the owl file to be processed. 
