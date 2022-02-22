Reports allow a set of nodegroups and other functions to be run against a dataset, and a variety of analyses to be displayed.  Reports are specified by JSON and can be re-run against multiple datasets, and the results saved as HTML.  Report specification JSON can be saved in the report store or on disk.

***
#### On this page
* [Overview](#Overview)
* [Buttons](#Button-Bar-Functions)
* [Drag and Run](#Drag-and-Run)
* [Edit Report Spec](#Edit-Report-Spec)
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

