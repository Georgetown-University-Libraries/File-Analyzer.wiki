<iframe src="https://docs.google.com/presentation/d/1hqbusyuNcsphFeAmsNuI3120c4iQqBycB9n7RQ6txdA/embed?start=false&loop=false&delayms=3000" frameborder="0" width="960" height="749" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>
## Purpose of the File Analyzer

The File Analyzer is a general purpose desktop (and command line) tool designed to automate simple, file-based operations.  The File Analyzer assembles a toolkit of tasks a user can perform

* Present tasks in a simple User Interface
* Reduce learning curve when deploying a new task
* New tasks are easy for a user to locate

New File Analyzer rules can be written quickly and easily (I hope) to automate new tasks.

The File Analyzer was originally developed at the National Archives and Records Administration.  The Georgetown University Libraries are maintaining the newest version of this application.

## What is the File Analyzer?

Desktop Application written in Java

What does it do?
* Scans a file system and performs a [[File Test Rule]] on files
* Imports a file with a [[File Import Rule]], and performs an action on records within the file
* Presents summary results
* Results Merging

Customizable
* Easy to add additional rules to the application to implement local business rules
* Same UI for all tasks

A command-line interface is also available to automate tasks that are run frequently.

## File Analyzer Components
* [[Core Package]] - requires only Java
* [[Demo Package]] - integrated with Apache Tika (for metadata extraction) and BagIt
* [[DSpace Package]] - automation of [DSpace](http://www.dspace.org) ingestion tasks

## More Information
* [[Installation instructions]]
* [[File Analyzer Stories]]
* [[Latest Features]]
* [[User Interface Overview]]
* [[Command Line Interface]]
* [[Batch Processing]]
* [[Coding New Rules]]