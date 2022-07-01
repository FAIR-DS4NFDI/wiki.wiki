### Welcome to the wiki of work package 3 and 4!

## WP 4 - FAIR Data Space Demonstrators

### WP 4.1 - FAIR-DS Demonstrator: NFDI4Biodiversity

This demonstrator is part of the Research Data Commons (RDC) architecture. 
An important goal in the development of the RDC is to provide a cloud-based technical infrastructure, which allows users to collaborate in data exploration tasks. Data handled in the demonstrator is vector and raster data, originating from the NFDI4Biodiversity use cases. Example data sets from the NFDI4Biodiversity data domain include animal observations as well as satellite images.

The main software component of this demonstrator is Geo Engine, a cloud-based research environment for spatio-temporal data processing. 
Geo Engine supports interactive data analyses for geodata, such as vector and raster data. In particular, Geo Engine offers a variety of data connectors and functionality that allows data scientists to focus on the actual data analyses rather than data preparation. 

In the FAIR-DS context, Geo Engine adds new data connectors and cloud features to demonstrate important aspects of FAIR-DS. Among other things, this includes novel use cases combining data from a variety of sources as well as authentication according to GAIA-X specifications. Below, we listed the three main repositories of Geo Engine that are used in this project.

#### Geo Engine

The core of the Geo Engine is written in Rust. It includes a variety of data sources and data processing operators. For FAIR-DS, a data connector to the CORE-Storage of the RDC was developed.

Repository Link: [https://github.com/geo-engine/geoengine](https://github.com/geo-engine/geoengine)

#### Geo Engine - User Interface

The main point for interaction with the demonstrator is a web user interface. It can display a variety of geodata and allows users to create analyses through exploratory workflows on an interactive map.

Repository Link: [https://github.com/geo-engine/geoengine-ui](https://github.com/geo-engine/geoengine-ui)

#### Geo Engine - Python Library

As an additional way of interacting with the Geo Engine, the demonstrator can be accessed through a Python library.

Repository Link: [https://github.com/geo-engine/geoengine-python](https://github.com/geo-engine/geoengine-python)