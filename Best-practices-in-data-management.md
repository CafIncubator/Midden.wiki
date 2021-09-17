# Introduction

Midden is designed to foster good data management practices. Although Midden can be customized in a way that these practices are not followed, there is an assumption that they are. Notably, the following are concepts used by Midden and understanding them can help groups better manage data.

## Organization

An organization is an loosely defined entity with similar governance, employees, funding, organizational structure, etc. It could be an academic lab, a research group, an interdisciplinary group based on a shared grant, and so on. Midden does not have a concept of “organization” _per se_ but it is assume the deployment of the tool functions to manage the data for the organization. 

## Data Zones

Data are grouped by similar maturity and access level. E.g., raw data that is accessible by data collectors and principal investigators is stored separately from cleaned data that can be shared with collaborators. This can be realized at an organization as a laboratory drive for output from analytic equipment (“raw zone”), cloud storage like Google Drive for exploration and data cleanup (“work zone”) and a relational database for cleaned and quality-controlled data (“production zone”).

If organizations do not wish to utilize this practice, they can define a single data zone.

## Projects

It is assumed that every dataset belongs to a single project and each project is uniquely identified by its name. All datasets belonging to a single project are grouped within a top level project container (a folder, a blob container, related based on a foreign key in a database). 

## Datasets

Datasets are groups of data with the same structure. If using a system with file hierarchy it is recommended that files for a dataset be stored inside a directory specific for that dataset. In practice this may be slightly redundant as a single file may reside within a dataset folder. However, doing this will allow versioning through naming files with a timestamp suffix and will allow datasets composed of multiple files (e.g. timeseries data or spatial data). If the structure of the data changes (adding a column, renaming a column) then a new dataset should be created – this practice aids in machine processing and reproducible science.

## Data Stores

The data storage system is referred to as a data store. Usually there is a close relationship between the data store and the data zone. 

## Example

A group of scientists just landed a multi-million dollar grant. After their panic subsides they decide to get down to business. First, they wisely decide to figure out what they actually wrote in their data management plan. After a few meetings they decide to use two different systems; a suite of network attached storages (NAS) for individuals PIs/labs for raw data and a shared folder on Microsoft OneDrive for data that is ready for analysis. They define a series of projects corresponding to different research initiatives and give them unique names. As they collect data they create a folder in a given NAS with a descriptive name of the source of data. As they data are cleaned and, possible, merged, new datasets are created and loaded into a descriptive name in OneDrive.

In this example, the organization is the group of PIs. Each NAS is a data store, as is the top-most OneDrive folder. There are two data zones: raw and production. Each research initiative is a project and each folder within that is a dataset. 

```
nas1
|
└───Project01
|   |
|   └───TDR_probe
|   |   | day1-data.csv
|   |   | day2-data.csv
|   |   | ... etc...
|   |   
|   └───bulk_density
|       | complete-data_20200101.csv
|       | compelte-data_20200101.csv
|
└───Project03
    |
    └───species_composition
        | start-season.csv
        | end-season.csv

nas2
|
└───Project02
    └───met-data
        | day1-data.csv
        | ... etc...

Folder shared on OneDrive
|
└───Project01
|   |
|   └───AggregatedTdrProbe
|   |   | AggregatedTdrProbe_20210201.csv
|   |   
|   └───BulkDensityCleanAndQc
|       | bd-clean-qc_20210101.csv
|
└───Project02
|   |
|   └───MetDataGapFilled
|       | met-data-15min-gap-filled_20210501.csv
|
└───Project03
    |
    └───species_composition
        | start-season-reviewed.csv
        | end-season-reviewed.csv
```