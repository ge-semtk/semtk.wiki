This page documents how to delete data from the triple store.

## Deleting a whole dataset
To remove all data from a given dataset, use the Clear Graph feature on the SparqlGraph Import tab.

## Deleting data with a given prefix from a dataset
To remove all data with a given prefix from a given dataset, use the Clear Prefix feature on the SparqlGraph Import tab.

## Deleting a specific subset of data from a dataset
To delete a specific subset of data, you may create a nodegroup that specifies deletion modes for nodes, attributes, and links between nodes.  

_TODO: deletion modes for a node_
_TODO: deletion for attributes_
_TODO: deletion for links between nodes_

Once the nodegroup is created, with deletes specified as above, the nodegroups can be run as a "delete" query (versus, for example, the usual "select distinct" query) within SparqlGraph, which will generate and run the corresponding SPARQL DELETE query on the designated data.  _Care must be taken when toggling between running a nodegroup as a delete query and a select query, to avoid unintentionally deleting data._