This page is a collection of ideas for next improvements and new directions for SPARQLgraph.

### Beyond Virtuoso
The **File->Load** dialog currently shows Fuseki and SADL Server, but they are not fully supported.

Support can be added in the Java code.   Perhaps the load dialog could have a drop-down menu instead of the radio buttons.

Expanding to SPARQL 1.1 compliant endpoints should have only minor issues such as:
* different recipe for the URLs for regular, auth, and owl upload queries
* nuances in the JSON returned from queries

### "Basic" Query Improvements
Queries could be made more expressive with a number of straight-forward improvements:
* saving a LIMIT instead of defaulting to 50
* allowing edges to be optional in addition to properties

Likewise the constraint dialog could
* assist with comparing properties' values to each other (e.g. ?startDate < ?endDate)
* perform syntax checking to prevent query errors
* improve suggest values when there are hundreds of options by providing a search or down-select

### Update Queries when Model Changes
When a nodegroup representing an existing query is dragged onto the canvas, it presumes that query is still valid against the model.   If the model has changed, the current behavior is undefined (i.e. look for exceptions on your console window!)
The desired behavior is that sections of the query which no longer match the model would be highlighted so that a user could easily look over the query and correct it to match the new model.   Further, SPARQLgraph could look through the new model and suggest changes.

### Advanced Graphics on the Query Canvas
The query canvas has been an awesome rapid prototype based on [dracula graph](https://github.com/strathausen/dracula) but its functionality is somewhat limited.   It could be improved or swapped out with another graphics package.   Some things it might do:
* zoom in and out
* auto layout / save layout
* look more cool

### Beyond SELECT DISTINCT Queries
SPARQLgraph currently generates "SELECT DISTINCT" queries on the query page, and "INSERT" queries when importing.  Other SPARQL queries such as DELETE could be supported

### Nodegroups with Circular Connections
SPARQLgraph currently only supports tree-like node groups with no circular connections.   Such queries could be useful.

### Multiple SPARQL Endpoints and domains
Currently, the File->Load dialog and "Domain" parameter select a single SPARQL endpoint and a single URI prefix in which to constrain path-finding and full class display.   The toolset will gain much power when these restrictions are lifted.

###Inferred Models / Reasoners
When a model is loaded (in the left pane) this is done with a series of SPARQL queries over classes, properties, domains, ranges, etc.  Turn on a reasoner and infer model information.

### Show Class Restrictions
The left pane showing a model does not reflect restrictions such as cardinality, and they are not taken into account when queries are generated.   This information could be loaded via another SPARQL query during the load process.  It could then be stored in the OntologyInfo, displayed, and referenced during query-generation.

### Editing the Model
The graphical tree representation of the model in the left pane could be expanded from read-only to read-write, so that the model could be built and edited inside SPARQLgraph.   Challenges include writing a SADL file--if that was the source of the model, writing the new model back to owl and to the triple store, and determining what subset of owl would be supported with this graphical interface.

### SPARQLform
* "Nodegroup" json format is different.  Make interoperable with SPARQLgraph

### Role-based Security
Underlying triple stores like Virtuoso provide a security model, but SPARQLgraph does not yet provide the tools to enforce it.   Virtuoso passwords are stored openly in the JSON that is passed to services and downloaded in a nodegroup.