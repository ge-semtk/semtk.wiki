
## Getting SemTK

SemTk is not yet hosted on artifactory or other jar repositories.  Use one of these options to get a copy.

### Clone and build with maven

Clone this repo and perform a build using maven.

Use these lines in your new project's pom.xml

```
<dependency>
	<groupId>com.ge.research.semtk</groupId>
	<artifactId>sparqlGraphLibrary</artifactId>
	<version>2.2.1-SNAPSHOT</version> 
</dependency>
```

### Use a standalone Jar

A pre-build version of SemTk including (prebuilt docker containers) will contain **standaloneExecutables/target/standaloneExecutables-jar-with-dependencies.jar**

This jar can be extracted and added to your new project's CLASS_PATH.

## Java API Demo

The module [sparqlGraphLibrary](https://github.com/ge-semtk/semtk/tree/master/sparqlGraphLibrary) contains java clients which perform SemTk operations via REST calls.

The most commonly used features of SemTk are demonstrated in [JavaApiDemo.java](https://github.com/ge-semtk/semtk/blob/master/sparqlGraphLibrary/src/main/java/com/ge/research/semtk/demo/JavaApiDemo.java)

This demo can be run with the command:

```
java -cp PATH_TO_SEMTK/standaloneExecutables/target/standaloneExecutables-jar-with-dependencies.jar: com.ge.research.semtk.demo.JavaApiDemo fuseki http://localhost:3030/DATASET
```

## Java Docs

See the SemTk API [javadocs]((https://github.com/ge-semtk/semtk/blob/master/sparqlGraphLibrary/doc/index.html)
