# Installing

These are instructions to get the SemTK services and UI (SPARQLgraph, SPARQLform) up and running.  It presumes Linux, but can run on Windows as well.

## Set up directories

Create a directory (referred to below as _SEMTK_) for SemTK code.

Create a directory (referred to below as _WEBAPPS_) within your web server (e.g. Tomcat) for the SemTK web app.  Example: `/no_backup/tomcat/apache-tomcat-8.0.18/webapps/semtk`
 
## If you need to install GIT

This might work for you
```
$ sudo yum install git
$ git config user.name “Your Name”
$ git config user.email “You@email.com”`
```
 
## If you need to install Maven

This might work for you

```
$ sudo wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo
$ sudo sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo
$ sudo yum install -y apache-maven
```

## Install a triplestore

Install an open source triple store such as virtuoso or fuseki.

### Install Virtuoso triple store

Virtuoso is available through OpenLink Software.   Installation instructions can be found on: 
[http://virtuoso.openlinksw.com/howto/](http://virtuoso.openlinksw.com/howto/)

### Or, install Fuseki

The latest distribution is at [https://jena.apache.org/download/index.cgi](https://jena.apache.org/download/index.cgi).

Startup instructions are at [https://jena.apache.org/documentation/fuseki2/fuseki-quick-start.html](https://jena.apache.org/documentation/fuseki2/fuseki-quick-start.html)

Create a dataset (e.g. named "SemTK") that persists across Fuseki restarts.

## Get and build the code

```
$ cd SEMTK
$ git clone https://github.com/ge-semtk/semtk.git
$ mvn clean install -DskipTests
```

## Create a local config file
A default configuration file (`.env`) is included with the SemTK code.  Typically, some of the settings in this file will need to be overridden for the local environment.  This should be done by creating a file called `ENV_OVERRIDE`.

For example, the `.env` file contains a placeholder location which is likely non-existent in the new environment:
```
export resultsFileLocation=/tmp/DISPATCH_RESULTS
```
This may be overridden in `ENV_OVERRIDE` to point to an arbitrary environment-specific location:
```
export resultsFileLocation=/directory12345/semtk-results
```

**If you are using Fuseki**: your ENV_OVERRIDE should contain these settings

```
export SERVICES_DATASET_SERVER_URL=http://localhost:3030/SemTK
export SERVICES_DATASET_ENDPOINT_TYPE=fuseki
```

Note: the `ENV_OVERRIDE` file will not be changed if the SemTK code is updated (e.g. with a `git pull`)

## Start the SemTK services:
```
$ ./startServices.sh
```

## Install the SemTK UI:
Presuming you first set up Tomcat or an equivalent web server, and that it serves content from the folder: WEBAPPS...

```
$ ./updateWebapps.sh WEBAPPS
```

### Hit the new URLs

**my.machine.com/sparqlGraph/index.html**

**my.machine.com/sparqlForm/index.html**
 
### Using a reverse proxy instead

If your web machine can only be reached on ports like 80, 8080, 443 then you’ll need to use a reverse proxy.

There are many ways to do this, but here are some example lines for a reverse proxy .conf file (e.g. /etc/httpd/conf.d/default-site.conf)
```
    ProxyPass               /sparqlquery          http://127.0.0.1:12050/
    ProxyPassReverse        /sparqlquery          http://127.0.0.1:12050/

    ProxyPass               /ingestion            http://127.0.0.1:12091/
    ProxyPassReverse        /ingestion            http://127.0.0.1:12091/
```
In this case, the services are running on the same machine as the web server.   If they a running somewhere else, use that url  or IP instead of 127.0.0.1.   Your configuration file will already have a line for:
```
    ProxyPass               /            http://127.0.0.1:8080/
```
(but it might not direct to port 8080).  In any event, make sure the lines are inserted into the reverse proxy config file before this default line.

When using a reverse proxy, the urls in the “Configuration” step above would change to use the new urls instead of the port numbers:
```
url : "http://my.machine.ge.com/ingestion/ingestion/",                       
url : "http://my.machine.ge.com/sparqlquery/sparqlQueryService/",
``` 

## Load OWL models into triple store

The following OWL models are needed.  They can be found under `sparqlGraphLibrary/src/main/semantics/`.
* `serviceJob.owl`: stores job status. Typically loaded to dataset `http://research.ge.com/semtk/services`
* `prefabNodeGroup.owl`: Used by the node group store service to store nodegroups.  Typically loaded to dataset `http://research.ge.com/knowledge/prefab`

## Stop the SemTK services:
```
$ ./stopServices.sh
```

## Installing outside GE firewall (e.g. AWS)

build GE and opensource projects inside the GE firewall

in the top-level folder of each project, scp to bastion.
```
$ ./buildServiceJars.sh
$ scp *.gz you@bastion:~/
```

from your bastion, scp to node
```
$ scp *.gz you@node.ip:~/
```

on the node, move to desired directory and extract each file:
```
$ gunzip semtk1.tar.gz
$ tar -xvf semtk1.tar
```

setup httpd [aws docs](https://docs.aws.amazon.com/efs/latest/ug/wt2-apache-web-server.html)
* start http:  sudo service httpd start
* find root directory for server:  grep DocumentRoot /etc/httpd/conf/httpd.conf
* we'll refer to this folder (e.g. /var/www/html) as **WEBAPPS** for the rest of these instructions

Set up /etc/httpd/conf.d/default-site.conf as outlined above in the "proxy" section.

setup in the os directory, and ENV_OVERRIDE file that looks something like this:
```
# I needed to copy this whole folder to the node
export storeTemplateLocation=/run/semtk/semtk-opensource/sparqlGraphLibrary/src/main/resources/nodegroups/store.json

# TODO: I needed to create this folder
export resultsFileLocation=/tmp/DISPATCH_RESULTS

# TODO: on this host I can't find a name that works
export HOST_IP=10.200.100.200
export WEB_INGESTION_HOST=${HOST_IP}
export WEB_SPARQL_QUERY_HOST=${HOST_IP}
export WEB_STATUS_HOST=${HOST_IP}
export WEB_RESULTS_HOST=${HOST_IP}
export WEB_DISPATCH_HOST=${HOST_IP}
export WEB_HIVE_HOST=${HOST_IP}
export WEB_NODEGROUPSTORE_HOST=${HOST_IP}
export WEB_ONTOLOGYINFO_HOST=${HOST_IP}
export WEB_NODEGROUPEXECUTION_HOST=${HOST_IP}
export WEB_NODEGROUP_HOST=${HOST_IP}

# set the ports to use a proxy
export WEB_NODEGROUP_PORT=80/nodegroup
export WEB_INGESTION_PORT=80/ingestion
export WEB_SPARQL_QUERY_PORT=80/sparqlquery
export WEB_STATUS_PORT=80/status
export WEB_RESULTS_PORT=80/results
export WEB_HIVE_PORT=80/hive
export WEB_DISPATCH_PORT=80/dispatch
export WEB_NODEGROUPSTORE_PORT=80/nodegroupstore
export WEB_ONTOLOGYINFO_PORT=80/ontologyinfo
export WEB_NODEGROUPEXECUTION_PORT=80/nodegroupexec

# this is the only way to load a GE-specific variable that is needed in semtk-oss
export DISPATCHER_CLASS_NAME=com.ge.research.semtk.sparqlX.dispatch.EdcDispatcher

# set this to FQDN in order to get maximum speed to DGX within GE network
export resultsBaseURL=http://10.200.100.200/${PORT_SPARQLGRAPH_RESULTS_SERVICE}


```

TODO: I needed to edit semtk-opensource .fun because the **host** function didn't work
```
function sethostname
{
                export HOST_NAME=$(hostname)
}
```
In semtk-ge:    sudo ./updateWebapps-GE.sh /var/www/html

export JAVA_HOME=/usr

In semtk-opensource: ./startServices.sh


## Bonus: Docker support

Some of the modules in semTK contain scripts that allow those modules to be containerized using Docker. A containerized module would contain a Dockerfile in its directory.
For back-end services a Docker image can only be built after the jar for that service has been built.
The following is a description of typical Docker-related scripts:
* env.sh - defines environment variables used by other scripts
* build.sh - builds the Docker image
* run.sh - runs this service in a Docker container
* logs.sh - shows Docker container logs
* stop.sh - stops and removes the Docker container
* push.sh - pushes the image to a Docker registry
* pull.sh - pulls the image from a Docker registry
* status.sh - shows whether a Docker container is present and its status
* bash.sh - opens a bash shell into the Docker container while it is running
* entrypoint.sh - script that gets embedded in the Docker image, meant for execution inside the container only for starting the service

# Distributing binaries

After building, binaries may be distributed to additional machines.

* move the distribution/target/*.tar.gz file to the new machine
* mv or rename semtk-opensource and save ENV_OVERRIDE if the installation has overrides
* **gunzip**
* **tar xfv file.tar** will create semtk-opensource directory and populate it
* restore ENV_OVERRIDE, if appropriate
* perform updateWebapps as described above
* restart services as described above
