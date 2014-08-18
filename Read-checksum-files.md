## Step 1: compute checksums on files
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/VendorCheck/i1.png)
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/VendorCheck/i2.png)
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/VendorCheck/i3.png)

## Step 2: Read vendor-supplied checksum files.  

This rule has currently been hard-coded to match the conventions provided by our vendor.  The files are formatted as follows
* md5 checksum value
* " *" as a separator
* digital file name
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/VendorCheck/i4.png)
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/VendorCheck/i5.png)

## Step 3: compare the values

![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/VendorCheck/i6.png)
