# Install a triplestore (Opensource virtuoso is recommended)

## Background: basic architecture of SemTk:
* your browser loads javascript from semtk.research.ge.com
* browser executes javascript and makes REST calls to semtk.research.ge.com
* semtk.research.ge.com services make HTTP calls to a triplestore

[semtk.research.ge.com](http://semtk.research.ge.com/) provides:
* up-to-date [SPARQLgraph](http://semtk.research.ge.com/sparqlGraph/main-oss/sparqlGraph.html) app and java rest services running 24x7 on a single AWS node
* an opensource virtuoso instance that is cleaned out and reset every night
* data and nodegroups (queries and ingest templates) can be saved to triplestore via the nodegroup store

Given this architecture, the AWS node is likely to support a group of serveral dozen concurrent users without issue.  However, the triplestore is only meant to be temporary.  You will need to use your own instance of a triplestore in order to save data and nodegroups inside the system.

## Installing your own triplestore: Opensource Virtuoso

### Requirements:
* a machine with a static ip or fully qualified domain name that is accessible from the outside world.  
> If you do not have this, you'll need to install a local copy of the entire SemTK system as described in ["Installing"](../Installing) 

### Installing:
* Virtuoso instructions for LINUX or windows are found on the ["virtuoso site"](http://vos.openlinksw.com/owiki/wiki/VOS/VOSBuild)

### Testing:
* open [SPARQLgraph](http://semtk.research.ge.com/sparqlGraph/main-oss/sparqlGraph.html) from semtk.research.ge.com
* pull the connection->load menu, and the following appears
![load screen](../raw/master/documentationFiles/documentationFiles/SPARQLgraph-load.jpg)
