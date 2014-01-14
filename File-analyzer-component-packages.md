The File Analyzer code base is broken into multiple modules containing different levels of functionality.

### [[Core Package]] - requires only Java
The Core package contains [[File Test Rule]]s and [[File Import Rule]]s
* with general applicability to multiple institutions
* that do not depend on libraries other than the core java libraries

### [[Demo Package]] - integrated with Apache Tika (for metadata extraction) and BagIt
### [[DSpace Package]] - automation of [DSpace](http://www.dspace.org) ingestion tasks

### Custom Packages
An institution can create their own module containing highly customized rules.
