# Open Science Data Catalogue - User Manual 
## Introduction
This document describes and explains the functionality of the web-based interface that contributes to ESA EO Open Science framework: **Open Science Data Catalogue**. Proposed catalog is a publicly available platform that stores geoscience products, datasets and resources developed in the frame of scientific research projects funded by ESA EO (Earth Observation). Products vary in geographical and temporal extent, production methodology, validation, and quality.

![OSC-main](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/9f3ae080-47fd-494b-bceb-ba9db48f0799)

The majority of pages on _https://opensciencedata.esa.int_ only hold metadata for each Product and Project. The actual data and its documentation are maintained and accessible by the data providers, outside of esa.int, for the majority of cases. This catalogue provides the metadata and links to the data as it exists in those many other locations.

Open Science Data Catalogue is free to use by any user with an access to Internet. Contributing to catalogue (ingesting new products or updating existing) is reserved to authorized users only (project PIs, data owners).

**What are the capabilities of the Open Science Data Catalogue?**

Open Science Catalog is not only a project's metadata browser. It brings new functionalities and makes them available to scientific community of users, such as:

- Discovery and access for geospatial products + documentation (or/and code)

- Unified metadata across heterogeneous sources
- Common dictionary
- Open to community curation & contribution
- Synoptic view for EO gap analysis

This User Guide is meant to provide explanation of the catalogue's functionalities from starting the catalog, explaining registration and login process through searching for information in the catalogue to data ingestion and user's contribution.

### **Contents**

* [**Introduction**](#_Toc152599506)

* [**Welcome to the Open Science Data Catalogue!**](#_Toc152599507)

* [**Glossary**](#_Toc152599508)

* [**User registration & login**](#_Toc152599509)

* [**Browsing through page content** ](#_Toc152599510)

* [**Discovering Catalog content** ](#_Toc152599511)

* [**Metrics** ](#_Toc152599512)

* [**Statistics** ](#_Toc152599513)

* [**Search** ](#_Toc152599514)

* [**Contribution** ](#_Toc152599515)

* [**Who can contribute?** ](#_Toc152599516)

* [**System requirements** ](#_Toc152599517)

* [**How to ingest new data into catalog?** ](#_Toc152599518)

* [**Which information is needed before I start importing new data?** ](#_Toc152599519)

* [**Add metadata of a single product (item) to the catalogue** ](#_Toc152599520)

* [**Ingest metadata of assets with STAC Catalog** ](#_Toc152599521)

* [**Add multiple or single product(s) stored in external server (open-access storage) with STAC Catalogue** ](#_Toc152599522)

* [**Add multiple or single product(s) originally stored in local repository with STAC Catalogue** ](#_Toc152599523)

* [**Add multiple assets at once with GitHub** ](#_Toc152599524)

## **Welcome to the Open Science Data Catalogue!**

Open Science Catalog is a web-based application that can be accessed from any Internet browser, by navigating to the website: [https://opensciencedata.esa.int/](https://opensciencedata.esa.int/).

Once inside, you should see the welcome page consisting of the content section, with a short introduction to the catalogue and its functionalities. Discover Projects and Products by browsing through 6 specific thematic research domains!

From the landing page you can also check Search, Catalog, Metrics and API capabilities of the portal!

![OSC-main-page](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/a97e40c1-0f69-4204-9aef-95030c5a8455)

## **Glossary**

Adhering by design to the "FAIR" (findable, accessible, interoperable, reproducible/reusable) principles, the Open Science Data Catalogue aims to support better knowledge discovery and innovation. It facilitates data and knowledge integration and reuse by the scientific community. With common dictionary and unified metadata across heterogeneous sources, products discovery is facilitated. Published Products are associated to Project and additional information is provided by tags. Themes and variables are used as tag to facilitate products discovery. Earth Observation Satellite Missions used to generate the product is provided by EO-Mission description in Product's metadata.

**THEMES**: one of the Earth Science topics linked to the grand science challenges set in the ESA strategy.

**PROJECT**: scientific research projects funded by ESA EO​

**PRODUCT**: a geoscience product representing the measured or inferred/estimated values of one or more variables over a given time range and spatial area. Products can be distinguished by geographical and temporal extent, production methodology, validation, quality and EO Mission/sensor used to produce them.​

**VARIABLES**: geoscience, climate and environmental variable. Variables are represented in the hierarchical set of Earth Science variables based on GCMD Keywords convention.

**KEYWORDS**:  Keywords are used to facilitate products discovery. Based on hierarchical relationships adopted from NASA GCMD keywords database, keywords usually refer to broader term regarding the variable and are assigned to a given product.

**EO MISSION**: Earth Observation Satellite Missions used to generate the product.

![OSC-structure](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/8d4d4390-ec7c-40bb-9605-a02e7f33decb)


## **User registration & login**
Open Science Data Catalogue is a freely available portal. The website can be accessed without registration, giving users the possibility to search through catalogue and explore data coming from different projects. However, some functionalities such as: adding new items or suggesting changes and processing capabilities (to be added in the future release) are restricted to **registered users only** (data owners or/and project's investigators).

Click on the button 
![login-button](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/75fef94d-9799-43c4-820a-2ab26e5d2cd1) to connect to your account in the catalog. **Provide your username and password** to the OSC Catalog and confirm with **LOGIN**:

![login-page](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/3cb576fd-dfab-46d0-8bad-6b5f8826f8d6)


Once logged in, user should see information such name and surname (as provided in the registration) displayed at the bottom of the left-side panel in the main page.

To create a new account in OSC catalog, click on _ **"Register"**_ option and provide all required details and confirm with _ **"Register"** _:

![register-osc](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/86fa199e-8855-440b-9980-d0f4f17140e3)


Once registered, proceed to **Login** page and provide your credentials to sign into your account.


