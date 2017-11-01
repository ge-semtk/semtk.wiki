SemTK includes a number of web service components to simplify interaction with the semantic web underpinnings. These are built as Java Springboot microservices. The following is a basic overview of each web service. 

* [Query Service](#query-service)
* [Ingestion Service](#ingestion-service)
* [Ontology Info Service](#ontology-info-service)
* [Nodegroup Store Service](#nodegroup-store-service)
* [Results Service](#results-service)
* [Status Service](#status-service)
* [Hive Service](#hive-service)
* [Oracle Service](#oracle-service)

# Query Service

The Query Service wraps calls to triple stores (e.g. Virtuoso) and provides functionality to handle parameter naming for inputs, enforcing an output format, and basic error handling.  The Query Service allows for predictable interactions with different triple stores, which often have varying behavior, particularly for default return encapsulation and error handling.  Routing all triple store queries through a single point also allows us to provide some useful utility methods, allowing users to perform certain actions without writing SPARQL queries.

# Ingestion Service

The Ingestion Service simplifies the insertion of triples into the triple store. The data for these triples can currently come from either an ODBC connection or a CSV file. The Ingestion Service uses a Json template to define the structure of the sub-graph to be populated and the transformations to perform in order to successfully map the input values to the output triples. 

The Ingestion Service supports both a direct mode (which inserts each record independently) as well as a pre-check mode (which only inserts any data if all the inputs are checked to be error-free).

The format for the Json template will be presented in a later entry. 

# Ontology Info Service

The Ontology Info Service returns information about the ontology (semantic model).  Among other things, it is used to populate the lefthand pane in SparqlGraph, which features a hierarchical view of the ontology.

# Nodegroup Store Service

The Nodegroup Store Service allows for storage and retrieval of nodegroups.  Nodegroups store information about how to generate semantic queries about a subgraph of interest.  Nodegroups may also store information such as a SPARQL connection and/or data loading specifications.  More information is [here](https://github.build.ge.com/semtk/semtk-opensource/wiki/Storing-NodeGroups)

# Results Service

The Results Service was introduced a response to nonuniform running times for various operations. Making these operations asynchronous allowed us to avoid trying to guess timeout values that would be useful while not extreme. The results service was originally intended to allow the writing of results to a cache when an operation was completed. A requester could then look up results by an ID. 

# Status Service

The Status Service was introduced as a mechanism to check back on the completion of asynchronous tasks. Using the request ID, one could check on the current completion and obtain status messages, if any. The worker process is also able to update this status using the request ID.

# Hive Service

Provide access to Hive, as an option for data loading.

**Note**: Although a service wrapper is provided, data loading from Hive uses the underlying library code.

# Oracle Service

Provide access to Oracle, as an option for data loading.

**Note**: Although a service wrapper is provided, data loading from Oracle uses the underlying library code.