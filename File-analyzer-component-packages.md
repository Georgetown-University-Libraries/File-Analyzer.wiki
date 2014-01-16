The File Analyzer code base is broken into multiple modules containing different levels of functionality.

## Core Package - requires only Java
The Core package contains [[File Test Rule]]s and [[File Import Rule]]s
* with general applicability to multiple institutions
* that do not depend on libraries other than the core java libraries

#### Count Files By Type
This test counts the number of files found by file extension.
A report will be generated listing the number of files found for each extension as well as a cumulative number of bytes for files of each type.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/core/core1.jpg)

#### List Files
This rule will generate a listing of the full path to every file it finds.
The purpose of this tool is to generate a file list for import into other applications.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/core/core2.jpg)

#### List Directories
This rule will generate a listing of the unique directory names found within a specific directory.
The purpose of this rule is to generate an tracking list when performing a similar **batch process** on a collection of directories.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/core/core3.jpg)

#### Match By Name
This test reports on file size by name regardless of the directory in which a file name is found.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/core/core4.jpg)

#### Match by Base Name
This test reports on file size by base name (no extension) regardless of the directory in which a file name is found.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/core/core5.jpg)

#### Sort By Checksum
This test reports the checksum for a given filename.
The summary report will identify files with the same checksum value.
You may select from a number of standard checksum algorithms.

![screen shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/core/core6.jpg)










## Demo Package - integrated with Apache Tika (for metadata extraction) and BagIt
The Demo package contains [[File Test Rule]]s and [[File Import Rule]]s
* that depend on external libraries
* may not have applicability to multiple institutions
* demonstrate how to customize Core code to implement institution-specific business logic




## DSpace Package - automation of [DSpace](http://www.dspace.org) ingestion tasks
Georgetown University has successfully automated a number of DSpace ingest tasks using the File Analyzer.

OVERVIEW PRESENTATIONS
DSpace Tools Overview
- http://prezi.com/wridwe2h0d4a/automating-dspace-folder-creation/?kw=view-wridwe2h0d4a&rc=ref-16497460
- http://prezi.com/cigoderbzi2g/dspace-ingest-via-file-analyzer/?kw=view-cigoderbzi2g&rc=ref-16497460

OpenRepositories 2013 Presentation
- http://or2013.net/sessions/focus-your-content-not-ingesting-your-content
- http://or2013.net/sites/or2013.net/files/slides/OR2013%20Focus%20on%20Your%20Content.ppt

WRLC (Washington Research Library Consortium) Forum Presentation - Sept 2013
- https://docs.google.com/presentation/d/1hqbusyuNcsphFeAmsNuI3120c4iQqBycB9n7RQ6txdA/pub?start=false&loop=false&delayms=3000

### Custom Packages
An institution can create their own module containing highly customized rules.

#### Create Your Own FileAnalyzer
    public class GUFileAnalyzer extends DirectoryTable {

    public GUFileAnalyzer(File f, boolean modifyAllowed) {
        super(f, modifyAllowed);
        this.title = "Georgetown University Libraries File Analyzer";
        this.message = "File Analyzer customized for use by the Georgetown University Libraries.";
        this.refreshTitle();
    }
    
    protected ActionRegistry getActionRegistry() {
        return new GUActionRegistry(this, modifyAllowed);
    }

    protected ImporterRegistry getImporterRegistry() {
        return new GUImporterRegistry(this);
    }
    public static void main(String[] args) {
        if (args.length > 0)
            new GUFileAnalyzer(new File(args[0]), false);        
        else
            new GUFileAnalyzer(null, false);        
    }

    }

#### Create an ActionRegistry to register your custom [[File Test Rule]] classes (and to remove default ones)
    public class GUActionRegistry extends DemoActionRegistry {
    
    private static final long serialVersionUID = 1L;

    public GUActionRegistry(FTDriver dt, boolean modifyAllowed) {
        super(dt, modifyAllowed);
        
        removeFT(IngestInventory.class);
        removeFT(IngestValidate.class);
        add(new GUIngestInventory(dt));
        add(new GUIngestValidate(dt));
    }

    }

#### Create an ImporterRegistry to register your Custom [[File Import Rule]]s
    public class GUImporterRegistry extends DemoImporterRegistry {
    
    private static final long serialVersionUID = 1L;

    public GUImporterRegistry(FTDriver dt) {
        super(dt);
        add(new OutputToBursar(dt));
    }

    }
