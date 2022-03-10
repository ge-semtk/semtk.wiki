Reports allow a set of nodegroups and other functions to be run against a dataset, and a variety of analyses to be displayed.  Reports are specified by JSON and can be re-run against multiple datasets, and the results saved as HTML.  Report specification JSON can be saved in the report store or on disk.

***
#### On this page
* [Overview](#Overview)
* [Buttons](#Button-Bar-Functions)
* [Drag and Run](#Drag-and-Run)
* [Edit Report Spec](#Edit-Report-Spec)
    * [Section: Cardinality](#Section-Cardinality)
    * [Section: Class Count](#Section-Class-Count)
    * [Section Table](#Section-Table)
    * [Section Graph](#Section-Graph)
    * [Section Plot](#Section-Plot)
    * [Section Count](#Section-Count)
    * [Section table_test_row_count](#Section-table_test_row_count)
* [](#Run-and-Save)
***

# Overview
Reporting is performed through the SPARQLgraph web user interface, on the "Reports" tab.
![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-overview1.JPG)

This tab consists of 
* a button bar
* top section for dragging in JSON and running reports
* editor section - edit a report specification JSON
* results section

# Button Bar Functions

Centered in the button bar is the name of the connection against which any reports will be run.  The connection can be changed using the <b>Connection</b> menu.

Buttons include:
* <b>Clear</b> - clears the loaded report spec JSON and the editor
* <b>Open store</b> - open the report spec store for loading or deleting JSON
* <b>Save</b> - save the report spec JSON to the store
* <b>Download</b> - download the report spec JSON to disk
* <b>JSONEditor</b> - link to the opensource JSONEditor project used in the Editor tab

# Drag and Run

The top section of the Reports tab includes
* a drop zone for dropping report spec JSON files
* the title of the current report
* a <b>Run button</b> to run the loaded report against the current connection

# Live Demo Instructions

If you would like to follow along with a live demo of the following documentation, perform these steps first:
1. open SPARQLgraph and load the "demoConn" connection which is automatically created by SemTK
1. download the nodegroup file [demoNodegroup-temp-gt-200.json](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/demoNodegroup-temp-gt-200.json)
    * drag it onto the SPARQLgraph Query tab
    * use the <b>Nodegroup->Save to Store</b> menu to save this nodegroup to the store with the name "demoNodegroup temp gt 200"
1. download the sample report file [demoReport.json](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/demoReport.json)
    * drag it onto the SPARQLgraph Reports tab dropzone

Your local SPARQLgraph will now mirror the rest of this documentation.

# Edit Report Spec

Opening the <b>Editor</b> section with a report spec loaded shows the JSONEditor:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-editor-main.JPG)

A report contains a text <b>title</b> and an array of <b>sections</b>.  Each section contains an optional <b>description</b> which holds html which will be displayed at the top of each section.   Sections each may recursively contain sub-sections.

Attributes of each section can be turned on and off using the <b>properties</b> button provided by JSONEditor.

Section types and their parameters are described below.

## Section Cardinality

A section including a <b>Special</b> property can have it's <b>id</b> set to <b>cardinality</b>.  The editor section will look like this:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-spec-cardinality.JPG)

This section will check all cardinality restrictions in the model.  Examples of cardinality in the SADL language are shown on the [SADL 3 Cardinality page](http://sadl.sourceforge.net/sadl3/CardinalityAndListLength.html)

Running the cardinality report section on the <b>demoConn</b> demo provides this section in the report:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-output-cardinality.JPG)

These reports show that class <b>Layer</b> has a property <b>creator</b> which is modelled as <b>a single value</b>.  However the data has many examples of Layer objects which have an actual cardinality of 0.

## Section Class Count

A section including a <b>Special</b> property can have it's <b>id</b> set to <b>class count</b>.  

This section will count the number of instances of each class in the model.  

Running the class count report section on the <b>demoConn</b> demo provides this section in the report:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-output-class-count.JPG)

## Section Table

A section including a <b>Table</b> property can have it's <b>nodegroup</b> set to the name of any nodegroup currently in the nodegroup store.  These may be selected off a drop-down list.  The editor section will look like this:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-editor-table.JPG)

This section will run the nodegroup in SELECT DISTINCT mode and display the resulting table.

Running this section on <b>demoNodegroup</b> on the <b>demoConn</b> demo provides this section in the report:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-output-table.JPG)

## Section Graph

A section including a <b>Graph</b> property is similar to Table except that it will run the nodegroup in CONSTRUCT mode and display the resulting graph.

Running this section on <b>demoNodegroup</b> on the <b>demoConn</b> demo provides this section in the report:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-output-graph.JPG)

## Section Plot

A section including a <b>Plot</b> adds a <b>plotname</b> property which should specify the name of a plot associated with a nodegroup.  See the [Plotting page](https://github.com/ge-semtk/semtk/wiki/Plotting) 

Running this section on <b>demoNodegroup</b> with plotname of <b>Demo Plot - Bar</b> on the <b>demoConn</b> demo provides this section in the report:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-output-plot.JPG)

## Section Count

A section including a <b>Count</b> property is similar to Table except that it will run the nodegroup in COUNT mode and display the count.

Running this section on <b>demoNodegroup</b> on the <b>demoConn</b> demo provides this section in the report:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-output-count.JPG)

### Adding Ranges and Sub-sections to a count

Count sections are highly configurable through the use of ranges and sub-sections.

Each range contains
* a list of conditions <b>gte</b> or <b>lte</b> (greater than or equal, and less than or equal) - the first range in a count section whose gte and/or lte conditions all match will be printed in the report.  Previous non-matching and subsequent ranges will not be printed.
* a <b>format</b> property with a sentence to be printed if this range matches.  {0} will be replaced by the count.
* a <b>status</b> property of "success" or "failure" indicating which icon should be displayed
* optional sub-sections which will be printed if this range matches. 

This example runs a new version of the demoNodegroup that only prints temperatures over 200.  The image below shows the "Found none" range collaped, but the details of the failure case shown.  This failure range prints the format message with a failure icon if the result is gte 1.  It then prints a subsection where a table of the violating rows is printed.

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-spec-count-with-ranges.JPG)

Since there are three violations in our demo data, running this section on <b>demoNodegroup</b> on the <b>demoConn</b> demo provides this section in the report:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-output-count-with-ranges.JPG)

## Section table_test_row_count

Since the count section with ranges is very flexible, it can be verbose.  So a simple <b>table_test_row_count</b> section type performs the very common task of running a count query and printing the table if the count doesn't match the expected value.

Its parameters are simply:
* nodegroup - the nodegroup to run
* success_rows - the expected number of rows for "success"
* success_rows_op - optional operator (defaults to "==") used to compare actual rows found to the success_rows field to achieve success

running this section on <b>demoNodegroup</b> with <b>success_rows=0</b> on the <b>demoConn</b> demo provides this section in the report:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/reports-output-table-test-row-count.JPG)

# Run-and-Save

In summary, to run the report and get all the output sections shown above, use the <b>Run</b> button in the top section of the report tab.  The results will show up in the bottom section of the page.  Results are interactive:
* tables can be filtered and the view changed
* construct graphs can be manipulated
* plots often have mouse-overs
* etc.

Using the <b>Download</b> button at the top of the report output will save HTML resulting a less-interactive version of the report.

The report specification JSON can be downloaded or saved to the store using the button bar at the top of the page.
