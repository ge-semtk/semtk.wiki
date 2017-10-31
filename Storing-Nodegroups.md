This page documents how to use the Nodegroup Store Service.  Nodegroups contain information about how to generate semantic queries about a subgraph of interest.  Nodegroups may also contain information such as a SPARQL connection and/or data loading specifications.  The Nodegroup Store Service services allows users to store nodegroups for possible future execution.

### To store a nodegroup using SparqlGraph

To store a nodegroup, create a query in SparqlGraph, and then use menu option Nodegroup > Save To Store.

To confirm that the nodegroup stored successfully, load it using the menu option Nodegroup > Load From Store.

### To store a nodegroup using service endpoints (for reference only, should not be needed in most cases)

To store a nodegroup, use the `/nodeGroupStore/storeNodeGroup` endpoint, which requires input like in the sample below.  
```
{
  "name": "GetMachineTestInfo",
  "creator": "Jane Smith",
  "comments": "Retrieve ids, dates, and personnel for machine tests",
  "jsonRenderedNodeGroup": "...paste long string here - see below..."
}
```
Get the jsonRenderedNodegroup string by creating a query using SparqlGraph and downloading it to a file. (When testing with Swagger, need to escape the double-quotes (substitute `\"` for `"`), eliminate line returns and tabs (substitute spaces for `\n`, `\r`, `\t`), and replace `..` with `.`)

After storing the nodegroup, the user can confirm that it worked by using the /nodeGroupStore/getNodeGroupById endpoint, with the following input, which will display the stored nodegroup.
```
{
  "id": "GetMachineTestInfo"
}
```