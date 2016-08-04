The ingestion process reads strings from a data source such as CSV or ODBC, and translates them into valid text in a SPARQL INSERT statement.   In general, strings are parsed with standard Java parsing functions and then written into the query string.  This is considerably more flexible than accepting only valid SPARQL values.

Data conversion is focused on URIs and [W3C xsd primitive data types](https://www.w3.org/TR/xmlschema11-2/#built-in-primitive-datatypes).  The following describe how each is parsed and ingested.

## URIs

The SPARQLgraph ingestion front end will add a prefix from the "Base URI" field, or "belmont/generateSparqlInsert" if none is specified.

### Enumerated URIs

If a URI is being assigned to an instance of a Class that is specified by "owl:oneOf" (SADL "must be one of"), then input strings may be either the entire URL or case-sensitive local prefix.   Local prefixes will be changed to the matching full URI by the ingestion service.

## Non-date primitive types

### boolean

Boolean values are parsed with Java [Boolean.parseBoolean](https://docs.oracle.com/javase/7/docs/api/java/lang/Boolean.html#parseBoolean(java.lang.String))

## xsd:date
During ingestion, all xsd:date values are translated into a SPARQL INSERT query using the [ISO_LOCAL_DATE_TIME] (https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html#ISO_LOCAL_TIME) format: **"10:15:30"**.

The following formatters are tried in order, using Java [LocalDate.parse(date, formatter)](https://docs.oracle.com/javase/8/docs/api/java/time/LocalDate.html#parse-java.lang.CharSequence-java.time.format.DateTimeFormatter-):

* **"MM/dd/yyyy"**
* **"MM-dd-yyyy"**
* **"yyyy-MM-dd"**

## xsd:dateTime

During ingestion, all xsd:dateTime values are translated into a SPARQL INSERT query using the [ISO_OFFSET_DATE_TIME] (https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html#ISO_OFFSET_DATE_TIME) format: **"2011-12-03T10:15:30+01:00"**.

###To ingest dateTimes with timezone
[ISO_OFFSET_DATE_TIME] (https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html#ISO_OFFSET_DATE_TIME) is the only format recognized.  

* **"yyyy-MM-ddTHH:mm:ss+01:00"**

###To ingest dateTimes without timezone
The following formatters are then tried in order, using Java [LocalDateTime.parse(date, formatter)](https://docs.oracle.com/javase/8/docs/api/java/time/LocalDateTime.html#parse-java.lang.CharSequence-java.time.format.DateTimeFormatter-):

* **"MM/dd/yyyy HH:mm:ss"**
* **"MM-dd-yyyy HH:mm:ss"**
* **"yyyy/MM/dd HH:mm:ss"**
* **"yyyy-MM-dd HH:mm:ss"**

###To ingest plain date as a dateTime
All [xsd:date](#xsddate) formats are tried next.  If parsed successfully, the date is inserted as a dateTime with no timezone and hours, minutes, seconds set to 0.

