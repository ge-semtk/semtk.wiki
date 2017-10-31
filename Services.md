SemTk includes a number of web service components intended to simplify interaction with the semantic web underpinnings. These are built as Springboot microservices. The following is a basic overview of each web service. More detailed documentation on the individual services and expected IO will be included on individual pages.

These are the key services used for SparqlGraph:

* [Query Service](#query-service)
* [Ingestion Service](#ingestion-service)

These are additional utility services in this repo:

* [Ontology Info Service](#ontology-info-service)
* [Nodegroup Store Service](#nodegroup-store-service)
* [Results Service](#results-service)
* [Status Service](#status-service)
* [Hive Service](#hive-service)
* [Oracle Service](#oracle-service)

# Query Service

In our experience, different triple stores behaved differently for some operations. This was particularly the case when determining the default return encapsulation and error handling. In order to allow for more predictable interactions, the Query Service was introduced. This wraps calls to the triple stores and provides functionality to handle parameter naming for inputs, enforcing an output format, and basic error handling. Calling through a single point also allowed us to improve the user experience by providing some useful functionality as callable methods, acting as shortcuts allowing users to perform these actions without writing SPARQL queries.

More information on the Query Service can be found [here](/ge-semtk/semtk/wiki/Webservice:-Query-Service-Endpoints)

# Ingestion Service

The Ingestion Service simplifies the insertion of triples into the triple store. The data for these triples can currently come from either an ODBC connection or a CSV file. The Ingestion Service uses a Json template to define the structure of the sub-graph to be populated and the transformations to perform in order to successfully map the input values to the output triples. 

The Ingestion Service supports both a direct mode (which inserts each record independently) as well as a pre-check mode (which only inserts any data if all the inputs are checked to be error-free).

The format for the Json template will be presented in a later entry. 

More information on the Ingestion Service can be found [here](/ge-semtk/semtk/wiki/Webservice:-Ingestion-Service-Endpoints)

# Ontology Info Service

Return information about the model (the left pane in SparqlGraph)

**Note**: This feature is not used in the current release of SemTk.

# Nodegroup Store Service

Store and retrieve nodegroups.  Nodegroups store information about how to generate semantic queries about a subgraph of interest.  Nodegroups may also store information such as a SPARQL connection and/or data loading specifications.  More information is [here](https://github.build.ge.com/semtk/semtk-opensource/wiki/Storing-NodeGroups)

**Note**: This feature is not used in the current release of SemTk.

# Results Service

The Results Service was introduced a response to nonuniform running times for various operations. Making these operations asynchronous allowed us to avoid trying to guess timeout values that would be useful while not extreme. The results service was originally intended to allow the writing of results to a cache when an operation was completed. A requester could then look up results by an ID. 

**Note**: This feature is not used in the current release of SemTk.

# Status Service

The Status Service was introduced as a mechanism to check back on the completion of asynchronous tasks. Using the request ID, one could check on the current completion and obtain status messages, if any. The worker process is also able to update this status using the request ID.

**Note**: This feature is not used in the current release of SemTk.

# Hive Service

Provide access to Hive, as an option for data loading.

**Note**: Although a service wrapper is provided, data loading from Hive uses the underlying library code.

# Oracle Service

Provide access to Oracle, as an option for data loading.

**Note**: Although a service wrapper is provided, data loading from Oracle uses the underlying library code.