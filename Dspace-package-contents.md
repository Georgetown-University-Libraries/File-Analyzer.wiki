[[File analyzer component packages]]

See [[DSpace]]

## File Test Rules

#### Ingest Inventory

Create an inventory spreadsheet.  Save this spreadsheet in the root directory where the search was launched.
Use the filters to select files of interest (i.e. pdf or image).  
Thumbnail files will be identified if they conform to DSpace naming conventions (i.e. filename.pdf.jpg)
Use the property fields to designate the metadata that will be ingested for each item. 
dc.title and dc.date.created are required.
Items that appear to be thumbnails will be skipped.  (i.e. a.jpg.jpg will be skipped if a.jpg exists)

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/dspace/dspace1.jpg)
