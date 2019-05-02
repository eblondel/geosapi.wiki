This page aims to provide a transparent history of changes operated on ``geosapi``.
The changes are accessible:
* by main milestone of development (currently Milestone 0.3)
* by package version: Versions of ``geosapi`` follow the following format: **<major_version>.<minor_version>-<revision_number>** For example: 0.3-1 is the 1st revision of ``0.3``. For each package version, a tag will indicate if the package has been submitted on CRAN or not.
* by type of issues: **Corrections**, **Enhancements**, **New features**

# **[geosapi 0.5](https://github.com/eblondel/geosapi/issues?milestone=5)** - ONGOING

## **_0.5_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-unpublished-yellow.svg)](https://cran.r-project.org/package=geosapi)

**Corrections**

_Nothing_

**Enhancements**

_Nothing_

**New Features**

_Nothing_

# **[geosapi 0.4](https://github.com/eblondel/geosapi/issues?milestone=4)**

## **_0.4_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=geosapi)

**Corrections**

* [#32](https://github.com/eblondel/geosapi/issues/32) datastore decoding breaks with empty description
* [#33](https://github.com/eblondel/geosapi/issues/33) uploadShapefile returns Internal Server error linked to mimeType
* [#45](https://github.com/eblondel/geosapi/issues/45) Disable OGC service doesn't work for worskpace settings

**Enhancements**

* [#23](https://github.com/eblondel/geosapi/issues/23) Add integration tests for GSShapefileDirectoryDataStore

**New Features**

* [#35](https://github.com/eblondel/geosapi/issues/35) Support CRUD operations for workspace settings
* [#36](https://github.com/eblondel/geosapi/issues/36) Support CRUD operations for OGC service (WMS/WFS/WCS) settings


# **[geosapi 0.3](https://github.com/eblondel/geosapi/issues?milestone=3)**

## **_0.3_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=geosapi)

**Corrections**

* [#30](https://github.com/eblondel/geosapi/issues/30) unpublishLayer bug in if conditions

**Enhancements**

_No enhancements_

**New Features**

* [#19](https://github.com/eblondel/geosapi/issues/19) Add support for GS Postgis dataStore
* [#25](https://github.com/eblondel/geosapi/issues/25) Add support for GS Oracle NG datastore
* [#27](https://github.com/eblondel/geosapi/issues/27) Add FeatureType support for CQL Filter

# **[geosapi 0.2](https://github.com/eblondel/geosapi/issues?milestone=2)**

## **_0.2_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=geosapi)

**Corrections**

_No corrections_

**Enhancements**

* [#20](https://github.com/eblondel/geosapi/issues/20) Allow inheritance of specific datastore classes

**New Features**

* [#17](https://github.com/eblondel/geosapi/issues/17) GSFeatureType - encoding/decoding of metadata VirtualTable
* [#22](https://github.com/eblondel/geosapi/issues/22) Add support for GS Directory of shapefiles dataStore
* [#23](https://github.com/eblondel/geosapi/issues/23) Add support for LayerGroup


# **[geosapi 0.1](https://github.com/eblondel/geosapi/issues?milestone=1)**

## **_0.1_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=geosapi)

* [#1](https://github.com/eblondel/geosapi/issues/1) Support of GS workspace - encoding/decoding & CRUD operations
* [#2](https://github.com/eblondel/geosapi/issues/2) Support of GS namespace - encoding/decoding & CRUD operations
* [#3](https://github.com/eblondel/geosapi/issues/3) Support of GS namespace - encoding/decoding & CRUD operations
* [#4](https://github.com/eblondel/geosapi/issues/4) Support of GS ShapeFile datastore - encoding/decoding
* [#5](https://github.com/eblondel/geosapi/issues/5) Support of GS Resource - encoding/decoding & CRUD operations
* [#6](https://github.com/eblondel/geosapi/issues/6) Support of GS FeatureType - encoding/decoding
* [#7](https://github.com/eblondel/geosapi/issues/7) Support of GS Layer - encoding/decoding & CRUD operations
* [#8](https://github.com/eblondel/geosapi/issues/8) Support of GS utils methods to perform http requests (GET, PUT, POST, DELETE)
* [#9](https://github.com/eblondel/geosapi/issues/9) Support GS Manager class (main entrypoint for users)
* [#10](https://github.com/eblondel/geosapi/issues/10) Provide a single generic GS XML Resource encoder
* [#11](https://github.com/eblondel/geosapi/issues/11) Support of GS Version
* [#12](https://github.com/eblondel/geosapi/issues/12) Support of catalog reload operation
* [#13](https://github.com/eblondel/geosapi/issues/12) CRUD operations for styles + getSLDBody method
* [#18](https://github.com/eblondel/geosapi/issues/18) Set Travis CI docker geoserver instance for integration tests
