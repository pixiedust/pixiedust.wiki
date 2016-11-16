##Intro

Want to collaborate and contribute to [pixiedust](https://github.com/ibm-cds-labs/pixiedust)? Welcome! We're glad you're here. Read on to learn how to set up your environment.

##System Requirements

To join pixiedust development, you'll want to:

- develop on a computer running Mac OS. Commands and programs may not all run as expected on a Microsoft Windows machine.
- have the latest version of Java, which is 1.8. To check, open Terminal or other command-line interface and run the command `java -version`. If you need to, update your JDK at [Oracle Java Downloads](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html#javasejdk).

##Install and configure tools

Start by installing **Anaconda Python** (which lets you use Jupyter notebooks) and **Spark**, which you'll need for this project.

1. Download Python from [Anaconda](https://www.continuum.io/downloads) (a free distribution that includes the most common packages, including Jupyter notebooks). 

   Choose version 2.7 (for your operating system).
   
2. Run the .pkg file you just downloaded to install Python.
   
   When you're done, you can verify install and version. Open Terminal or other command-line tool and enter the command `conda info`.
    
3. Install Spark

    Go to [http://spark.apache.org/downloads.html](http://spark.apache.org/downloads.html) and choose:
    -  **Spark release:** 1.6.0
    -  **package type:** Pre-built for Hadoop 2.6
    -  **Download type:** Select Apache Mirror

    and click the **spark-1.6.0.tgz** link to download.
    
4. Unzip the spark download into a new directory you create called `spark1.6.0` (recommended).
 
   _**Directory Setup Recommendation:** You can unzip spark into any directory you wish, but we recommend creating a special development directory called `dev` or whatever you want. Then within that directory, create a folder called `spark1.6.0` to hold this version of spark. (Later, you could create additional folders for different spark versions, like `spark1.6.6`, if you want). It's also good to create a dedicated folder for your notebooks called `notebookdev` or something like that. Here's an illustration of this setup:_

    ![recommended dev directories](http://developer.ibm.com/clouddataservices/wp-content/uploads/sites/47/2016/07/dev_dir.png)

###Configure setup 

1. Open Terminal or another command-line interface.
2. At your root directory, type `ipython`  
3. Check to confirm that you have an .ipython directory 

   - To see it in Finder or Windows Explorer, you must be showing hidden files
   
   - To find it in Terminal, enter the command `ls -al .ipython`
   
4. Within the .ipython directory, create a new folder and name it `kernels`.
5. In the kernels folder, create another new directory call `pyspark1.6`.
6. In that new `pyspark1.6` folder create a new file and name it `kernel.json`.
7. Enter the following code in this file, inserting the following values:
   1. Replace `/Users/ibm/anaconda/bin/python` with your path to python (you can find it via Terminal by entering the command `which python`) 
   2. Replace the beginnings of all other paths with the path to your `spark-1.6.0` folder (or wherever you unzipped spark):
 
   ```
   {
 "display_name": "pySpark (Spark 1.6.0) Python 2",
 "language": "python",
 "argv": [
  "/Users/ibm/anaconda/bin/python",
  "-m",
  "ipykernel",
  "-f",
  "{connection_file}"
 ],
 "env": {
  "SPARK_HOME": "/Users/ibm/dev/spark-1.6.0",
  "PYTHONPATH": "/Users/ibm/dev/spark-1.6.0/python/:/Users/ibm/dev/spark-1.6.0/python/lib/py4j-0.9-src.zip",
  "PYTHONSTARTUP": "/Users/ibm/dev/spark-1.6.0/python/pyspark/shell.py",
  "PYSPARK_SUBMIT_ARGS": "--master local[10] pyspark-shell",
  "SPARK_DRIVER_MEMORY":"10G",
  "SPARK_LOCAL_IP":"127.0.0.1"
 }
}
   ```
   
8. Save and close the `kernel.json` file.
10. In your `spark-1.6.0` folder, open the `conf` folder and  find the file called `spark-defaults.conf.template`.
11. Copy the file.
12. Rename your copy: `spark-defaults.conf`.
12. Edit the new `spark-defaults.conf` file and add the following line to it:

   `spark.driver.extraClassPath=<YOUR USER HOME DIRECTORY>/data/libs/*`
  
   which looks something like this:
   
   ![spark-defaults.conf file](http://developer.ibm.com/clouddataservices/wp-content/uploads/sites/47/2016/07/conf_file.png)
   
   Save changes.

13. Go to the [pixiedust GitHub repository](https://github.com/ibm-cds-labs/pixiedust) and clone the repo to your local machine.

14. Install pixiedust.

   In Terminal, enter the following command, replacing the directory path with the path where you want to install pixiedust (this can be any location you choose) 
   
   `pip install --user --upgrade --no-deps -e /Users/dtaieb/watsondev/workspaces/cds_workspace/pixiedust`
   
   Then run it to install pixiedust from your cloned GitHub repo. 

14. Launch Jupyter. 
   
    In Terminal, cd to `notebookdev` directory and type `jupyter notebook`. Jupyter launches in your browser.
 
14. Go to the upper right of the Jupyter screen, click the **New** button and choose your **pySpark (Spark 1.6.0) Python 2** (or whatever name you entered in your kernel.json file). 
 
15. In the notebook's first cell enter `sc.version` and click the  **>|** button to run it (or hit CTRL + Enter). 

   ![sparkcontext version](http://developer.ibm.com/clouddataservices/wp-content/uploads/sites/47/2016/07/scversion_output.png)

17. Install GraphFrame. 
	
   In the next cell,  enter and run:

   ```
   
   from pixiedust.packageManager import PackageManager
   pkg=PackageManager()
   pkg.installPackage("graphframes:graphframes:0")
   pkg.printAllPackages()
   ```
   >**Error?** If you get a `no module named pixiedust` error, the module probably installed fine, but the notebook can't see it yet. Just restart the Kernel: Within the Jupyter menu at the top of the page, select  **Kernel > Restart Kernel**.

20. In the next cell, enter and run:


   ```
from pixiedust.display import *
sqlContext = SQLContext(sc)
dd = sqlContext.createDataFrame([
 ("a", "Alice", 34),
 ("b", "Bob", 36),
 ("c", "Charlie", 30),
 ("d", "Hector", 75),
 ("a", "Alice", 34),
 ("b", "Bob", 36),
 ("c", "Charlie", 30),
 ("d", "Hector", 75),
 ("a", "Alice", 34),
 ("b", "Bob", 36),
 ("c", "Charlie", 30),
 ("d", "Hector", 75),
 ("a", "Alice", 34),
 ("b", "Bob", 36),
 ("c", "Charlie", 30),
 ("d", "Hector", 75),
 ("a", "Alice", 34),
 ("b", "Bob", 36),
 ("c", "Charlie", 30),
 ("d", "Hector", 75)
], ["id", "name", "age"])

   display(dd)
   ```
   
20. In the next cell enter and run:

   ```
#import the Graphs example
from graphframes.examples import Graphs
#create the friends example graph
g=Graphs(sqlContext).friends()
#use the pixiedust display
display(g)
   ```   
   
   