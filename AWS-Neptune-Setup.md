AWS Neptune may be used as the triple store (e.g. in place of Virtuoso or others).

The first step is for your cloud admin to set up Neptune on the cluster.   You will also need to configure an S3 bucket.

## Connecting to Neptune

To use SPARQLgraph to query data from Neptune, use these values in the Connection->Load dialog:

**Server URL** should be entered in the form:  http://your-cluster-name.us-east-1.neptune.amazonaws.com:8182

**Server type** should be entered as "neptune"
