## Pre-requisites
* JDK 1.6 or higher (for build)
* JRE 1.6 or higher (for runtime)
* Maven (or you will need to compile the modules manually)

## Installation
* Clone this GitHub repository to your computer
* Open a command window/shell window and cd to the directory where the project is installed
    
    ``C:\Users\yourid\Documents\GitHub\File-Analyzer>``
    
* Run **mvn install** from the root directory

    
    C:\Users\twb27\Documents\GitHub\File-Analyzer>mvn install
    [INFO] Scanning for projects...    
    [WARNING]    
    [WARNING] Some problems were encountered while building the effective model for
    edu.georgetown.library:DemoFileAnalyzer:jar:2.0
    [WARNING] 'build.plugins.plugin.version' for org.apache.maven.plugins:maven-jar
    plugin is missing. @ line 62, column 12
    [WARNING]
    [WARNING] It is highly recommended to fix these problems because they threaten
    he stability of your build.
    [WARNING]
    [WARNING] For this reason, future Maven versions might no longer support buildi
    g such malformed projects.
    [WARNING]
    [INFO] ------------------------------------------------------------------------
    [INFO] Reactor Build Order:
    [INFO]
    [INFO] FileAnalyzer
    [INFO] CoreFileAnalyzer   
    [INFO] DSpaceFileAnalyzer
    [INFO] DemoFileAnalyzer
    [INFO]
    [INFO] ------------------------------------------------------------------------
    [INFO] Building FileAnalyzer 2.0
    [INFO] ------------------------------------------------------------------------
    
    ...
    

## Eclipse Configuration
1. Run maven install locally to download the appropriate version of Apache Tika and BagIt
1. Create a Java project
1. Each FileAnalyzer package will be in its own source folder
    

        <classpath>
            <classpathentry kind="src" path="demo/src/main"/>
            <classpathentry kind="src" path="dspace/src/main"/>
            <classpathentry kind="src" path="core/src/main"/>
            <classpathentry kind="con" path="org.eclipse.jdt.launching.JRE_CONTAINER"/>
            <classpathentry kind="lib" path="C:/Users/yourid/.m2/repository/gov/loc/bagit/4.8/bagit-4.8.jar"/>
            <classpathentry kind="lib" path="C:/Users/yourid/.m2/repository/org/apache/tika/tika-app/1.4/tika-app-1.4.jar"/>
            <classpathentry kind="output" path="bin"/>`
        </classpath>



## Deployments
This code will build 3 flavors of the File Analyzer.
### 1. Core File Analyzer 

All code runs from a self-extracting jar file

### 2. DSpace File Analyzer

This version of the file analyzer is a self-extracting jar file that references the core file analyzer jar file. 

It contains tools for automating the creation of DSpace ingestion folders

### 3. Demo File Analyzer

This version contains extensions illustrating various capabilities of the File Analyzer.  

This version of the file analyzer is a self-extracting jar file that references both the core and dspace file analyzer jar files.

This version of the application uses features of Apache Tika and BagIt