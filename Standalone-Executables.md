The standalone executables jar can be found in the **standaloneExecutables** project in the **target** directory.
This can be used to perform utility functions.

## Load OWL or TTL files to the semantic store

The `BulkLoader` utility loads OWL or TTL files to the semantic store.  This is typically used for loading bulk data (e.g. exports).  It connects to the semantic store directly, without the use of SemTK services.

```
java -cp /YOUR_LOCATION/standaloneExecutables-jar-with-dependencies.jar com.ge.research.semtk.standaloneExecutables.BulkLoader -c sparqlConnection.json -e m0 owlFile.owl -u user -p password
```

## Save nodegroup store to local disk

The `RetrieveFromStore` utility pulls nodegroups from the nodegroup store and stores them (as json files) to local disk.

```
java -cp /YOUR_LOCATION/standaloneExecutables-jar-with-dependencies.jar com.ge.research.semtk.standaloneExecutables.RetrieveFromStore http://server:12056 "regex" /my_folder
```
It is safest to clear /my_folder first, but this is not enforced nor strictly necessary.

The parameters are as follows:
* contact the nodegroup store on **http://server:12056**
* download any nodegroups whose id matches **"regex"**
* download the nodegroups into **/my_folder**.   Note there will be **/my_folder/store_data.csv** and a **.json** file for each nodegroup.

## Load nodegroups to store from local disk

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
