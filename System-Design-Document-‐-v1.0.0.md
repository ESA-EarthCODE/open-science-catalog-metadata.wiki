# Introduction 
The Open Science Catalogue is one of the elements contributing to an Open Science framework and infrastructure, with the scope to enhance the discoverability and use of products, data and knowledge resulting from Scientific Earth Observation exploitation studies.

The Open Science Catalogue has the capability to hold product metadata for assets that are stored externally or internally if required. Open Science Catalogue is also developing the capability to discover processes that can be deployed to and executed on remote EOEPCA platforms, using assets discovered by Open Science Catalogue. 

Adhering by design to the “FAIR” (findable, accessible, interoperable, reproducible/reusable) principles, the Open Science Catalogue aims to support better knowledge discovery and innovation, and facilitate data and knowledge integration and reuse by the scientific community. 

The document describes the design for the Open Science Catalogue which is driven by 
* The requirements outlined in OSCATALOGUE_v2.doc provided by ESA
* The user stories derived from OSCATALOGUE_v2.doc and also those user stories added following Scrum sprint reviews.

The design is based upon the principles and framework provided by EOEPCA. The Open Science Catlogue will where possible 
* Re-use EOEPCA
* Support the evolution of new EOEPCA user stories

# High Level Design

![image7](https://github.com/EOEPCA/open-science-catalog-metadata/assets/1109799/d59b8e36-46a4-4c34-b0bf-8551c60ca913)

We will base the Open Science Catalogue on the above design.

The Open Science Catalogue architecture is based around the core EOEPCA design concepts above and the re-use core of EOEPCA components as described later.

# Detailed Design

## System Components

![image8](https://github.com/EOEPCA/open-science-catalog-metadata/assets/1109799/f7091cd4-0185-41d2-b55b-3db40beeb941)

The Open Science Catalog is a deployment of several EOEPCA components, in combination with additional supplementary components. The re-used components from EOEPCA are as follows:
Resource Management:
* Resource Catalogue
  * Harvester
  * Registrar
* User Management:
  * Login-Service
  * Policy Decision Point
  * User Profile

The following diagram depicts the sub-systems with their respective components:

![image3](https://github.com/EOEPCA/open-science-catalog-metadata/assets/1109799/74421a2a-a4e2-43e6-8b26-d7f4c0362899)

All components re-used from EOEPCA will be used as-is, but will be configured to fit into the requirements set by the Open Science Catalog.

The following figure describes how the components are connected to each other and in what manner they interact with each other:

![image6](https://github.com/EOEPCA/open-science-catalog-metadata/assets/1109799/ed25b01b-bebe-4d4b-9228-dc1e0125ddb9)

The components will be described in detail in the following section.

### Metadata Repository
#### Intro
The metadata repository is a git repository that stores the metadata contents of the Open Science Catalog and keeps a history of all the content changes that have been applied to it.
#### Design 
The metadata repository is hosted as a repository on the GitHub platform. All themes, variables, projects and products and their associated metadata are hosted in a directory structure.
Each change must be handled via a [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests). This pull request allows for reviewers to see the changes to be applied in advance and to provide reviews as comments. If appropriate, the changes can be merged with the main branch of the repository.

When a Pull Request is merged, the continuous integration pipeline is run, which triggers the building of a STAC catalog representing the Open Science Catalog on the Static Catalog component.
#### Interfaces Provided
Git and [GitHub API](https://docs.github.com/en/rest)

### Static Catalog
#### Intro
The Static Catalog hosts the directory and file structure making up the STAC catalog. 
#### Design 
Please refer to the Readme at https://github.com/EOEPCA/open-science-catalog-frontend
#### Interfaces Consumed
* Open Science Catalog (“static catalog”)
* Resource Catalogue (used as “dynamic catalog”)
* User Management

### Client Web Portal / Frontend
#### Intro
This is the main frontend for users to use to browse the contents of the Open Science Catalogue.
#### Design 
Please refer to the Readme at https://github.com/EOEPCA/open-science-catalog-frontend 
#### Interfaces Consumed
* Open Science Catalog (“static catalog”)
* Resource Catalogue (used as “dynamic catalog”)
* User Management

### Resource Catalogue
#### Intro
[pycsw](https://docs.pycsw.org/en/latest/introduction.html ) is an OARec and OGC CSW server implementation written in Python. The pycsw project is certified OGC Compliant and OGC Reference Implementation for both CSW 2.0.2 and CSW 3.0.0. It is also an early implementation of OGC API - Records - Part 1: Core and STAC API.  

pycsw is the Resource Catalogue building block of EOEPCA.

#### Design 
Open Science Catalogue re-uses the EOEPCA Resource Catalogue. The design of the component can be found in the following document: https://eoepca.github.io/rm-resource-catalogue/SDD/ 
#### Interfaces Provided
Open Science Catalogue re-uses the EOEPCA Resource Catalogue.The interfaces of the component can be found in the following document: https://eoepca.github.io/rm-resource-catalogue/ICD/
#### Interfaces Consumed
The Resource Catalogue component provides the following external interfaces as listed from the upstream pycsw project documentation:
* https://docs.pycsw.org/en/latest/introduction.html#standards-support 
* https://docs.pycsw.org/en/latest/index.html 



### Scheduler
#### Intro
The task of the scheduler is to regularly send signals to the harvester to start the harvesting process. The configured interval can be specified in the configuration.
#### Design 
The scheduler is a re-used component of the [`View Server`](https://vs.pages.eox.at/vs/developer/readme.html) software suite, and meant to function as an autonomous component.
#### Interfaces Provided
The scheduler does not provide any outbound interfaces.
#### Interfaces Consumed 
The scheduler uses a configured Redis queue to send the harvesting signals to.

