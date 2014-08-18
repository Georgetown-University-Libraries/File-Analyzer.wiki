## Step 1: compute checksums on files
![screen-shot](VendorCheck/i1.png)
![screen-shot](VendorCheck/i2.png)
![screen-shot](VendorCheck/i3.png)

## Step 2: Read vendor-supplied checksum files.  

This rule has currently been hard-coded to match the conventions provided by our vendor.  The files are formatted as follows
* md5 checksum value
* " *" as a separator
* digital file name
![screen-shot](VendorCheck/i4.png)
![screen-shot](VendorCheck/i5.png)

## Step 3: compare the values

![screen-shot](VendorCheck/i6.png)
