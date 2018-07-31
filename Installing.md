# Installing

These are instructions to get the SemTK services and web apps (SPARQLgraph, SPARQLform) up and running.  It presumes Linux, but can run on Windows as well.

## Set up directories

Create a directory (referred to below as _SEMTK_) for SemTK code.

Create a directory (referred to below as _WEBAPPS_) within your web server (e.g. Tomcat) for the SemTK web app.  
Example: `/no_backup/tomcat/apache-tomcat-8.0.18/webapps/semtk`
 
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
 
## Get and build the code

```
$ cd SEMTK
$ git clone https://github.com/ge-semtk/semtk.git
$ mvn clean install -DskipTests
```

## Create a local config file
A default configuration file (`.env`) is included with the SemTK code.  Typically, some of the settings in this file will need to be overridden for the local environment.  This should be done by creating a file called `ENV_OVERRIDE`.

For example, the `.env` file contains
```
export resultsFileLocation=/tmp/DISPATCH_RESULTS
```
This may be overridden in `ENV_OVERRIDE` to point to an arbitrary environment-specific location:
```
export resultsFileLocation=/directory12345/semtk-results
```

Note: the `ENV_OVERRIDE` file will not be changed if the SemTK code is updated (e.g. with a `git pull`)

## Start the SemTK services:
```
$ ./startServices.sh
```
 

## Install the SemTK UI:
```
$ ./updateWebapps.sh WEBAPPS
```
The output from this command will include messages like below.  Inspect each entry and configure for the correct server. Some (but not all) of these configurations are listed below.
```
WARNING: file needs to be modified for local configuration: /no_backup/tomcat/apache-tomcat-8.0.18/webapps/*
```
SPARQLgraph and SPARQLform use a number of services whose ports are determined in startServices.sh.

You must change two configuration files so that the urls of the services point to your machine:

_WEBAPPS_/sparqlGraph/main-oss/sparqlgraphconfigOss.js :
```
service : {
                ingestion :{
                        url : "http://my.machine.com:12091/ingestion/",
                },

                sparqlQuery:{
                        url : "http://my.machine.com:12050/sparqlQueryService/",
                },
                ...
        },
```
_WEBAPPS_/sparqlForm/main-oss/sparqlformconfig.js :
```
services : {
                        "query" : {
                                "url" : "http://my.machine.com:12050/sparqlQueryService/",
                        },
                        ...
                },
```
Hit the new URLs

**My.machine.com/sparqlGraph/index.html**

**My.machine.com/sparqlForm/index.html**
 
Using a reverse proxy instead

If your web machine can only be reached on ports like 80, 8080, 443 then you’ll need to use a reverse proxy.

There are many ways to do this, but here are some example lines for a reverse proxy .conf file:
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
## Bonus: installing virtuoso

Virtuoso is available through OpenLink Software.   Installation instructions can be found on: 
[http://virtuoso.openlinksw.com/howto/](http://virtuoso.openlinksw.com/howto/)
 
## Recipe: updating from github

```
$ cd SEMTK
$ git pull

  ** Or if you have changed things and want to overwrite changes:**
   $ git fetch –all
   $ git reset –hard origin/master

$ chmod +x ./*.sh
$ mvn clean install -DskipTests
$ ./stopSparqlgraphServices.sh
$ ./startSparqlgraphServices.sh
$ sudo ./updateWebapps.sh WEBAPPS
```

Unless the configuration files have changed on github, this will preserve your local configuration.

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
