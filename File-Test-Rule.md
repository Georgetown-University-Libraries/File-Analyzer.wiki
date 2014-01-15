The File Analyzer Tool walks a directory tree and performs a "File Test" on each file that is encountered.  The application framework allows new File Tests to be quickly developed and deployed into the application.  The results of each File Test are compiled into a table that summarizes the results of the analysis.
 
A File Test is a simple set of actions that are performed upon a single file such as filename validation, file size statistical analysis, checksum calculation, file type extraction.  Depending on the action, the content of the file may or may not be read.  Each File Test is configured with filters that determine which files will be processed by the File Test (i.e. only image files).
 
Each File Test will generate a table of results.  The number of columns and the definition of the columns will vary from test to test.  For example, a file type analysis will report the file extension and the number of files discovered with that extension.  The checksum file tests will report the name of a file and the checksum string associated with that file.
 
The File Analyzer tool can be run as a GUI in which the results are displayed in a table. The File Analyzer can also be run in batch mode.  In batch mode, the results will be written to a tab-separated file.  The GUI version of the application allows the results of multiple executions to be merged.  The merged information can be filtered to display matching values and mismatched values.

##Components of a File Test
### Name and description: explains the File Test to a user
![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/FileTest/FT1.jpg)

``
  public class NameChecksum extends DefaultFileTest {
    
    public String toString() {
        return "Sort By Checksum";
    }
    public String getShortName(){return "Checksum";}
 
    public String getDescription() {
        return "This test reports the checksum for a given filename.\n" +
            "The summary report will identify files with the same checksum value.\n" +
            "You may select from a number of standard checksum algorithms.";
        }
    }
``

### Filters: determine the files that the test will operate upon
![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/FileTest/FT2.jpg)

### Properties: runtime parameters that the user can pass to the File Test
![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/FileTest/FT3.jpg)

### Result Stats: defines the resulting information that will be displayed to the user (as a table)
![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/FileTest/FT4.jpg)

### Result Key: defines the unique key value that will be saved for each file (or set of files) that is processed
![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/FileTest/FT5.jpg)

### Code the FileTest
In the example displayed above, a checksum is generated on the file using the algorithm provided by the user.

Other code
* Indicate how to handle directories and files (beyond the filter settings)
* Provide an initial task and a summary task if needed

[Sample Code](https://gist.github.com/terrywbrady/8442822)