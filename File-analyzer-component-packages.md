The File Analyzer code base is broken into multiple modules containing different levels of functionality.

### Core Package - requires only Java
The Core package contains [[File Test Rule]]s and [[File Import Rule]]s
* with general applicability to multiple institutions
* that do not depend on libraries other than the core java libraries

### Demo Package - integrated with Apache Tika (for metadata extraction) and BagIt
The Demo package contains [[File Test Rule]]s and [[File Import Rule]]s
* that depend on external libraries
* may not have applicability to multiple institutions
* demonstrate how to customize Core code to implement institution-specific business logic

### DSpace Package - automation of [DSpace](http://www.dspace.org) ingestion tasks
Georgetown University has successfully automated a number of DSpace ingest tasks using the File Analyzer.

OVERVIEW PRESENTATIONS
DSpace Tools Overview
- http://prezi.com/wridwe2h0d4a/automating-dspace-folder-creation/?kw=view-wridwe2h0d4a&rc=ref-16497460
- http://prezi.com/cigoderbzi2g/dspace-ingest-via-file-analyzer/?kw=view-cigoderbzi2g&rc=ref-16497460

OpenRepositories 2013 Presentation
- http://or2013.net/sessions/focus-your-content-not-ingesting-your-content
- http://or2013.net/sites/or2013.net/files/slides/OR2013%20Focus%20on%20Your%20Content.ppt

WRLC (Washington Research Library Consortium) Forum Presentation - Sept 2013
- https://docs.google.com/presentation/d/1hqbusyuNcsphFeAmsNuI3120c4iQqBycB9n7RQ6txdA/pub?start=false&loop=false&delayms=3000

### Custom Packages
An institution can create their own module containing highly customized rules.
