The Georgetown University Library has developed workflows to synchronize metadata between [DSpace](http://dspace.org) and [ArchivesSpace](http://archivesspace.org/) using File-Analyzer.

Descriptive metadata of archival objects is created in ArchivesSpace.  That metadata can be exported and re-used for the presentation of Digital Objects within DSpace.

Once Digital Objects have been created in DSpace, links to the publicly available digital objects can be placed back into ArchivesSpace in order to facilitate hierarchical navigation of the archival resources in the ArchivesSpace public interface.

![Workflow Overview Diagram](EAD-to-DAO-Workflow.png)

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