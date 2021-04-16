SPARQLgraph includes capability to create plots from query results.

# To add a plot

To add a plot to a nodegroup, 

* Load the nodegroup into SPARQLgraph and click "Run", which will show the results table.  
* In the Results pane, click the Plots button.  
* Click "Add" to display the "Add Plot" dialog.  Select a name, graph type, and 2 table columns to plot.  

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/plotting-AddPlotDialog.PNG)

* Click "OK".  The "Edit Plot" dialog will appear, showing the generated plot specification in a text editor.  Using the text editor, you may customize the plot as specified in the [Plotly Javascript library documentation](https://plotly.com/javascript/]).  For example, you may modify the choices for x/y axes, specify a graph type, customize the legend, or specify colors.

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/plotting-EditPlotDialog.PNG)

* Click "OK" to show the resulting plot.

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/plotting-PlotResult.PNG)

* Save the nodegroup to the store.
