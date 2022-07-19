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


### WP 4.3 - FAIR-DS Demonstrator: NFDI4Health

The overall goal of this demonstrator is to reuse the current achievements of both NFDI (in particular, NFDI4Health) and the MII according to medical data structures, formats, ethical and legal requirements, and secondly, to combine these results with the Gaia-X FAIR Data Space.

This demonstrator study aims to set up and apply an infrastructure to demonstrate cross-platform privacy-compliant analysis of distributed medical data without sharing it. Since the information is person-related and, thus, sensitive, we implement Personal Health Train (PHT), a distributed analytics infrastructure service for analysing health-domain data.

The PHT workflow is analogous to a railway network. An analysis workflow is called a train (code) that sequentially runs from each train station (data source) until the final one is reached. This station-specific process is used to analyse some data at each station. The train is a container encapsulating the algorithms, i.e., the analysis script/program, and previously generated intermediate results, such as the classification model trained by other stations (taking their available data into account). The central station collects the analysis outputs in each train station. The code is independent of programming languages.

#### NFDI4Health Demonstrator Documentation
[Documentation Link](https://docs.google.com/document/d/1YSCK5IhuuMlkwWm-3q05k-NV1BwfDMa5/edit)

#### PHT Implementation 

For further details about the PHT implementation (PADME), please access the link below:

Website: [PADME](https://padme-analytics.de/)

#### Technical Documentation

For further details about the PHT Technical Documentation, please access the link below:

Website: https://docs.padme-analytics.de/

#### Metadata 

[PHT Metadata Schema Specification 1.0 (padme-analytics.de)](https://schema.padme-analytics.de/)

#### PHT Presentation :

[Slides](https://docs.google.com/presentation/d/19WoIMsX5xK7BYCuK4a9PpQPuvj696dFW/edit#slide=id.p1)

#### Main repository :

https://gitlab.com/padme_eu

#### Deployed components on de.NBI :

##### Central components:

[Station Registry](https://stationreg.pht.computational.bio/)

[Central Service](https://center.pht.computational.bio/)

[Harbor](https://harbor.pht.computational.bio/account/sign-in?redirect_url=%2Fharbor%2Fprojects) (Train Registry)

[Keycloak](https://keycloak.pht.computational.bio/auth/)

##### Station components:

[Station Software](https://station.pht.computational.bio/)	

[FHIR Blaze](https://blaze.pht.computational.bio/)

[MinIO Console](https://ui.minio.pht.computational.bio/login)