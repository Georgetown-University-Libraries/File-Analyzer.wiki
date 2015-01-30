Georgetown University has created a version of the File Analyzer that reads and analyzes Marc records: [Marc File Analyzer](https://github.com/Georgetown-University-Libraries/Marc-File-Analyzer).  This build of this component is not fully automated with Maven.  The build requires a manual download of the Marc4j library.

### Tasks
* [[Outsourced MARC Record Validation]]
* [[MARC Encoding Check]]
* [[MARC Record Validator]]


### MARC Encoding Check

![](File Analyzer Image - Detect Marc Encoding.jpg)

The purpose of this rule is to identify the encoding of MARC records prior to upload into an ILS system.  If a file contains a mixture of encoding (MARC8 and Unicode), the program will split the input file into an output file for each encoding scheme.

#### Select the MARC Encoding Check Import Rule

![](marc4.jpg)

#### Review the generated report

![](marc5.jpg)

### MARC Record Validator

![](File Analyzer Image - Marc Validation.jpg)

The MARC Record Validator checks for common issues before importing MARC Records into III's ILS (Millenium, Sierra). It checks fields 949 (item record, including various sub-fields), 960 (order record), 980 (invoice record), and 935 (matching point).

![](marcva-01.png)

#### Review the generated report

![](marcva-02.png)
