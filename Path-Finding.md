The SPARQLgraph canvas provides a powerful capability to drag-and-drop new classes into a nodegroup, and perform path-finding to determine possible ways the new class can be connected.   These connections can contain one-or-more intermediate new classes, creating a multi-hop path.

### Path-finding modes

**model** - uses only the ontology to determine paths.   This method can suggest many paths very quickly in a simple ontology.   However, ontologies where many classes have common superclasses (e.g. Thing!) and/or many sub-property relationships, the number of possible connections may be very large and confusing.

**predicate data** - suggests only predicates for which instance data exists in the connection matching the predicate and the class of its subject and object.  This method can be slower, as a cache of statistics about predicates occasionally needs to be built.   However, it can generate much better targeted suggestions.

## Bypass automatic path-finding

Path-finding can be bypassed by holding down **<Shift>** while dragging a class onto the canvas.

Subsequently clicking on an object property in the nodegroup will allow connections to be built manually.

## Common questions

### Drag on a class and it is disconnected
This happens when no path is found.   This happens most commonly in **predicate data** mode when there is no instance data to connect the new class to the existing nodegroup.   It may be helpful to switch to **model** mode.   This can also happen if path-finding is too complex and the system does not find the connection in a specified timeout interval.

### Choose "predicate data" mode results in a wait
This wait is the system caching statistics about the predicates in the instance data.   This means either the cache has aged out, or the data or model has changed since the cache was last built.  This will not happen every time.

### Data seems out-of-date
If changes are made to the ontology or data using direct SPARQL calls without the SemTK service layer, the data used by path-finding could be obsolete.   In this case, re-load the connection using the **clear cache** checkbox at the bottom of the dialog.