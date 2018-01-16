There are two ways in which SemTK queries can be executed: 1) using the UI and 2) using the Nodegroup Execution Service.  This page describes the latter.

The Nodegroup Execution Service allows users to identify a query that needs to be executed repeatedly, where the attributes remain constant but the constraints applied to those attributes may change.  The user stores this query in a nodegroup, and then executes the nodegroup when needed using varying runtime constraints.

This page documents how to use the Nodegroup Store Service.  Nodegroups contain information about how to generate semantic queries about a subgraph of interest.  Nodegroups may also contain information such as a SPARQL connection and/or data loading specifications.  The Nodegroup Store Service services allows users to store nodegroups for possible future execution.

### To store a nodegroup using SparqlGraph

To store a nodegroup, create a query in the SparqlGraph or SparqlForm UI, and then use menu option Nodegroup > Save To Store.  Some attributes of the nodegroup may be designated as runtime-constrainable.  These can be populated at run time each time the query is executed, and can vary with each execution.  When the user stores the nodegroup, he gives it an ID for future reference. _Example: create a nodegroup called "GetMachineTestInfo" to retrieve ids, dates, and personnel for machine tests.  Designate the date and personnel attributes as runtime-constrainable._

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

## Executing a stored nodegroup
The user executes the stored nodegroup, referencing it by ID and providing the runtime constraints for this execution. _Example: Execute "GetMachineTestInfo" for tests run in 2006 by Bob Smith.  Execute "GetMachineTestInfo" for tests run in 2010 or 2011 by Theresa Jones"._

To execute a stored nodegroup, use the `/nodeGroupExecution/dispatchById` endpoint.  Sample input is like this:
```
{
  "nodeGroupId": "GetMachineTestInfo",
  "runtimeConstraints": "[ { \"SparqlID\" : \"?personnel\", \"Operator\" : \"MATCHES\", \"Operands\" : [\"Bob Smith\"] } ]",
  "sparqlConnection": "{   \"name\": \"MachineTests\",   \"type\": \"virtuoso\",   \"dsURL\": \"http://localhost:2420\",   \"dsKsURL\": \"\",   \"dsDataset\": \"http://research.ge.com/machineTestDataset\",   \"domain\": \"http://research.ge.com\"  }"
}
```
The output is a job id, like this:
```
{
  "message": "operations succeeded.",
  "status": "success",
  "simpleresults": {
    "JobId": "req_61fc3f28-a8d2-4183-9d66-21fd7423492a"
  }
}
```
While running, the job status can be checked using the `nodeGroupExecution/getJobCompletionPercentage` endpoint.
When complete, the location of results can be found using the `/nodeGroupExecution/getResultsLocation` endpoint, which gives a CSV file location containing query results.

### Runtime constraints

Supported runtime-constrainable types are as follows (from `com.ge.research.semtk.load.utility.ImportSpecHandler`):
```
//   from the XSD data types:
//   string | boolean | decimal | int | integer | negativeInteger | nonNegativeInteger | 
//   positiveInteger | nonPositiveInteger | long | float | double | duration | 
//   dateTime | time | date | unsignedByte | unsignedInt | anySimpleType |
//   gYearMonth | gYear | gMonthDay;
             
//   added for the runtimeConstraint:
//   NODE_URI
```

Supported runtime constraint operations are as follows (from `com.ge.research.semtk.belmont.runtimeConstraints.SupportedOperations`):
```
MATCHES,                // value matches one of the operands (accepts collections)
REGEX,                  // value matches the string indicated by the given operand
GREATERTHAN,            // value is greater than the operand
GREATERTHANOREQUALS,    // value is greater than or equal to the operand
LESSTHAN,               // value is less than the operand
LESSTHANOREQUALS,       // value is less than or equal to the operand
VALUEBETWEEN,           // value is between the given operands, including both endpoints
VALUEBETWEENUNINCLUSIVE // value is between the given operands, not including endpoints
```