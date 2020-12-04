
# SemTK Java API (sparqlGraphLibrary)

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
```
java -cp PATH_TO_SEMTK/standaloneExecutables/target/standaloneExecutables-jar-with-dependencies.jar: com.ge.research.semtk.demo.JavaApiDemo fuseki http://localhost:3030/DATASET
```
### Javadocs

Javadocs for the SemTK Java API are [here](https://github.com/ge-semtk/semtk/blob/master/sparqlGraphLibrary/doc/index.html)


# "Standalone Executables" jar

SemTK also offers some utility functions that can be run as standalone applications from the command line.

This jar may be found:
* as a [GitHub Release](https://github.com/ge-semtk/semtk/releases) artifact (e.g. `semtk-opensource-v2.3.0-20201202-standaloneExecutables.jar`), or
* in any built distribution of SemTK, as `standaloneExecutables/target/standaloneExecutables-jar-with-dependencies.jar`
