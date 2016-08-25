##Introduction
The PackageManager component of Pixiedust lets you install/uninstall maven packages into your Notebook kernel without the need to modify configuration files. Beside the convenience of doing this task from the Notebook itself, this feature become essential when you run from a hosted cloud environment and you do not have access to the configuration files.  
The multiple scenarios on how to use this feature:  
*  Install a spark package from [spark-packages.org](https://spark-packages.org/)  
*  Install from maven search repo
*  Install a jar directly from an addressable location

## Install a spark package
Go to [spark-packages.org](https://spark-packages.org/), and search for your package on the search box in the top right corner of the page, e.g. enter graphframes. On the next page, click on the graphframes link and locate the instruction for including the package into spark-shell, pyspark or spark-submit:  

e.g.  
```
> $SPARK_HOME/bin/spark-shell --packages graphframes:graphframes:0.2.0-spark2.0-s_2.11
```

Copy the maven id of the package. A maven id is composed of a group_id, artifact_id and version separated by ':'. In the line above, the maven id comes after the --packages: e.g. **graphframes:graphframes:0.2.0-spark2.0-s_2.11**. 

From a Python notebook:
```
import pixiedust
pixiedust.installPackage("graphframes:graphframes:0.2.0-spark2.0-s_2.11")
```
Note: you can also specify 0 as the version, in which case pixiedust packageManager will automatically fetch the latest release.

```
import pixiedust
pixiedust.installPackage("graphframes:graphframes:0")
```

If all goes well, you will see the following results:
```
Downloading artifact graphframes:graphframes:0.2.0-spark2.0-s_2.11
Downloaded 326112 of 326112 bytes (100.00%)
Downloaded artifact graphframes:graphframes:0.2.0-spark2.0-s_2.11 to /Users/dtaieb/data/libs/graphframes-0.2.0-spark2.0-s_2.11.jar
Artifact downloaded successfully graphframes:graphframes:0.2.0-spark2.0-s_2.11
>>>Please restart Kernel to complete installation of the new package
Successfully added artifact graphframes:graphframes:0.2.0-spark2.0-s_2.11
```
Notice the line that say please restart kernel to complete installation of the new package. This is needed only the first time. You can restart the kernel by using the Kernel/Restart menu.Once the Kernel is restarted, the library will be added to the classpath and can be used from your python notebook. 
It is important to note that some libraries include python module within it e.g GraphFrames. Pixiedust will automatically add the python file into the SparkContext. However, you will need to explicitly call pixiedust.installPackage at the beginning of every kernel session so that the python modules can be added to the SparkContext.

##Install from maven search repo
Go to the maven search site of your choice, typically [search.maven.org](http://search.maven.org/) and look for the package of your choice, say "org.apache.commons". In the result page, open the link of the component you like, say commons-proxy. You will then get the groupId, artifactId and version that can be used with pixiedust.installPackgage api.  
Note: by default, pixiedust will automatically look for the following 2 maven repo: http://repo1.maven.org/maven2 and http://dl.bintray.com/spark-packages/maven. If you use a custom maven repo, you can specify it using the base keyword argument:
```
import pixiedust
pixiedust.installPackage("groupId:artifactId:0", base="<<url to my custom maven repo>>"
```

##Install a jar directly from an addressable location
In this scenario, you want to install a jar that is not packaged in a maven repository. You can do that by simply providing the url to the jar file. Pixiedust will then bypass the maven look up and directly download the jar from the specified location:

```
import pixiedust
pixiedust.installPackage("https://github.com/ibm-cds-labs/spark.samples/raw/master/dist/streaming-twitter-assembly-1.6.jar")
```

##Managing you packages
You can uninstall a package using the following command:
```
import pixiedust
pixiedust.uninstallPackage("<<mypackage>>")
```

You can also list all the packages installed on your system:
```
import pixiedust
pixiedust.printAllPackages()
```
