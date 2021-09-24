## Overview

Midden.Cli is a cross-platform command-line utility that runs on Windows, Mac, and Linux. The primary function of the tool is to aggregate all of the .midden files from various data stores and generate a catalog.json file that is used to populate the web tools (Catalog and Insights pages).

## Downloading/installation

The tool can be downloaded from Github [here](https://github.com/CafIncubator/Midden/tree/main/Caf.Midden.Cli/Publish). It can also be built by cloning this repository and running BUILD.bat in the Caf.Midden.Cli folder. 

Generating an executable for a platform that is not currently supported can be done by editing the BUILD.bat file as well. See the documentation on [dotnet publish](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-publish) for more details.


## Configuration

... Overview of data stores, supported data stores

## Actions

### collate

#### Configure local or mounted directory

#### Configure Google Shared Drive

#### Configure Azure Data Lake Gen2

### {more actions to come; exporting catalog.json to other formats, maybe downloading files, etc.}