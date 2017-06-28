> Create your own visualizations using the PixieDust extensibility APIs. If you know HTML and CSS, you can write and deliver amazing graphics without forcing notebook users to type one line of code. Use the shape of the data to control when and how PixieDust shows your visualization.

![pixiedust](https://developer.ibm.com/clouddataservices/wp-content/uploads/sites/85/2017/03/pixiedust200.png)


# Overview

In this tutorial, you will learn about and using the [PixieDust](https://github.com/ibm-cds-labs/pixiedust) Extensibility APIs to add your own visualizations to PixieDust's `display` output.  

  
The tutorial can be followed from a local Jupyter Notebook environment. However, the instructions and screenshots here walk through the notebook in the DSX environment.

> **Note**: For best results, use the latest version of either Mozilla Firefox or Google Chrome.

# DSX  

IBM Data Science Experience (**DSX**) is an interactive, collaborative, cloud-based environment where data scientists, developers, and others interested in data science can use tools (e.g., RStudio, Jupyter Notebooks, Spark, etc.) to collaborate, share, and gather insight from their data.


DSX is powered by IBM Bluemix, therefore your DSX login is same as your IBM Bluemix login. If you already have a Bluemix account or previously accessed DSX you may proceed to the **Sign In** section. Otherwise, you will first need to **Sign Up** for an account.  

### Sign Up

From your browser:

1. Go to the DSX site: [http://datascience.ibm.com](http://datascience.ibm.com/)
1. Click on **Sign Up**
1. Enter your **Email**
1. Click **Continue**
2. Fill out the form to register for IBM Bluemix


### Sign In

From your browser:

1. Go to the DSX site: [http://datascience.ibm.com](http://datascience.ibm.com/)
1. Click on **Sign In**
1. Enter your **IBMid** or **email**
1. Click **Continue**
1. Enter your **Password**
1. Click **Sign In**


### Create a New Notebook

You will need to create a noteboook to experiment with the data and a project to house your notebook. After signing into DSX:

1. On the upper right of the DSX site, click the **`+`** and choose **Create project**.
2. Enter a **Name** for your project
3. Select a **Spark Service**
4. Click **Create**

From within the new project, you will create your notebook:

1. Click **add notebooks**
1. Click the **Blank** tab in the Create Notebook form
1. Enter a **Name** for the notebook
1. Select **Python 2** for the Language
1. Select **1.6** for the Spark version
1. Select the **Spark Service**
1. Click **Create Notebook**

You are now in your notebook and ready to start working.

> When you use a notebook in DSX, you can run a cell only by selecting it, then going to the toolbar and clicking on the Run Cell **(▸)** button. When a cell is running, an **`[*]`** is shown beside the cell. Once the cell has finished the asterisks is replaced by a number.
> 
> If you don’t see the Jupyter toolbar showing the Run Cell **(▸)** button and other notebook controls, you are not in edit mode. Go to the dark blue toolbar above the notebook and click the edit (pencil) icon.

![toobar](https://cdn-images-1.medium.com/max/1600/1*_TdX11w44zy5_PbMqpPREg.png)


# Enter PixieDust

Now that you have your Notebook in Edit Mode let's bring in **PixieDust**.

### Update PixieDust

DSX already comes with the PixieDust library installed, but it is always a good idea to make sure you have the latest version:

1. In the first cell of the notebook enter:

	```
	!pip install --user --upgrade pixiedust
	```
1. Click on the Run Cell **(▸)** button  

After the cell completes, if PixieDust instructed to restart the kernel, from the notebook toolbar menu:

1. Go to **> Kernel > Restart**
2. Click **Restart** in the confirmation dialog

> **Note**: The status of the kernel briefly flashes near the upper right corner, alerting when it is **Not Connected**, **Restarting**, **Ready**, etc.

### Import PixieDust  

Before, you can use the PixieDust library it must be imported into the notebook:

1. In the next cell enter:

	```
	import pixiedust
	```
1. Click on the Run Cell **(▸)** button

> **Note**: Whenever the kernel is restarted, the **`import pixiedust`** cell must be run before continuing.

### Load the Data

PixieDust has been updated and imported, now time for some data!

1. In the next cell enter:

	```
	df = sqlContext.createDataFrame(
	[(2010, 'Camping Equipment', 3, 200, "Wisconsin"),
	 (2010, 'Camping Equipment', 10, 200, "Montana"),
	 (2010, 'Golf Equipment', 1, 240, "Florida"),
	 (2010, 'Mountaineering Equipment', 1, 348, "Washington"),
	 (2010, 'Outdoor Protection',2,200, "Colorado"),
	 (2010, 'Personal Accessories', 2, 200, "Massachusetts"),
	 (2011, 'Camping Equipment', 4, 489, "Montana"),
	 (2011, 'Golf Equipment', 5, 234, "Arizona"),
	 (2011, 'Mountaineering Equipment',2, 123, "Utah"),
	 (2011, 'Outdoor Protection', 4, 654, "Colorado"),
	 (2011, 'Personal Accessories', 2, 234, "Massachusetts"),
	 (2012, 'Camping Equipment', 5, 876, "Wisconsin"),
	 (2012, 'Golf Equipment', 5, 200, "Arizona"),
	 (2012, 'Mountaineering Equipment', 3, 156, "Vermont"),
	 (2012, 'Outdoor Protection', 5, 200, "New Hampshire"),
	 (2012, 'Personal Accessories', 3, 345, "Massachusetts"),
	 (2013, 'Camping Equipment', 8, 987, "Montana"),
	 (2013, 'Golf Equipment', 5, 434, "Arizona"),
	 (2013, 'Mountaineering Equipment', 3, 278, "Colorado"),
	 (2013, 'Outdoor Protection', 8, 134, "Colorado"),
	 (2013,'Personal Accessories',4, 200, "Massachusetts")],
	["year","dept","unique_customers", "revenue", "state"])
	```

1. Click on the Run Cell **(▸)** button

### View the Data

With the data into a dataframe in your notebook, you can review it using PixieDust's **`display`** API.

In a new cell enter and run:

```
display(df)
```

The output from this cell includes the default PixieDust visualizations (e.g., Table, Bar Chart, Map, etc.)

# Keeping It Simple

You have experimented with the default PixieDust visualizations and none of them suit your needs. Sure, you can submit an [enhancement request](https://github.com/ibm-cds-labs/pixiedust/issues) to get new visulizations into Pixiedust, but why not get ahead of the game and try to [create it yourself](https://ibm-watson-data-lab.github.io/pixiedust/writeviz.html).

Amongst all it's visualization PixieDust also includes a nice table view of your data. But sometimes simple is better. So, why not make your first visualization an even simpler table view?

Let's begin.

### The Template

Your first step will be to create the HTML for your template that makes up your visualization. PixieDust supports **[Jinja2](http://jinja.pocoo.org/)**, the Python templating engine. This allows for adding some logic and conditional statements to simplify your template. In addition, you can also make use of **[Bootstrap](https://getbootstrap.com/css/)** CSS and **[Font Awesome](http://fontawesome.io/)** icons.

To define your template:

1. Import from `pixiedust.display.display`
1. Create a `class` that extends `Display`
1. Implement  `def doRender(self, handlerId)` in your `class`
1. In `doRender`, call `self._addHTMLTemplateString` passing your template. You can access your dataframe via the `entity` variable.


> **Note**: Python is indentation sensitive. Do not mix space and tab indentations. Either use strictly spaces or tabs for all indentations.  

In a new cell enter and run:

```
from pixiedust.display.display import *

class TestDisplay(Display):
    def doRender(self, handlerId):
        self._addHTMLTemplateString(
"""
<div>My Simple Table</div>
<table class="table table-striped">
   <thead>                
       {%for field in entity.schema.fields%}
       <th>{{field.name}}</th>
       {%endfor%}
   </thead>
   <tbody>
       {%for row in entity.take(100)%}
       <tr>
           {%for field in entity.schema.fields%}
           <td>{{row[field.name]}}</td>
           {%endfor%}
       </tr>
       {%endfor%}
   </tbody>
</table>
"""
       )

```

### The Metadata

To be able to invoke your visualization, it must be added to PixieDust's **`display`** output toolbar. Menu options can be added to the toolbar area by including some required metadata.

To specify the metadata:

1. Create a `class` that extends `DisplayHandlerMeta`
1. Annotate the `class` with `@PixiedustDisplay()`
1. Implement  `def getMenuInfo(self,entity,dataHandler)` in your `class`
1. Annotate the `getMenuInfo ` with `@addId`
1. In `getMenuInfo`, return a JSON array defining attributes for your menu option. Attributes include:
	1. **`categoryId`** - used to group menu options
	1. **`title`** - title or label for the menu option
	1. **`icon`** - icon class for the menu option (accepts [Font Awesome](http://fontawesome.io/icons/) icon css classes)
	1. **`id`** - unique identified for the menu option
1. Implement `def newDisplayHandler(self,options,entity)` in your `class`
1. In `newDisplayHandler` return the response from call to your HTML fragment class

In a new cell enter and run:

```
@PixiedustDisplay()
class TestPluginMeta(DisplayHandlerMeta):
    @addId
    def getMenuInfo(self,entity,dataHandler):
        if entity.__class__.__name__ == "DataFrame":
            return [
                {
                    "categoryId": "Table",
                    "title": "My Simple Table",
                    "icon": "fa-table", "id":
                    "mySimpleTable"
                }
            ]
        else:
            return []
        
    def newDisplayHandler(self,options,entity):
        return TestDisplay(options,entity)
```

### The Output

You are ready to try out your new visualization. If all goes well, the Table menu option should now be a dropdown which includes your new menu option.

1. In a new cell enter and run:

	```
	display(df)
	```
1. Click the Table dropdown menu and choose **`My Simple Table`**

<strong><font color="red">Congrats!!!</font></strong> You have created your first PixieDust visualization!

Now that you've seen the ease in which a visualization can be made. You can try another visualization to make sure you have gotten the hang of it.

# A Cloud of Sorts  

Word clouds are another way people tend to visualize data. So, why not try to create a PixieDust word cloud visualization? In the spirit of keeping it simple, the word cloud you will create will be very basic (with some unsophisticated logic).

### The Look of a Cloud

In a new cell enter and run:

```
class SimpleWordCloudDisplay(Display):
    def doRender(self, handlerId):
        self._addHTMLTemplateString(
"""
<div>
    {%for row in entity.take(100)%}
    <span style="
        font-size:{{2 * row['count']}}px;
        color:#264A60;
        display:inline-block;
        letter-spacing: -1px;
        padding: 0 10px;">{{row['word']}}</span>
    {%endfor%}
</div>
"""
       )
```

The template has been defined. If you look closely, you will notice the **`word`**s will be displayed with a `font-size` (in pixels) of twice the **`count`**.

### Cloud Awareness

In a new cell enter and run:

```
@PixiedustDisplay()
class SimpleWordCloudMeta(DisplayHandlerMeta):
    @addId
    def getMenuInfo(self,entity,dataHandler):
        if entity.__class__.__name__ == "DataFrame":
            hasword = False
            hascount = False
            for field in entity.dtypes:
                if field[0] == 'word' and field[1] == 'string':
                    hasword = True
                elif field[0] == 'count' and ('int' in field[1] or 'double' in field[1]):
                    hascount = True
            if hasword and hascount:
                return [
                    {
                        "categoryId": "Chart",
                        "title": "Simple Word Cloud",
                        "icon": "fa-cloud",
                        "id": "mySimpleWordCloud"
                    }
                ]
            else:
                return []
        else:
            return []
        
    def newDisplayHandler(self,options,entity):
        return SimpleWordCloudDisplay(options,entity)
```

With this metadata code, you are stating you are only interested in dataframes which have both a **`word`** column of type `string` and a **`count`** column of type `int` or `double`. You also specified the `Simple Word Cloud` menu option get added to the `Chart` dropdown.

### Show Me the Cloud  

You should be able to see your word cloud in action by calling `display` with the appropriate dataframe.

1. In a new cell enter and run:  

	```
	df2 = sqlContext.createDataFrame(
	[("create", 10),
	("PixieDust", 50),
	("visualization", 20),
	("Data Science", 32),
	("API", 15),
	("Developer", 37),
	("Notebook", 28),
	("Apache Spark", 12),
	("Python", 13),
	("display", 22)],
	["word", "count"])
	```
	
1. In a next cell enter and run:

	```
	display(df2)
	```
	
1. Click the Chart dropdown menu and choose `Simple Word Cloud`

<strong><font color="red">Congrats!!!</font></strong> You have created your second PixieDust visualization! You have yourself a word cloud, sorta. How can you improve upon it? Can you make it so any column names would suffice so `word` and `count` column names are not a requirement? Maybe you can change the color of the word based on the count?


# Wrap Up  

Before finishing the tutorial and stepping away:

1. Sign out of DSX
1. Sign out and close any additional browser tabs you used

# Summary

In this tutorial, you covered some of the basics of creating your own visualizations with PixieDust. While the visualization were created in the notebook. They can easily be made into and distributed as a Python module for better sharing and integrating into PixieDust.  

Neither the table nor the word cloud were intricate visualizations. However, they did provide you with the building blocks needed to tackle more [advanced views](https://ibm-watson-data-lab.github.io/pixiedust/writeviz.html). 

Feel free to sign back into DSX at later time and continue playing with these visualization or better yet create other visualizations. Who knows maybe you could even contribute your visualization back to the PixieDust community.


# Links

* PixieDust Hello World Lab  
	[http://ibm.biz/pixiedustlab](http://ibm.biz/pixiedustlab)
* IBM Data Science Experience  
	[http://datascience.ibm.com](http://datascience.ibm.com)
* I Am Not A Data Scientist  
	[https://medium.com/ibm-watson-data-lab/i-am-not-a-data-scientist-efe7ca6ceba2](https://medium.com/ibm-watson-data-lab/i-am-not-a-data-scientist-efe7ca6ceba2)  
* PixieDust  
	[https://ibm-watson-data-lab.github.io/pixiedust](https://ibm-watson-data-lab.github.io/pixiedust)  
* Welcome to PixieDust  
	[https://apsportal.ibm.com/exchange/public/entry/view/5b000ed5abda694232eb5be84c3dd7c1](https://apsportal.ibm.com/exchange/public/entry/view/5b000ed5abda694232eb5be84c3dd7c1)
* Write a new PixieDust Visualization  
	[https://ibm-watson-data-lab.github.io/pixiedust/writeviz.html](https://ibm-watson-data-lab.github.io/pixiedust/writeviz.html)
