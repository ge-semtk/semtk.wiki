## Query using nodegroup id

Nodegroup IDs can be used to execute queries.  The most common example is a SELECT query.  This will be performed using the NodeGroupExecutionService, which is typically on port 12058.

### Initiate the query

Here is the simplest way to launch a query.

**POST: host:12058/nodeGroupExecution/dispatchSelectById**
```
{  
 "nodeGroupId": "BLAST_GRC_ExpectedFunding",  
 "sparqlConnection": "NODEGROUP_DEFAULT"  
}  
```

For the vast majority of cases, a sparqlConnection should be provided.  It is a JSON string, so all quotes have to be escaped.  This is typically called an _override connection_ and is loaded as part of your app's configuration.

**POST: host:12058/nodeGroupExecution/dispatchSelectById**
```
{  
 "nodeGroupId": "BLAST_GRC_ExpectedFunding",  
 "sparqlConnection":"{
  \"name\":\"My_conn\",
  \"domain\":\"\",
  \"enableOwlImports\":true,
  \"model\":[{
    \"type\":\"neptune\",
    \"url\":\"http://blast-cluster.cluster-ceg7ggop9fho.us-east-1.neptune.amazonaws.com:8182/\",
    \"graph\":\"http://blast-test/model\"
  }],
  \"data\":[{
    \"type\":\"neptune\",
    \"url\":\"http://blast-cluster.cluster-ceg7ggop9fho.us-east-1.neptune.amazonaws.com:8182/\",
    \"graph\":\"http://blast-test/data\"
  }]
 }"  
}  
```

