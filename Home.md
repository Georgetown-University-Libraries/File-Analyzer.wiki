The File Analyzer is a general purpose desktop (and command line) tool designed to automate simple, file-based operations.  The File Analyzer assembles a toolkit of tasks a user can perform.

The tasks that have been written into the File Analyzer code base have been optimized for use by libraries, archives, and other cultural heritage institutions.

## Purpose of the File Analyzer
### Imagine that you have a collection of files spread across multiple directories

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Overview/Slide1.JPG)

### What you might want to do with each file

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Overview/Slide2.JPG)

### The File Analyzer can scan your files and perform a [[File Test Rule]] on each file

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Overview/Slide3.JPG)

### Imagine instead that you have a single file containing multiple records

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Overview/Slide4.JPG)

### What you might want to do with this file of records

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Overview/Slide5.JPG)

### The File Analyzer can apply an [[File Import Rule]] against every record and generate a reprt

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Overview/Slide6.JPG)

### The results of multiple File Analyzer operations can be merged for comparison purposes

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Overview/Slide7.JPG)

## What is the File Analyzer?

Desktop Application written in Java

What does it do?
* Scans a file system and performs a [[File Test Rule]] on files
* Imports a file with a [[File Import Rule]], and performs an action on records within the file
* Presents summary results that can be filtered, sorted, and exported
* Results Merging

Customizable
* Easy to add additional rules to the application to implement local business rules
* Same UI for all tasks

A command-line interface is also available to automate tasks that are run frequently.

## Benefits of the File Analyzer? 
The File Analyzer provides a common interface for simple automation of tasks.

* Present tasks in a simple User Interface
* Reduce learning curve when deploying a new task
* New tasks are easy for a user to locate

New File Analyzer rules can be written quickly and easily.


## File Analyzer Stories
The File Analyzer was originally developed at the National Archives and Records Administration as a part of the 1940 Census Digitization project.  The Georgetown University Libraries are maintaining the newest version of this application.

* * [[DSpace Institutional Repository Ingest]] Screenshots

### Validation of Counter-Compliant E-Resources Reports

* [[Counter Compliant Reports]]
* Digitization Support: 
** [[BagIt Automation]], [[Identify Digital Derivatives]], [[Read checksum files]] 
* [[File Analyzer Uses: Georgetown University]]

## File Analyzer Components
The File Analyzer code base is broken into multiple modules containing different levels of functionality.

* [[Core Package]] - requires only Java
* [[Demo Package]] - integrated with Apache Tika (for metadata extraction) and BagIt
* [[DSpace Package]] - automation of [DSpace](http://www.dspace.org) ingestion tasks

An institution can create their own module containing highly customized rules.

## More Information
* [[Installation instructions]]
* [[File Analyzer Stories]]
* [[Latest Features]]
* [[User Interface Overview]]
* [[Command Line Interface]]
* [[Batch Processing]]
* [[Coding New Rules]]