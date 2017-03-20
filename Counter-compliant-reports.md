While attempting to aggregate usage statistics from e-resources vendors, the Georgetown University Electronic Resources team discovered that many vendor-provided files were did not fully conform to the [COUNTER Compliance](http://www.projectcounter.org/) standard.  

An extension was added to the File Analyzer to detect (and fix where possible) non-conforming usage statistics files.

A solution was implemented for 4 COUNTER report types.

![](File%20Analyzer%20Image%20-%20Counter%20Compliance.jpg)

![screen-shot](counteri1.png)

If an error is fixable, the report will indicate that the fix was applied.  The fix will be applied to a copy of the input file.

The code currently supports of handful of report types.  Rules can easily be created to extend the functionality to other counter report types.  Please notify the repository owner if you are interested in extending this functionality.

The generated report has lots of information.  The filters are handy for looking at specific information.
![screen-shot](counteri2.png)

Working with a single file: When working with a single file, a report will be generated for every cell that is analyzed (valid or invalid).
![screen-shot](counteri3.png)

![screen-shot](counteri4.png)
