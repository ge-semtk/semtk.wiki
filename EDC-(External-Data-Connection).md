## EDC Overview

SemTK provides functionality for Ontology-based Data Access (OBDA), enabling semantics-based access to data external to the triple store.  In SemTK, this functionality is referred to as EDC ("external data connection").  

As shown below, EDC is enabled by placing into the triple store metadata about how to access external data stores.  When a user submits a query, the EDC functionality transparently retrieves the data from either the triple store, or if necessary, from external stores as well.  Thus, the user has a single point of access for retrieving data from multiple stores, in domain terms.

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/EDC-1.JPG)