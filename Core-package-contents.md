[[File analyzer component packages]]

## File Test Rules

#### Count Files By Type
This test counts the number of files found by file extension.
A report will be generated listing the number of files found for each extension as well as a cumulative number of bytes for files of each type.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/core1.jpg)

#### List Files
This rule will generate a listing of the full path to every file it finds.
The purpose of this tool is to generate a file list for import into other applications.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/core2.jpg)

#### List Directories
This rule will generate a listing of the unique directory names found within a specific directory.
The purpose of this rule is to generate an tracking list when performing a similar **batch process** on a collection of directories.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/core3.jpg)

#### Match By Name
This test reports on file size by name regardless of the directory in which a file name is found.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/core4.jpg)

#### Match by Base Name
This test reports on file size by base name (no extension) regardless of the directory in which a file name is found.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/core5.jpg)

#### Sort By Checksum
This test reports the checksum for a given filename.
The summary report will identify files with the same checksum value.
You may select from a number of standard checksum algorithms.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/core6.jpg)

#### Match by Path
This test counts the number of items found in a specific directory.  This test will also compute cumulative totals found for each directory that is scanned.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/core7.jpg)

#### Count by Type and Directory
This test counts the number of items found in a specific directory.  This test will also compute cumulative totals found for each directory that is scanned.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/core8.jpg)

#### Random Sampling Mil 105E
This test will return a list of files in random order for QC processing.
Select the AQL (acceptable quality level) target for your test.  
This rule will generate a random sample of the appropriate size based on the number of files found.
See http://en.wikipedia.org/wiki/MIL-STD-105 for an explaination.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/core9.jpg)

Using the Filter and Export capabilities of the File Analyzer, a random sampling can be exported for use in a quality control process.

#### Lowercase Test
This test will check that all files are named with only lowercase characters.
The File Analzyer can be re-compiled to allow the actual re-name to take place.

This code is provided as an example of how to create a file name validation routine in the File Analyzer.  A robust set of pattern matching can be applied to ensure that a collection of files conform to naming standards.  When files within a driectory should contain a numeric sequence, pattern matching can be performed to ensure that there are no breaks in sequence.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/core10.jpg)

    class LowercaseTest extends NameValidationTest {

    public LowercaseTest(FTDriver dt, FileTest nextTest) {
        super(dt, new ValidPattern("^[^A-Z]*$", false),nextTest, "Lowercase","Lowercase");
        testPatterns.add(new RenameablePattern(".*", false){
            public String getMessage(File f, Matcher m) {
                return "";
            }

            public File getNewFile(File f, Matcher m) {
                return new File(f.getParentFile(), f.getName().toLowerCase());
            }
            
        });
    }

#### Digital Derivatives
See [[Identify digital derivatives]]

#### Counter Compliance (CSV)
In the core package, the Counter Compliance tests apply only to text files.  Use the updated version in the Demo package to parse XLSX files as well.

See [[Counter compliant reports]]

## File Import Rules

#### Import Delimited File

This rule will import a delimited file (comma separated, tab separated, etc).  Please specify the delimiter character to use.

#### Regular Expression Parser

This rule will parse each line of a file and add it to the results table.
This rule requires an understanding of regular expressions.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/corei1.jpg)

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/corei2.jpg)

#### Multi Parser

This rule will parse each line of a file against a sequence of regular expressions.  Resulting values are stored in named matching groups.  The sequence of patterns to apply to the file are stored in a rule file.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/multi1.jpg)

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/multi2.jpg)

    [COLS]
    FIRST,LAST,ID,COST
    
    [PATTERNS]
    # Sample Comment 1
    ^(?<FIRST>[^\t\-]+)-(?<ID>[^\t]+)\t(?<LAST>[^\t]+).*\$(?<COST>\d+).*$
    ^(?<FIRST>[^\t\-]+)-(?<ID>[^\t]+)\t(?<LAST>[^\t]+).*$
    # Sample Comment 2
    ^(?<FIRST>[^\t\-]+)\t(?<LAST>[^\t]+).*\$(?<COST>\d+).*$
    ^(?<FIRST>[^\t\-]+)\t(?<LAST>[^\t]+).*$
    ^$

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/multi3.jpg)

#### Count Key
Count the number of times a key value appears in a file.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/corei3.jpg)

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/gh-pages/doc/WikiScreenShots/core/corei4.jpg)

#### Counter Compliance - CSV

#### Counter Compliance (CSV)
In the core package, the Counter Compliance tests apply only to text files.  Use the updated version in the Demo package to parse XLSX files as well.  The Counter Compliance Importer operates on a single file rather than on a collection of files.

See [[Counter compliant reports]]
