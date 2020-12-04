
This page provides details about working with specific triplestores.

# Using SemTK with AWS Neptune

SemTK supports the [AWS Neptune triple store](https://aws.amazon.com/neptune/).

### Requirements

* Neptune cluster 
* S3 bucket for uploading data to Neptune

### Configuring SemTK to use AWS Neptune

Add these exports to semtk-opensource/ENV_OVERRIDE, customizing them for your environment:
* export NEPTUNE_UPLOAD_S3_CLIENT_REGION=region
* export NEPTUNE_UPLOAD_S3_BUCKET_NAME=bucket-name
* export NEPTUNE_UPLOAD_S3_AWS_IAM_ROLE_ARN=arn:aws:iam::555555555555:role/app/role-id  (only needed if IAM authentication is enabled)

### Connecting to Neptune

To create a Neptune connection in SPARQLgraph, use these values:

* **Server URL**: the Neptune cluster name (e.g. http://your-cluster-name.us-east-1.neptune.amazonaws.com:8182)
* **Server type**: "neptune"

(TODO: replace image below with "SPARQLgraph load Neptune.jpg")

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/SPARQLgraph%20load.jpg)


# Using SemTK with Apache Fuseki

# Using SemTK with Openlink Virtuoso

