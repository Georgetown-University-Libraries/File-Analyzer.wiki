Georgetown University has created a version of the File Analyzer that reads and analyzes Marc records: [Marc File Analyzer](https://github.com/Georgetown-University-Libraries/Marc-File-Analyzer).  This build of this component is not fully automated with Maven.  The build requires a manual download of the Marc4j library.

### Outsourced Marc Record Validation

The purpose of this rule is to validate the contents of Marc files created by a cataloging outsourcing company.  This rule will allow the user to count records by cataloging agency and to validate the presence of required elements.  This rule also contains extensions for validating overlay records used by libraries running a III ILS.

#### Select the Outsourced MARC Validation Import Rule

![](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/Marc/outsourced-01.png)

#### Set runtime options (set local cataloging agencies)

![](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/Marc/outsourced-02.png)

#### Review the report

![](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/Marc/outsourced-03.png)

### Marc Encoding Check (code still in beta)

The purpose of this rule is to identify the encoding of Marc records prior to upload into an ILS system.  If a file contains a mixture of encoding (Marc8 and Unicode), the program will split the input file into an output file for each encoding scheme.

#### Select the Marc Encoding Check Import Rule

![](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/Marc/marc4.jpg)

#### Review the generated report

![](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/Marc/marc5.jpg)

### Marc Record Validator

The Marc Record Validator checks for common issues before importing Marc Records into III's ILS (Millenium, Sierra). It checks fields 949 (item record, including various sub-fields), 960 (order record), 980 (invoice record), and 935 (matching point).

![](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/Marc/marcva-01.png)

#### Review the generated report

![](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/Marc/marcva-02.png)
