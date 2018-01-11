# Testing

## To run unit tests only
```
$ mvn test
```

## To run integration tests (*_IT.java) only
* Start Virtuoso if needed.  By default, the tests look for Virtuoso at localhost:2420.
* Start SemTK services as specified in the "Make and Start Services" section of [Installing](https://github.build.ge.com/semtk/semtk-opensource/wiki/Installing) (be sure to use `./startServices.sh`) 
* Configure integration tests if needed: `sparqlGraphLibrary/src/test/resources/integrationtest.properties`
```
$ mvn failsafe:integration-test
```
