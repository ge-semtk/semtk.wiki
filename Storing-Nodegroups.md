This page documents how to use the Nodegroup Store Service.  Nodegroups contain information about how to generate semantic queries about a subgraph of interest.  Nodegroups may also contain information such as a SPARQL connection and/or data loading specifications.  The Nodegroup Store Service services allows users to store nodegroups for possible future execution.

To store a nodegroup, use the `/nodeGroupStore/storeNodeGroup` endpoint, which requires input like in the sample below.  
```
{
  "name": "GetMachineTestInfo",
  "creator": "Jane Smith",
  "comments": "Retrieve ids, dates, and personnel for machine tests",
  "jsonRenderedNodeGroup": "...paste long string here - see below..."
}
```
Use the SparqlGraph UI to get a string representation of the nodegroup of interest.  Create the query using the SparqlGraph UI, and download it to a file. (When testing with Swagger, need to escape the double-quotes (substitute `\"` for `"`) and eliminate line returns and tabs (substitute spaces for `\n`, `\r`, `\t`)).  Then paste the resulting string as the jsonRenderedNodeGroup value above.

After storing the nodegroup, the user can confirm that it worked by using the /nodeGroupStore/getNodeGroupById endpoint, with the following input, which will display the stored nodegroup.
```
{
  "id": "GetMachineTestInfo"
}
```