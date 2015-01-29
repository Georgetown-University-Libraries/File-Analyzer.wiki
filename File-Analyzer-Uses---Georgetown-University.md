![Georgetown University Library](http://www.library.georgetown.edu/sites/default/files/library-logo.png)

The Georgetown University Library has developed FileAnalyzer tasks for nearly every department within the library.  Where practical, code has been made available on GitHub.  

For some tasks, the code is so institution specific that the task code is impractical to share.  A narrative describing those custom solutions is outlined below.

* Solutions for Digital Services
* Solutions for Library Systems
* Solutions for Access Services
* Solutions for Technical Services

## Solutions for Digital Services

[DigitalGeorgetown](https://repository.library.georgetown.edu/) is the institutional repository of Georgetown University.  DigitalGeorgetown is built upon [DSpace](http://dspace.org/), and open-source repository platform.  The [Georgetown University Library](library.georgetown.edu) has automated a number of ingest workflows for this repository.  Georgetown enhanced the [[DSpace Institutional Repository Ingest]] rules to apply DigitalGeorgetown metadata standards on ingest.

## Solutions for Library Systems 
Note that the following rules are not distributed with the File Analyzer code base.

### Patron File Processing
This rule applies library specific business rules to patron files when importing and exporting data from the ILS (integrated library system). 
![screen shot](GU1.jpg)

## Solutions for Access Services

### Reporting Library Fines Across the University
![screen shot](GU2.jpg)

## Solutions for Technical Services

### Converting ILS Invoice Data to the University Accounting System
The university is migrating to a new accounting system.  The ILS invoicing system cannot support the level of detail required by the new accounting system.  The Georgetown University Library has written a custom File Analyzer rule to map legacy accounting codes into the fully qualified accounting records required by the new accounting system.

