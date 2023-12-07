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

## **Browsing through page content**

The OSC frontend is the main user interface component that allows scientists and other parties to interact with the system and consume the contents. It allows users to search for scientific products, as well as to contribute to the contents of the catalogue by ingesting new products in the catalogue or submitting requests for updates of already existing content (to be developed in the future releases).

The OSC Catalog page is based upon the Open Source application STAC Browser (STAC Browser, 2023) which allows users to discover the available contents of the metadata repository, kept as a static STAC Catalogue. It is a collection of inter-linked JSON files (Collections and Items) and supplementary metadata. Catalogue allows for discovery of following elements:

- Themes
- Variables
- EO-Missions
- Projects
- Products
- Processes

Exploration begins from the landing page where user can select one of six themes that group products by the specific research domain:

![themes](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/070f3e88-f2a4-4956-bfc7-00e2a660cbb2)

Description of selected scientific domain is provided together with link to reference given description. 
Each theme lists number of objects associated to that theme via osc:themes field in the STAC Catalogue or STAC Collection. Making products discoverable by specific domain name. 

![cryosphere-theme](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/b1e33838-484d-45c2-bdc0-52c5785c7eef)

From this page user can View the Item _(Theme)_ in open-access GitHub repository and suggest changes to the content.

Or proceed with Product’s further exploration display the full description and metadata of given product and access data. 
![product-page-1](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/2c89b757-2da8-41ef-9422-0456d583c97c)

## **Discovering Catalog content**

The contents of the Open Science Data Catalogue metadata repository are kept as a static STAC Catalogue, a collection of inter-linked JSON files (Items and Collection) with supplementary metadata. The Catalogue host following elements (described in Glossary):

- Themes
- Variables
- EO-Missions
- Projects
- Products
- Processes

Each element lists number of objects of selected type, which are in turn represented as a STAC Catalogue or STAC Collection. These objects use the OSC STAC extension to reference elements of other groups they are associated with. e.g a Product has an "osc:variables" field, that lists the measurement variables this product is comprised of. More information on how the items are linked in **Contribution** section).

![STACBrowser-OSC](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/257daa0c-a567-4ed2-a8bc-3fb594079b2c)

**Overview** button on the top of the page provides possibility to navigate between folders in current Open Science Data Catalogue structure. It also gives access to a list of STAC Static Catalogs and STAC APIs available under STAC Index.

STAC Browser allows to filter existing catalogs by their title, order them by name and display as tiles or list. As a minimum requirement for each STAC catalog, the date of the latest update is provided in metadata field.

![EO-missions-page](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/4b49bdee-61e3-4481-96a3-6416be261761)

Each element in the catalog has associated description, link and product(s) related to that element. In this example we can see 51 products associated with Aqua (EOS/PM-1) EO-Mission.

![Aqua-eomission](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/ba016cfd-ff4e-4684-b159-37cbd7165b89)

For the time being more than 270 products have been imported and made available to discover by scientific community. 

![products-stac](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/0b3e31c8-ce9d-4f8b-99d6-3061628be47d)

The Browser lists all products gathered in the Open Science Data Catalogue, with temporal extent (start and end date of the product) provided next to the product title (in grey box). Filtering by product name is also possible. 
Clicking the product will provide the main information about each item ingested to the catalog. An example page of the selected product published in Open Science Data Catalogue is provided here: 
![product-page-2](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/4753f91b-b646-4255-a948-d2cce0b9adf0)


In the Product page: general description, metadata, access to the resource (URL link), website – URL to documentation of the product and product extent are provided.

![metadata-product](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/1e8c597d-031f-4763-8a11-382f8b587c22)Full metadata description of the selected product is provided here. Here the contents of the metadata description from .json file are displayed, and related STAC objects are linked to corresponding files i.e. Project, EO Mission, Variable, Theme etc.

Source metadata is used to provide Access to **external** (source) data repository – from data provider or project PI and Documentation, which gives a link to description of the dataset, scientific publications etc.

Additionally search keywords are added to allow product retrieval.

In some cases when the data is publicly available and can be downloaded, the access to single tiles or granules of products are being provided to broader community. Another embedded STAC Catalog is created then to host the spatial data itself. By selecting the catalog you can browse through single items and download one image out of vast collection of files directly from the portal.

![products-assets](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/b229ad19-9868-4f94-a011-1381db43661a)

Select single item from a daily collection of products. Under Assets expand more information about dataset and click Open to download single tile to your local storage.

![metadata-assets](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/8cbd1bf2-1afa-4b99-80a7-13513157e7d1)

Up botton allows to return to the previous element in the hierarchy. Depending on the metadata wirtten in the single file (for example: tif or nc file) additional metadata like projection or image dimensions are provided.

Here additionally an example of Project page is displayed. Catalogs on the right panel represent products collections associated with the given project and discoverable from Project page.

![project-page](https://github.com/EOEPCA/open-science-catalog-metadata/assets/120453810/ae9b723b-383a-434b-941a-9b700eaceace)

Additionally in Project metadata, link to EO4Society page and dedicated project page built by consortium members is provided, as well as list of consortium members and technical officer assigned to the project at ESA.