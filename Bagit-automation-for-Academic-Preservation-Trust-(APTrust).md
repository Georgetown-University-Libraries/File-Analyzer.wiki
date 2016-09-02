This rule was written to generate bag files for [Academic Preservation Trust (APTrust)](http://academicpreservationtrust.org/) functionality through the File Analyzer.  

The generated bag file will conform to the [APTrust BagIt Profile](https://sites.google.com/a/aptrust.org/aptrust-wiki/technical-documentation/processing-ingest/aptrust-bagit-profile)

See [[Bagit automation]]

![screen shot](bag.jpg)

## Demonstration Video
This video demonstrates the workflows developed by the Georgetown University Library to export content to Academic Preservation Trust.

[![Demonstration Video](https://i.ytimg.com/vi/SiMlY0g9cn0/hqdefault.jpg)](https://youtu.be/SiMlY0g9cn0)

_Note: Georgetown University Library IT has developed a command line interface to the APTrust API.  See https://github.com/Georgetown-University-Libraries/APTUploadVerification_

## Test Data

![screen-shot](bagtd.png)

## Create a APT Directory Bag from an existing directory

![screen-shot](aptc1.png)

![screen-shot](aptc2.png)

![screen-shot](aptc3.png)

![screen-shot](aptc4.png)

## Verify APT Directory Bag
Given an existing Directory Bag, verify that the integrity of the Bag contents.

![screen-shot](aptadv.png)

![screen-shot](aptv1.png)

![screen-shot](aptv2.png)

## Create a APT Zip Bag from an existing directory

![screen-shot](aptzc1.png)

![screen-shot](aptzc2.png)

![screen-shot](aptzc3.png)

## Verify APT Zip Bag

![screen-shot](aptzv1.png)

![screen-shot](aptzv2.png)

## APTrust TAR File Support

https://github.com/Georgetown-University-Libraries/File-Analyzer/releases/tag/v4.0.3

# Command Line Interface to the APT Bagging Function

## AIP Zip File Packaging
_This function takes an DSpace AIP Zip File and packages it into an APTrust bag file_

apt-export]$ java -cp ~/fileAnalyzer/FileAnalyzerBagUtils-2.0.jar edu.georgetown.library.fileAnalyzer.cmd.AIPToAPTCmd -sendid sendid -srcorg srcorg -zip -institution 10822-761808.zip
Bag Complete: 3 item(s) written to bag (srcorg.10822_761808.tar)
apt-export]$ ls
10822-549388  10822-550884.zip  10822-761481.zip  10822-761808.zip  srcorg.10822_761808.tar

## AIP Directory Packaging
_This function takes an DSpace AIP Directory and packages it into an APTrust bag file_

apt-export]$ java -cp ~/fileAnalyzer/FileAnalyzerBagUtils-2.0.jar edu.georgetown.library.fileAnalyzer.cmd.AIPToAPTCmd -sendid sendid -srcorg srcorg -institution -dir 10822-549388 
Bag Complete: 2 item(s) written to bag (srcorg.10822_549388.tar)
apt-export]$ ls
10822-549388  10822-550884.zip  10822-761481.zip  10822-761808.zip  srcorg.10822_549388.tar  srcorg.10822_761808.tar