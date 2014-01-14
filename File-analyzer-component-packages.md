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

### [[DSpace Package]] - automation of [DSpace](http://www.dspace.org) ingestion tasks

### Custom Packages
An institution can create their own module containing highly customized rules.
