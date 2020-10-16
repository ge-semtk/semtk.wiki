# Unions

SPARQLgraph can be used to generate union queries.  In general, a union query is an "OR" where expressions share a set of sparqlId's. 
Creation of union queries in SPARQLgraph is based on the following:
* create branch points for the union in a property or class
* subgraphs beyond the branch point will be shown with a symbol and matching color
* re-use the same sparqlId inside each subgraph
* unions may be nested

The creation of union queries will be demonstrated with a brief tutorial using an ontology with a simple battery containing multiple colored cells.
Consider these five batteries, each with up to four cells:

description | batt_ID | cell1_date | cell1_ID | cell1_color | cell2_ID | cell2_color | cell3_id | cell3_color | cell4_id | cell4_color
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- 
normal battery | battAA	| 2017-03-23T10:23:00 | A | red	| B | blue | C | white | D | white 
normal battery | battAB	| 2017-03-23T10:24:00 | E | red | F | blue | G | white | H |white
no date	|battAC	| |I |red |J |blue |K | white |L |white|||||
no colors on cells |battX |2017-03-23T10:26:00|  M | |N | |O | |P
two cells |battY |2017-03-23T10:27:00  |Q |blue |R |blue ||||||	
		
## Union on object properties

Consider the following query:

```
Find all cells with color "red" OR with no color at all.
Return the cellId, along with the battery id and name.
```

Such a query looks like this in SPARQLgraph:
![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/union1-nodegroup.PNG)

and is built with the following steps:
1. create a Battery, and set ?id and ?name to be returned
2. add a Cell, and set ?cellId to be returned
3. add a color, and constrain it to "red".  Using the "suggest values" button is helpful here.  Also, remember to uncheck the "return" box so the color is not returned.
4. **create a union** by selecting the "cell" arc and choosing "new union" off the "opt/minus/union" menu.   At this point your subgraph will be rendered with a unique color
5. add another Cell to the Battery. 
6. **add to the union** by selecting the new "cell" arc and choosing the "cell" union off the "opt/minus/union" menu.   Now that this subgraph is added to the union, go the the new Cell and return ?cellId **making sure to use the same "cellId" sparqlId** as the Cell in step 2.  You now have an "OR" between the two Cell subgraphs, and each Cell's ?cellId is mapped to the same sparqlId.
7. add a color to the new cell, and select the new color arc and choose "minus" off the "opt/minus/union" menu.  

You now have a union with two subgraphs.  The top subgraph matches all cells with color red.  The bottom subgraph matches all cells with no color.   The "cellId" sparqlId is shared between the branches.  To make it easy to inspect results, order by "cellId".

The following SPARQL is generated:
```
prefix rdf:<http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix rdfs:<http://www.w3.org/2000/01/rdf-schema#>
prefix XMLSchema:<http://www.w3.org/2001/XMLSchema#>
prefix generated:<http://semtk.research.ge.com/generated#>
prefix batterydemo:<http://kdl.ge.com/batterydemo#>
select distinct ?id ?name ?cellId
		FROM <http://demo/paul/annotBatt>
 where {
	?Battery a ?Battery_type .
	?Battery_type  rdfs:subClassOf* batterydemo:Battery.
	?Battery batterydemo:id ?id .
	?Battery batterydemo:name ?name .
	{
		?Battery batterydemo:cell ?Cell_1 .
			BIND(?Cell_1 as ?Cell) .
			?Cell_1 batterydemo:cellId ?cellId1 .
			BIND(?cellId1 as ?cellId) .
			?Cell_1 batterydemo:color ?Color_1 .
				FILTER ( ?Color_1 IN (<http://kdl.ge.com/batterydemo#red> ) ) . 
	}
	 UNION 
	{
		?Battery batterydemo:cell ?Cell .
			?Cell batterydemo:cellId ?cellId .
			minus {
				?Cell batterydemo:color ?Color .
			}
	}
}
ORDER BY ?cellId
```

Note that under the hood, each item in the graph has a unique identifier.  BIND statements are used to match ?cellId between the two subgraphs in the UNION.

This query returns all the red, and colorless cells:

id|name|cellId
--|--|--
battAA|normal battery|A
battAB|normal battery|E
battAC|no date|I
battX|no colors on cells|M
battX|no colors on cells|N
battX|no colors on cells|O
battX|no colors on cells|P



