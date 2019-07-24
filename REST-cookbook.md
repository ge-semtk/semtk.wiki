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

A successful response will return a JobId:

```
{
  "message": "operations succeeded.",
  "status": "success",
  "simpleresults": {
    "JobId": "req_2e5089be-ac98-4cf9-8492-f57b77b3c0c0"
  }
}
```

A failure at the HTTP level may have a **status **number and **error **and **message**:

```
{
  "timestamp": "2019-07-24T20:02:26.035+0000",
  "status": 400,
  "error": "Bad Request",
  "message": "JSON parse error: Unexpected character ('{' (code 123))",
  "path": "/nodeGroupExecution/dispatchSelectById"
}
```

Where a failure inside SemTK has a **status** of "failure" and a **rationale**
```
{
  "message": "operations failed.",
  "rationale": "service: nodeGroupExecutionService method: dispatchAnyJobById() threw java.lang.Exception Could not find nodegroup with id: BLAST_GRC_ExpectedFunding NOPE\ncom.ge.research.semtk.api.nodeGroupExecution.NodeGroupExecutor.dispatchJob(NodeGroupExecutor.java:376)\ncom.ge.research.semtk.services.nodeGroupExecution.NodeGroupExecutionRestController.dispatchAnyJobById(NodeGroupExecutionRestController.java:475)\ncom.ge.research.semtk.services.nodeGroupExecution.NodeGroupExecutionRestController.dispatchSelectJobById(NodeGroupExecutionRestController.java:604)\n...",
  "status": "failure"
}
```

### Wait for asynchronous job

Once a job is successfully launched, track it's call with **/waitForPercentOrMsec** which will return when either **maxWaitMsec** passes or the job reaches **percentComplete**.   You want **maxWaitMsec** to be short enough to avoid any timeout at the HTTP layer.  **percentComplete** may simply set to 100, or it can be changed incrementally in order to control a status bar in your app.

**POST: host:12058/nodeGroupExecution/waitForPercentOrMsec**
```
{  
 "jobId":"req_2e5089be-ac98-4cf9-8492-f57b77b3c0c0",  
 "maxWaitMsec":10000,
 "percentComplete":5
}
```

A response will take the form:
```
{
  "message": "operations succeeded.",
  "status": "success",
  "simpleresults": {
    "percentComplete": "100"
  }
}
```

If **simpleresults.percentComplete** is less than 100, make repeated calls until it reaches 100.

A sample failure has **status** of "failure" and a **rationale**.
```
{
  "message": "operations failed.",
  "rationale": "nodeGroupExecutionService/waitForPercentOrMsec threw java.lang.Exception Can't find Job Xreq_2e5089be-ac98-4cf9-8492-f57b77b3c0c0\ncom.ge.research.semtk.edc.JobTracker.getJobPercentComplete(JobTracker.java:179)\ncom.ge.research.semtk.edc.JobTracker.waitForPercentOrMsec(JobTracker.java:1195)\ncom.ge.research.semtk.services.nodeGroupExecution.NodeGroupExecutionRestController.waitForPercentOrMsec(NodeGroupExecutionRestController.java:303)\n...",
  "status": "failure"
}
```



