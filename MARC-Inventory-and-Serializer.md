[[Marc-File-Analyzer-Package-Contents]]

***
## MARC Inventory and Serializer

![](File%20Analyzer%20Image%20-%20Marc%20Inventory%20and%20Serializer.jpg)

* The "MARC Inventory" Importer reports Bib IDs and MD5 hash of marc records in a MARC file (.mrc or .dat)

![001](https://cloud.githubusercontent.com/assets/6979261/3677483/f8b52a52-1291-11e4-887b-db18f5401118.png)

![002](https://cloud.githubusercontent.com/assets/6979261/3677484/fa4867bc-1291-11e4-9459-fbc3dc662857.png)

* The "Marc Serializer" importer will serialize individual bib records from a marc file into one text file per bib. The bib id number will be used to name the output file.

![003](https://cloud.githubusercontent.com/assets/6979261/3677518/50ef1660-1292-11e4-99a0-3dec12e37e29.png)

Optionally, a file of bib ids may be provided to the importer to select only specific bibs to be serialized.  If no file is provided, all bibs will be output.

![004](https://cloud.githubusercontent.com/assets/6979261/3677520/552b052c-1292-11e4-9257-05c49c058506.png)

![005](https://cloud.githubusercontent.com/assets/6979261/3677523/5a71bc60-1292-11e4-849b-caeb45e73537.png)

If bib id matches, individual marc file will be generated for each matching record.

![006](https://cloud.githubusercontent.com/assets/6979261/3677533/6e269e88-1292-11e4-83ed-63196026adce.png)