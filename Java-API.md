
# SemTK Java API

The sparqlGraphLibrary jar contains the SemTK core code, including Java clients to call SemTK REST Services.  

The jar will be named like this: `sparqlGraphLibrary-X.X.X-SNAPSHOT.jar`, and may be found:
1. in a Maven Central Release, or
1. as a snapshot jar on Sonatype (see below), or
1. in a built SemTK distribution under `sparqlGraphLibrary/target/`.

### Accessing from Sonatype

To use a snapshot jar from Sonatype, find **sparqlGraphLibrary** jars on [sonatype Nexus Repo Manager](https://oss.sonatype.org/#nexus-search;quick~sparqlGraphLibrary), or perform a more general search of [semtk jars on sonatype](https://oss.sonatype.org/#nexus-search;quick~semtk).  Copy the desired dependency from the **Maven** tab into your pom.xml. The Sonatype repos can be placed into your pom.xml as shown here (alternatively, in your .m2/settings.xml).
```
<repository>
    <id>sonatype</id>
    <url>https://oss.sonatype.org/service/local/staging/deploy/maven2/</url>
</repository>
<snapshotRepository>
    <id>sonatype</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots</url>
</snapshotRepository>
```
### Demo

The most commonly used features of the SemTK Java API are demonstrated in [JavaApiDemo.java](https://github.com/ge-semtk/semtk/blob/master/sparqlGraphLibrary/src/main/java/com/ge/research/semtk/demo/JavaApiDemo.java).  This demo can be run with the command:

`java -cp PATH_TO_SEMTK/standaloneExecutables/target/standaloneExecutables-jar-with-dependencies.jar: com.ge.research.semtk.demo.JavaApiDemo fuseki http://localhost:3030/DATASET`
### Javadocs

Javadocs for the SemTK Java API are [here](https://github.com/ge-semtk/semtk/blob/master/sparqlGraphLibrary/doc/index.html)



# SemTK "Standalone Executables"

SemTK also includes some utility functions that can be run as standalone applications from the command line.

The standalone executables jar may be found:
* as a [GitHub Release](https://github.com/ge-semtk/semtk/releases) artifact (e.g. `semtk-opensource-v2.3.0-20201202-standaloneExecutables.jar`), or
* in any built distribution of SemTK, as `standaloneExecutables/target/standaloneExecutables-jar-with-dependencies.jar`

Below are some of the available standalone executable features:

### Load OWL or TTL files to the semantic store

The `BulkLoader` utility loads OWL or TTL files to the semantic store.  This is typically used for loading bulk data (e.g. exports).  It connects to the semantic store directly, without the use of SemTK services.

```
java -cp /YOUR_LOCATION/standaloneExecutables-jar-with-dependencies.jar com.ge.research.semtk.standaloneExecutables.BulkLoader -c sparqlConnection.json -e m0 owlFile.owl -u user -p password
```

### Save nodegroup store to local disk

The `RetrieveFromStore` utility pulls nodegroups from the nodegroup store and stores them (as json files) to local disk.

```
java -cp /YOUR_LOCATION/standaloneExecutables-jar-with-dependencies.jar com.ge.research.semtk.standaloneExecutables.RetrieveFromStore http://server:12056 "regex" /my_folder
```
It is safest to clear /my_folder first, but this is not enforced nor strictly necessary.

The parameters are as follows:
* contact the nodegroup store on **http://server:12056**
* download any nodegroups whose id matches **"regex"**
* download the nodegroups into **/my_folder**.   Note there will be **/my_folder/store_data.csv** and a **.json** file for each nodegroup.

### Load nodegroups to store from local disk

The `StoreNodeGroup` utility loads to the nodegroup store from local disk.

```
java -cp /MACH/Materia/SemTK-loader/standaloneExecutables-jar-with-dependencies.jar com.ge.research.semtk.standaloneExecutables.StoreNodeGroup http://server:12056 /my_folder/store_data.csv
java -cp /MACH/Materia/SemTK-loader/standaloneExecutables-jar-with-dependencies.jar com.ge.research.semtk.standaloneExecutables.StoreNodeGroup http://server:12056 /my_folder/store_data.csv /path/to/SPARQLConnection.json
```

The parameters are as follows:
* contact the nodegroup store on **http://server:12056**
* upload nodegroups specified in **/my_folder/store_data.csv** using their **.json** files specified therein
* optionally override SPARQL connection (if provided as 3rd parameter)
* overwrite any existing entries in the nodegroup store

