## Bring up SPARQLgraph
Start by opening the SPARQLgraph demo site in a new tab:
[semtk.research.ge.com](http://semtk.research.ge.com/sparqlGraph/main-oss/sparqlGraph.html)

## Connect to demo virtuoso triple-store
The SPARQLgraph demo site includes a running instance of [Virtuoso](http://virtuoso.openlinksw.com/)

**This site is for temporary storage only.  It is refreshed daily at 18:00 UTC**

Connect SPARQLgraph to the demo virtuoso server by pulling the File->Load menu.
* **Name: "Batteries"** or some related name
* **Type: "Virtuoso"**
* **Domain: "http://kdl.ge.com/"** This will cause SPARQLgraph to treat URI's with this prefix to be displayed in the model pane.  Path-finding will be restricted to this domain.
* **Server URL: http://localhost:2420** This tells SPARQLgraph that virtuoso is on the same server as the SPARQLgraph services.
* **Dataset: make something up** It should be unique so you don't collide with other users.  This is a demo server, so no guarantees!
* repeat **Server URL** and **Dataset** under "Ontology Endpoint".  This tells SPARQLgraph where your data will be stored.

Now hit **Save**, then **Submit**.

You should get a message
```
Top-level class query returned no rows. Dataset is empty.
```
This means you have no model loaded yet.

## Load a model

SPARQLgraph depends on your data being modeled.  We love [SADL](sadl.sourceforge.net), but you can use OWL.

Our [sampleBattery.sadl](http://www.github.com/ge-semtk/semtk/blob/master/documentationFiles/sampleBattery.sadl) file looks like this:
```
uri "http://kdl.ge.com/batterydemo" alias changeme version "$Revision:$ Last modified on   $Date:$". 

Color is a class, must be one of {red, white, blue}.

Cell is a class, 
	described by cellId with a single value of type string,
	described by color with a single value of type Color.
	
Battery is a class,
	described by name with a single value of type string,
	described by cell with values of type Cell.	 
```

This SADL is compiled into an OWL model file.  A copy can be found in [sampleBattery.owl](http://www.github.com/ge-semtk/semtk/blob/master/documentationFiles/sampleBattery.owl)

To load this model:
* download [sampleBattery.owl](http://www.github.com/ge-semtk/semtk/blob/master/documentationFiles/sampleBattery.owl)
* open the "Import" tab in SPARQLgraph
* open "Graph Tools"
* drag the file to "Drop OWL file"
* hit the "Upload Owl" button.

Now a **Reload** button will appear.  Press it and go back to the query tab.

##Build a simple query
Back on the query tab, hit the **Expand** button or click through the tree to open and close items.  You'll see the model that you just uploaded.

Drag **Battery** to the canvas on the right.   Drag **Color**.   Separate the boxes so you can see them all clearly.  You'll notice that path-finding determined that the only path from **Cell** to **Color** passed through **Battery** so that class was added to the query.

Click on each of these, and hit **Submit**
* ?Battery
* ?Battery : name
* ?Cell 
* ?Cell : cellId
* ?Color

All of these have been added to a "Select distinct" query.  When you hit the **Execute** button, you'll see that that results are empty.  No data has been loaded yet.  The **Query** section will show the text of the query generated.


