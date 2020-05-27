The standalone executables jar can be found in the **standaloneExecutables **project in the **target** directory.
This can be used to perform utility functions.

## Save nodegroup store to local disk

This function pulls from the nodegroup store and stores to local disk.

```
java -cp /YOUR_LOCATION/standaloneExecutables-jar-with-dependencies.jar com.ge.research.semtk.standaloneExecutables.RetrieveFromStore http://server:12056 "regex" /my_folder
```
It is safest to clear /my_folder first, but this is not enforced nor strictly necessary.

The paramaters are interpreted as follows:
* contact the nodegroup store on **http://server:12056**
* download any nodegroups whose id matches **"regex"**
* download the nodegroups into **/my_folder**.   Note there will be **/my_folder/store_data.csv** and a **.json** file for each nodegroup.

## Load nodegroups to store from local disk

This function loads to the nodegroup store from local disk.

```
java -cp /MACH/Materia/SemTK-loader/standaloneExecutables-jar-with-dependencies.jar com.ge.research.semtk.standaloneExecutables.StoreNodeGroup http://server:12056 /my_folder/store_data.csv
java -cp /MACH/Materia/SemTK-loader/standaloneExecutables-jar-with-dependencies.jar com.ge.research.semtk.standaloneExecutables.StoreNodeGroup http://server:12056 /my_folder/store_data.csv /path/to/SPARQLConnection.json
```

The parameters are interpreted as follows:
* contact the nodegroup store on **http://server:12056**
* upload nodegroups specified in **/my_folder/store_data.csv** using their **.json** files specified therein
* optionally override SPARQL connection (if provided as 3rd parameter)
* overwrite any existing entries in the nodegroup store
