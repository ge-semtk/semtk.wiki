This page is a collection of ideas for next improvements and new directions for SPARQLgraph.

###Beyond Virtuoso
The **File->Load** dialog currently shows Fuseki and SADL Server, but they are not supported.

Support can be added in the Java code.   Perhaps the load dialog could have a drop-down menu instead of the radio buttons.

Expanding to SPARQL 1.1 compliant endpoints should have only minor issues such as:
* different recipe for the URLs for regular, auth, and owl upload queries
* nuances in the JSON returned from queries

