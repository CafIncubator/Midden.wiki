## Overview

Midden.Cli is a cross-platform command-line utility that runs on Windows, Mac, and Linux. The primary function of the tool is to aggregate all of the .midden files from various data stores and generate a catalog.json file that is used to populate the web tools (Catalog and Insights pages).

## Downloading

The tool can be downloaded from Github [here](https://github.com/CafIncubator/Midden/tree/main/Caf.Midden.Cli/Publish). It can also be built by cloning this repository and running BUILD.bat in the Caf.Midden.Cli folder. 

Generating an executable for a platform that is not currently supported can be done by editing the BUILD.bat file as well. See the documentation on [dotnet publish](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-publish) for more details.

## Setup

Midden.Cli does not need to be installed. It runs as a standalone executable. Simply place the `MiddenCli` file in a location that it can be executed.

## Basic interaction

The simplest way to run `MiddenCli` is through a terminal such as Windows CMD, Windows Terminal, MacOS/Linux bash, etc. The tool works by calling the executable and specifying a command and associated options.

For example, the following shows the executable being called using Powershell with a default command (none) and the help option:

```sh
> .\MiddenCli.exe -h
```

## Configuration

Midden.Cli requires a configuration.json file at the same directory level as the `MiddenCli` executable for many of its functions. To generate this file run the `setup` command:

```sh
> .\MiddenCli setup
```

This will generate a `configuration.json` file at the same level as the executable.

Currently the `configuration.json` file needs to be edited manually. 

In order to aggregate .midden files (the metadata about your datasets), the `DataStores` field needs to be populated with one or more `DataStore` JSON objects. A `DataStore` object has the following required attributes:

- `Name`: The name that you wish to refer to your data store. This will show up in the dataset "Path" field in the Catalog
- `Type`: This is the type of the data store. The following are supported:
  - `LocalFileSystem`: A file system local to `MiddenCli`
  - `GoogleWorkspaceSharedDrive`: Shared drives on Google Workspaces.

    > **_NOTE:_** For free Drive support (or any other cloud storage such as Dropbox or OneDrive), use the appropriate syncing software to create a local drive then specify a `LocalFileSystem`.

  - `AzureDataLakeGen2`: Azure Data Lake Gen2
  - `AzureFileShares`: Azure File Shares

## Commands

### collate

```sh
> .\MiddenCli.exe collate -h
collate:
  Create a Midden catalog file from one or more data stores.

Usage:
  MiddenCli collate [options]

Options:
  -d, --datastores <datastores>    List of names of data stores to crawl
  -s, --silent                     Runs in silent mode without user prompt.
  -o, --outdir <outdir>            Directory to write the catalog.json file.
  -?, -h, --help                   Show help and usage information
```

The following is an example of a `configuration.json` file that shows the required fields for each `DataStore`

```yaml
{
  "DataStores": [
    {
      "Name": "Scratch",
      "Type": "GoogleWorkspaceSharedDrive",
      "ClientId": "{clientId}",
      "ClientSecret": "{clientSecret}",
      "ApplicationName": "{appName}"
    },
    {
      "Name": "RawData",
      "Type": "AzureDataLakeGen2",
      "TenantId": "{tenantId}",
      "AccountName": "{StorageAccountName}",
      "ClientId": "{clientId}",
      "ClientSecret": "{clientSecret}",
      "AzureFileSystemName": "{containerName}"
    },
    {
      "Name": "LocalPath",
      "Type": "LocalFileSystem",
      "Path": "C:\\Path\\To\\Projects"
    },
    {
      "Name": "FileShare",
      "Type": "AzureFileShares",
      "Uri": "https://{account-name}.file.core.windows.net/{file-share-name}",
      "Path": "",
      "SharedAccessSignature": "{sas with read and list permission}"
    }
  ]
}
```

#### Configure local or mounted directory

Specify `Path` to the top-most directory that contains your projects and datasets. Escape the backslashes.

#### Configure Google Shared Drive

> **_NOTE:_** This is a stub.

Follow this: [.NET quickstart](https://developers.google.com/drive/api/v3/quickstart/dotnet)

#### Configure Azure Data Lake Gen2

> **_NOTE:_** This is a stub.

Follow this: [Acquire a token from Azure AD for authorizing requests from a client application](https://docs.microsoft.com/en-us/azure/storage/common/storage-auth-aad-app?tabs=dotnet)

#### Configure Azure File Shares

> **_NOTE:_** This is a stub.

Get a SAS token with read/list permission to your File Share, specify (optional) Path to your top-level directory associated with your data store (no forward slash; "raw" not "/raw").

### setup

```sh
❯ .\MiddenCli.exe setup -h
setup:
  Creates a blank 'configuration.json' file

Usage:
  MiddenCli setup [options]

Options:
  -?, -h, --help    Show help and usage information
```

### {more actions to come; exporting catalog.json to other formats, maybe downloading files, etc.}