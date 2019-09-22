_This page has been published as http://bit.ly/as2dspace._

The Georgetown University Library has developed workflows to synchronize metadata between [DSpace](http://dspace.org) and [ArchivesSpace](http://archivesspace.org/) using File-Analyzer.

Descriptive metadata of archival objects is created in ArchivesSpace.  That metadata can be exported and re-used for the presentation of Digital Objects within DSpace.

Once Digital Objects have been created in DSpace, links to the publicly available digital objects can be placed back into ArchivesSpace in order to facilitate hierarchical navigation of the archival resources in the ArchivesSpace public interface.

![Workflow Overview Diagram](EAD-to-DAO-Workflow.png)

## Overview Presentation

- [ArchivesSpace Forum Presentation](https://docs.google.com/presentation/d/e/2PACX-1vSlHhLglSw0th0BxcjdQnuLlgjZVqvlR31bP5XnMAjrO1M_M4hzHLWO1_mmigiLN_ApMzs1Ofss_aG8/pub?start=false&loop=false&delayms=3000) by Terry Brady and Suzanne Chase, March 2019
  - [Slide Export](ASForum.pptx)
- [Open Repositories 2019 Presentation](https://docs.google.com/presentation/d/e/2PACX-1vS2A1lDezk1q6cXoobnZhL3iefqLmN5-VUxo1dcMGWUlt362FvYpHb2y_gY_6YdAtYmPXbRTrzNfdlX/pub?start=false&loop=false&delayms=3000) by Terry Brady, June 2019
  - [Slide Export](OR2019-ASpace.pptx)

## Tools Used
- File Analyzer (open source program developed by Georgetown’s Library IT Department) for converting ArchivesSpace EAD XML metadata into Dublin Core
  - https://github.com/Georgetown-University-Libraries/File-Analyzer
  - http://bit.ly/as2dspace
- Excel and Google sheets for editing and adding to item-level Dublin Core metadata
- DSpace ingest tools for batch uploading digital objects and their metadata
  - https://wiki.duraspace.org/display/DSDOC6x/Importing+and+Exporting+Items+via+Simple+Archive+Format
- DSpace report tools for exporting digital object and thumbnail URLs
  - https://wiki.duraspace.org/display/DSDOC6x/REST+Based+Quality+Control+Reports
- Harvard’s Excel Import Plugin for creating digital object records in ArchivesSpace
  - https://github.com/harvard-library/aspace-import-excel
- Sample Collections
  - ArchivesSpace Student Catalogs Resource Page
    - https://findingaids.library.georgetown.edu/repositories/12/resources/12157
  - DSpace Student Catalogs Collection
    - https://repository.library.georgetown.edu/handle/10822/1045094

## Export an Archival Resource as an EAD

## Convert the EAD to Dublin Core Metadata

This process requires a modification to the DSpace Metadata Registry to save an identifier from ArchivesSpace.

Note that the archival object refid is exported.

![Select the EAD to DC Converter in File Analyzer](ead1.png)

![Sample Ouput](ead2.png)

## Create Digital Archival Objects (DAO) in DSpace

Use the DSpace bulk metadata edit process or DSpace ingest folder import process to ingest this metadata.

The File Analyzer can assist with these workflows.

![DSpace Ingest Report](ead3.png)

## Export the DSpace Metadata for the collection

The DSpace REST Report tools can assist in the export of metadata along with the associated thumbnail URL's.

![Exported Dublin Core  metadata for DAO's](eaddao1.png)

Use the File Analyzer to prepare a DAO import file for ArchivesSpace

![Mapping DC fields to ArchivesSpace DAO Fields - Part 1](eaddao2.png)

![Mapping DC fields to ArchivesSpace DAO Fields - Part 2](eaddao3.png)

## Use the Harvard DAO Plugin for ArchivesSpace to create DAO objects in ArchivesSpace

See https://github.com/harvard-library/aspace-import-excel

The digital objects will now be accessible in the ArchivesSpace public interface.

![Sample Archival Object with DAO](eaddao4.png)
