[[DSpace-Institutional-Repository-Ingest]]

***

## Create Ingest Inventory
![](File%20Analyzer%20Image%20-%20Ingest%20Tools%20Inventory.jpg)
### Scan file system for assets to be ingested 
![screen shot](ingest1.jpg)
### Export an inventory spreadsheet and author metadata
![screen shot](ingest2.jpg)

## Generate DSpace Ingest folders from the inventory spreadsheet
### Import the inventory file
![screen shot](ingest3.jpg)

### Optionally provide an exported copy of the metadata registry (JSON format)
Each metadata field provided will be validated against an entry in the metadata registry.

This file can be requested from the DSpace REST API.

/rest/registries/schema

You will need to pass a header Accept: application/json to retrieve this data in JSON format.

![image](https://cloud.githubusercontent.com/assets/1111057/6398698/2c6b946a-bda2-11e4-932c-4351c6c8e6a6.png)

### Review the ingest folder assembly status
![screen shot](ingest4.jpg)

#### Review metadata field entries

![image](https://cloud.githubusercontent.com/assets/1111057/6398724/517aa4c6-bda2-11e4-8ddd-421e3d15a126.png)

## Validate Generated Ingest Folders

Select the parent folder containing a set of ingest folders

### Optionally provide an export of the metadata registry
![image](https://cloud.githubusercontent.com/assets/1111057/6398683/186d2b04-bda2-11e4-8b2c-efdc92b4e5c7.png)

### Review the status of the ingest folders

![image](https://cloud.githubusercontent.com/assets/1111057/6398728/60b8b02c-bda2-11e4-870a-9d75df799995.png)

## Metadata Registry

![image](https://cloud.githubusercontent.com/assets/1111057/6398762/ade74b92-bda2-11e4-8ff4-8c455af6813d.png)

    [
      {
        "prefix":"dc",
        "namespace":"http://dublincore.org/documents/dcmi-terms/",
        "fields":[
          {
             "name":"dc.contributor.advisor",
             "element":"contributor",
             "qualifier":"advisor",
             "description":"Use primarily for thesis advisor."
          },
        ]
      }
    ]

