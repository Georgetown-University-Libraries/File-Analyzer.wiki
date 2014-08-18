This rule was written to provide [BagIt](https://github.com/LibraryOfCongress/bagit-java/) functionality through the File Analyzer.  This rule was designed for users who perform other digitization tasks using the File Analyzer.

## Verify Bag
Given an existing Bag, verify that the integrity of the Bag contents.
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/BagIt/i1.png)

![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/BagIt/i2.png)


## Create a Bag from an existing directory
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/BagIt/i3.png)

![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/BagIt/i4.png)

## TODO's

### Enable the source of a bag to be any of the following options
* Root folder
* Subfolders of root folder
* Files contained within root folder (matching by name)

Assumption: all 3 are needed.  Currently only the root folder is supported.

### Enable the creation of directory bags and zip file bags 
Ensure that the validation task works in both instances.

Assumption: directories.  Zip support would be useful to add