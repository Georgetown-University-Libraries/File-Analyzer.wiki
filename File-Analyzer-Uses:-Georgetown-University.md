![Georgetown University Library](http://www.library.georgetown.edu/sites/default/files/library-logo.png)

The following rules that are included in the File Analyzer Code Base

### Institutional Repository Ingest Automation

[DigitalGeorgetown](https://repository.library.georgetown.edu/) is the institutional repository of Georgetown University.  DigitalGeorgetown is built upon [DSpace](http://dspace.org/), and open-source repository platform.  The [Georgetown University Library](library.georgetown.edu) has automated a number of ingest workflows for this repository.

* [[DSpace Institutional Repository Ingest]] Screenshots

### Validation of Counter-Compliant E-Resources Reports

* [[Counter Compliant Reports]]

### Digitization Workflows
* [[BagIt Automation]]
* [[Identify Digital Derivatives]] (find groups of items sharing a common base file name)
* [[Read checksum files]] 

## University-specific implementations 
Note that the following rules are not distributed with the File Analyzer code base.

### Patron File Processing
This rule applies library specific business rules to patron files when importing and exporting data from the ILS (integrated library system). 
![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Stories/Georgetown/GU1.jpg)

### Reporting Library Fines Across the University
![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Stories/Georgetown/GU2.jpg)

### Converting ILS Invoice Data to the University Accounting System
The university is migrating to a new accounting system.  The ILS invoicing system cannot support the level of detail required by the new accounting system.  The Georgetown University Library has written a custom File Analyzer rule to map legacy accounting codes into the fully qualified accounting records required by the new accounting system.

