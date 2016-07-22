SemTk includes a number of webservice components intended to simplify interaction with the semantic web underpinnings. These are built as Springboot microservices. The following is a basic overview of each webservice. More detailed documentation on the individual services and expected IO will be included on individual pages.

The included webservices are:

1. <a href=https://github.com/ge-semtk/semtk/wiki/Docs:Webservice-Documentation#query-service>Query Service</a>

2. Ingestion Service

3. Results Service

4. Status Service

#Query Service

In our experience, different triple stores behaved differently for some operations. This was particularly the case when determining the default return encapsulation and error handling. In order to allow for more predictable interactions, the Query Service was introduced. This wraps calls to the triple stores and provides functionality to handle parameter naming for inputs, enforcing an output format, and basic error handling. Calling through a single point also allowed us to improve the user experience by providing some useful functionality as callable methods, acting as shortcuts allowing users to perform these actions without writing SPARQL queries.

