# Overview

Metadata is the heart of Midden and the tool to create the metadata is the Editor. 

> **_NOTE:_** The Editor can be accessed through the browser by going to: {your midden address}/editor. For example, if you deployed using Github Pages using your Organization called "TheRads" then the address will be: `https://therads.github.io/Midden/editor`.

... incomplete ...

# Metadata fields

## Basic

This sections contains essential information pertaining to the described dataset. Metadata is considered adequate if these fields are completed.

### Zone

The [data zone](https://github.com/CafIncubator/Midden/wiki/Best-practices-in-data-management#data-zones) that the dataset belongs to.

> **_NOTE:_** Items in the dropdown menu are populated by the `zones` array in the `app-config.json` file

### Name

The name of the [dataset](https://github.com/CafIncubator/Midden/wiki/Best-practices-in-data-management#datasets).

> **_NOTE:_** The "Name" here also determines the name of the .midden file that is created by the Editor. For example, a "Name" value of "MyDataset_v1" would result in a file called "MyDataset_v1.midden".

### Project

The name of the [project](https://github.com/CafIncubator/Midden/wiki/Best-practices-in-data-management#projects) that the dataset belongs to.

### Description

A description of the dataset. Can be short, but should include enough information for a data user to understand the basic origin and purpose of the data. 

> **_BEST PRACTICE:_** If the metadata is updated, a timestamp and description of the update should be included here. For example: "2021-03-03: Added variable definitions"

### Contacts

Contact information for contributors to the dataset. Because Midden protects the data itself by not providing download links, the contact information here is important for potential data-users to start a conversation about access.

#### Name

The name of the contact person.

#### Email

The email address of the contact person.

#### Role

The role of the contact person.

> **_NOTE:_** Items in the dropdown menu are populated by the `roles` array in the `app-config.json` file. The default values for roles are from the ISO 19115 metadata standard as described here <https://wiki.esipfed.org/ISO_19115-3_Codelists#CI_RoleCode>
  
### Tags

Tags (i.e. "labels", "hashtags") are used to make the dataset more discoverable. The "Catalog" supports browsing datasets by tags so users can find similar datasets that have the same tag.

It is recommended that a dataset should contain at least a few tags. The value of the tags should be as consistent as possible.

> **_NOTE:_** Items in the dropdown menu are populated by the `tags` array in the `app-config.json` file. The default values for tags are from the ISO 19115 metadata standards and the EPA metadata standards.

> **_BEST PRACTICE:_** Consistency in tag names is important for data discovery. It is recommended that organizations have custom tags with an `[Org]` prefix defined in the `app-config.json` file, where "Org" can be any short term that represents the organization.

## Variables

### Name

### Description

### Units

### Methods

### Quality Controls

### Processing

### Tags

### Height

## Coverage

### Spatial Repeats

### Spatial Extent

### Temporal Resolution

### Temporal Extent

## Structure

### File Format

### File Path Template

### File Path Description

### Dataset Structure

## Processing

### Methods

### Derived Works

# Previewing your changes

# Saving your metadata

# Loading metadata
