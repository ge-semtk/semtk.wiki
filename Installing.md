# Installing SPARQLgraph & SPARQLform on a LINUX server

This document should get the web apps and services running on your web server.
It presumes LINUX, but should easily translate to other web servers.
 
## Set up directories

You should have a semtk folder, referred to herein as _SEMTK_.

Your web server should have a webapps folder, referred to herein as _WEBAPPS_.
 
## If you need to install GIT

This might work for you
```
$ Sudo yum install git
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
 
## Installing semtk

This will get everything:
```
$ cd SEMTK
$ git clone https://github.com/ge-semtk/semtk.git
```
 

## Make and start the services:
```
$ mvn clean install -DskipTests
$ chmod +x *.sh
$ sudo 
./startServices.sh
```
 

## Install the SparqlGraph UI your server (might need sudo):
```
$ ./updateWebapps.sh WEBAPPS
```
The output from this command will include messages like below.  Inspect each entry and configure for the correct server. Some (but not all) of these configurations are listed below.
```
WARNING: file needs to be modified for local configuration: /no_backup/tomcat/apache-tomcat-8.0.18/webapps/*
```

## Configuration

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
