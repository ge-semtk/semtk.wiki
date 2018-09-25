SemTK includes a number of web service components to simplify interaction with the semantic web underpinnings. These are built as Java Springboot microservices. The following is a basic overview of each web service. 

* [Query Service](#query-service)
* [Ingestion Service](#ingestion-service)
* [Ontology Info Service](#ontology-info-service)
* [Nodegroup Service](#nodegroup-service)
* [Nodegroup Store Service](#nodegroup-store-service)
* [Nodegroup Execution Service](#nodegroup-execution-service)
* [Dispatch Service](#dispatch-service)
* [Results Service](#results-service)
* [Status Service](#status-service)
* [Hive Service](#hive-service)

# Query Service

The Query Service wraps calls to triple stores (e.g. Virtuoso) and provides functionality to handle parameter naming for inputs, enforcing an output format, and basic error handling.  The Query Service allows for predictable interactions with different triple stores, which often have varying behavior, particularly for default return encapsulation and error handling.  Routing all triple store queries through a single point also allows us to provide some useful utility methods, allowing users to perform certain actions without writing SPARQL queries.

# Ingestion Service

The Ingestion Service simplifies the insertion of triples into the triple store. The data for these triples can currently come from either an ODBC connection or a CSV file. The Ingestion Service uses a Json template to define the structure of the sub-graph to be populated and the transformations to perform in order to successfully map the input values to the output triples. 

This service supports both a direct mode (which inserts each record independently) as well as a pre-check mode (which only inserts any data if all the inputs are checked to be error-free).

More information is [here](https://github.com/ge-semtk/semtk/wiki/Ingesting-CSV-Data)

# Ontology Info Service

The Ontology Info Service provides information about the ontology (semantic model).  Among other things, it is used to populate the lefthand pane in SparqlGraph, which features a hierarchical view of the ontology.

# Nodegroup Service

The Nodegroup Service allows creation and editing of nodegroups.  The general flow is for a caller to provide nodegroup JSON and connection information for the ontology, and recieve new nodegroup JSON in return.

Note the following:
* the **jsonRenderedNodeGroup** endpoint parameter may be the JSON from a SparqlGraphJson (including the connection information, NodeGroup, and ImportSpec) or simply a NodeGroup.   Endpoints that require the ontology via connection JSON will throw an error if the connection is missing from the **jsonRenderedNodeGroup**, while those that don't need the ontology will process either form of the parameter.

* endpoints that use a **conn** or **jsonRenderedNodeGroup** connection to retrieve an ontology will cache the ontology for future calls to the Nodegroup Service.   If the ontology changes between calls, it may take several minutes before the services sees the new version.  Calling /clearCachedOntology will clear the cache so that changes to the ontology take effect immediately.

# Nodegroup Store Service

The Nodegroup Store Service allows for storage and retrieval of nodegroups.  Nodegroups store information about how to generate semantic queries about a subgraph of interest.  Nodegroups may also store information such as a SPARQL connection and/or data loading specifications.  

More information is [here](https://github.com/ge-semtk/semtk/wiki/Storing-and-Executing-Nodegroups)

# Nodegroup Execution Service

The Nodegroup Execution Service executes a nodegroup to retrieve data programmatically, as an alternative to using the SparqlGraph UI. 

More information is [here](https://github.com/ge-semtk/semtk/wiki/Storing-and-Executing-Nodegroups)

# Dispatch Service

The Dispatch Service fulfills incoming queries by initiating SPARQL queries to retrieve data and sending the results to the Results Service.  It updates the job's status and percent completion using the Status Service.

# Results Service

The Results Service enables query results to be written to a cache, and then subsequently retrieved using a job ID.  

# Status Service

The Status Service is a mechanism to keep track of in-progress and completed tasks.  Using a job id, it can provide the status and percent complete for the task, as well as accept status updates for a given job id.  Together with the Results Service, it enables jobs to be completed in an asynchronous manner.

# Hive Service

This service is a wrapper for Apache Hive, which is an option as a data source for ingestion to the semantic store.

