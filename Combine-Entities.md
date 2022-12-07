SemTK provides support for **combining** entities as part of an overall entity-resolution pipeline.  The logic for deciding which entities are equal is left to domain-specific tools.   SemTK provides **Combine Entities** functionality to:
1. store relationships showing identical entities
2. combine the entities

# Storing SameAs relationships

SemTK provides a simple model in [EntityResolution.sadl](https://github.com/ge-semtk/semtk/blob/master/sparqlGraphLibrary/src/main/resources/semantics/SADL/EntityResolution.sadl) and [EntityResolution.owl](https://github.com/ge-semtk/semtk/blob/master/sparqlGraphLibrary/src/main/resources/semantics/OwlModels/EntityResolution.owl).

An instance of the **SameAs** class can be ingested to declare two other instances the same.  It contains the properties:
* **target** which indicates the "main" instance
* **duplicate** which indicates a "duplicate" instance

An application that performs entity resolution may ingest instances of **SameAs** using normal SemTK ingestion tools.   The class may be extended with a subclass containing additional information.  Be aware that this will be deleted during the combining process.   The properties may be extended to sub-properties for clarity.

## SameAs rules and chaining

An error occurs if a **duplicate** is not of a type that is a subclass of the **target** instance's type.

**SameAs** relationships may be chained, but these are considered errors:
* An object is a **duplicate** to two **targets**
* A chain of **SameAs** relationships is circular
* Cardinality violations where a **SameAs** instance does not have exactly **1 target** and **1 duplicate**

# Combine Entities

Combining entities is currently accessed through **[semtk-python3](https://github.com/ge-semtk/semtk-python3).combine_entities_in_conn()** or the REST API for **/nodeGroupExecution/dispatchCombineEntitiesInConn**




