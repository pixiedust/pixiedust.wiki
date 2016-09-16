# PixieDust

PixieDust is an open source Python helper library that works as an add-on to Jupyter notebooks to improve the user experience of working with data. It also provides extra capabilities that fill a gap when the notebook is hosted on the cloud and the user has no access to configuration files.

Its current capabilities include:

- **packageManager** lets you install spark packages inside a python notebook. This is something that you can't do today on hosted Jupyter notebooks, which prevents developers from using a large number of spark package add-ons.

- **visualizations.** One single API called `display()` lets you visualize your spark object in different ways: table, charts, maps, etc.... This module is designed to be extensible, providing an API that lets anyone easily contribute a new visualization plugin.
   
   This sample visualization plugin uses d3 to show the different flight routes for each airport:

   ![graph map](http://developer.ibm.com/clouddataservices/wp-content/uploads/sites/47/2016/07/pd_graphmap.png)

- **Export.** Download data to .csv, html, json, etc. locally on your laptop or into a variety of back-end data sources, like Cloudant, dashDB, GraphDB, etc...

   ![save as options](http://developer.ibm.com/clouddataservices/wp-content/uploads/sites/47/2016/07/pd_download.png)

- **Scala Bridge.** Use scala directly in your Python notebook. Variables are automatically transfered from Python to Scala and vice-versa

- **Extensibility.** Create your own visualizations using the pixiedust extensibility APIs. If you know html and css, you can write and deliver amazing visualizations without having the user to type one line of code. You can control when Pixiedust will make them available in a menu based on the data being displayed.

_**Note:** Pixiedust currently works with Spark 1.6 and Python 2.7._  
_**Note:** Pixiedust currently support Spark DataFrames, Spark GraphFrames and Pandas DataFrames. More will be added in the future, but if you can't wait, you can write your own today and contribute it back._