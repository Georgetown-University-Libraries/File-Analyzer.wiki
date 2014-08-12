[DSpace](http://dspace.org/) is an open-source repository platform.  The File Analyzer contains a number of rules to automate the ingestion of resources into DSpace.

## Ingest Automation Presentations
* http://or2013.net/sites/or2013.net/files/slides/OR2013%20Focus%20on%20Your%20Content.ppt
* http://prezi.com/wridwe2h0d4a/automating-dspace-folder-creation/?kw=view-wridwe2h0d4a&rc=ref-16497460
* http://prezi.com/cigoderbzi2g/dspace-ingest-via-file-analyzer/?kw=view-cigoderbzi2g&rc=ref-16497460

## Create Ingest Inventory
### Scan file system for assets to be ingested 
![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/Stories/Georgetown/ingest1.jpg)
### Export an inventory spreadsheet and author metadata
![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/Stories/Georgetown/ingest2.jpg)

## Generate DSpace Ingest folders from the inventory spreadsheet
### Import the inventory file
![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/Stories/Georgetown/ingest3.jpg)

### Review the ingest folder assembly status
![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/Stories/Georgetown/ingest4.jpg)

## Generate DSpace Ingest folders from ProQuest ETD files
![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/dspace/etd1.jpg)

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/dspace/etd2.jpg)

## Convert ETD Metadata (in DSpace) to MARC

Using a DSpace metadata export as input, use the following task to generate MARC records.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/dspace/marc1.jpg)

Marc XML record files will be generated for each item.  A consolidate XML file will be created for the entire collection.