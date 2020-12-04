
# sparqlGraphLibrary jar

The sparqlGraphLibrary jar (e.g. `sparqlGraphLibrary-X.X.X-SNAPSHOT.jar`) contains the SemTK core code, including Java clients to call SemTK REST Services. 

It may be found 1) in a Maven Central Release 2) as a snapshot jar on Sonatype or 3) in a built SemTK distribution under `sparqlGraphLibrary/target/`.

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

# "Standalone Executables" jar

A pre-built version of SemTk including will contain **standaloneExecutables/target/standaloneExecutables-jar-with-dependencies.jar**

This jar can be extracted and added to your new project's CLASS_PATH.

## Java API Demo

The module [sparqlGraphLibrary](https://github.com/ge-semtk/semtk/tree/master/sparqlGraphLibrary) contains Java clients which perform SemTK operations via REST calls.

The most commonly used features of SemTK are demonstrated in [JavaApiDemo.java](https://github.com/ge-semtk/semtk/blob/master/sparqlGraphLibrary/src/main/java/com/ge/research/semtk/demo/JavaApiDemo.java)

This demo can be run with the command:

```
java -cp PATH_TO_SEMTK/standaloneExecutables/target/standaloneExecutables-jar-with-dependencies.jar: com.ge.research.semtk.demo.JavaApiDemo fuseki http://localhost:3030/DATASET
```

## Java Docs

See the SemTK API [javadocs](https://github.com/ge-semtk/semtk/blob/master/sparqlGraphLibrary/doc/index.html)
