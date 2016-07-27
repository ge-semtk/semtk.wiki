This page is a collection of ideas for next improvements and new directions for SPARQLgraph.

###Beyond Virtuoso
The **File->Load** dialog currently shows Fuseki and SADL Server, but they are not supported.

Support can be added in the Java code.   Perhaps the load dialog could have a drop-down menu instead of the radio buttons.

Expanding to SPARQL 1.1 compliant endpoints should have only minor issues such as:
* different recipe for the URLs for regular, auth, and owl upload queries
* nuances in the JSON returned from queries

###Beyond SELECT DISTINCT Queries
SPARQLgraph currently generates "SELECT DISTINCT" queries on the query page, and "INSERT" queries when importing.  Other SPARQL queries such as DELETE could be supported

###Nodegroups with Circular Connections
SPARQLgraph currently only supports tree-like node groups with no circular connections.   Such queries could be useful.
