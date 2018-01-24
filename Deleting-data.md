This page documents how to delete data from the triple store.

## Deleting a whole dataset
To remove all data from a given dataset, use the Clear Graph feature on the SparqlGraph Import tab.

## Deleting data with a given prefix from a dataset
To remove all data with a given prefix from a given dataset, use the Clear Prefix feature on the SparqlGraph Import tab.

## Deleting a specific subset of data from a dataset
To delete a specific subset of data, you may create a nodegroup that specifies deletion modes for nodes, attributes, and links between nodes.  

**To indicate that triples for a node should be deleted, **

**To indicate that individual attributes should be deleted,**
 
**To indicate that a link between nodes should be deleted,** click on the link.  This opens a dialog.  Using the "Delete query" dropdown, select "Mark for delete".  _Note: the "delete this link" checkbox is unrelated, and is used to remove the link from the nodegroup-in-progress.  It will be renamed "remove this link"_
![](../raw/master/documentationFiles/deleteNodegroupLink.jpg)

Once the nodegroup is created, with deletes specified as above, the nodegroup can be run as a "delete" query (versus, for example, the usual "select distinct" query) within SparqlGraph, which will generate and run the corresponding SPARQL DELETE query on the designated data.  _Care must be taken when toggling between running a nodegroup as a delete query and a select query, to avoid unintentionally deleting data._