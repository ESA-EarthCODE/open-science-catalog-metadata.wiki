# This page is DEPRECATED

# Open Science Catalog
# Release Notes - v1.0.0

**Table of Contents**

* [Software Versions](#_si9mso1y11ff)
* [Charts](#_2puu43sf70b2)
* [Software / Image](#_nft4d0s44h0f)
* [Installation Steps](#_4g5jdtc6qd0g)
* [Reverting to a previous version](#_hgb3i44ryc2x)

### Release Notes

This document shall
- Define what components are in each release and perhaps a description of the major changes.
- The installation steps for a release

## Software Versions

### Charts

| **Chart** | **Version** |
| --- | --- |
| eox/vs | 2.3.4 |
| eoepca/rm-resource-catalogue | 1.3.1 |
| eoepca/um-login-service | 1.2.0 |
| eoepca/pdp-engine | 1.1.4 |
| eoepca/user-profile | 1.1.4 |

### Software / Image

| **Repository** | **Version** |
| --- | --- |
| https://github.com/EOEPCA/open-science-catalog-builder | v0.0.3 |
| https://github.com/EOEPCA/open-science-catalog-frontend | v2.0.11 |
| https://github.com/EOEPCA/open-science-catalog-backend | 0.0.15 |
| https://github.com/EOEPCA/rm-data-access-core | 1.3-dev7 |
| https://github.com/EOEPCA/rm-harvester | 1.3-dev2 |
| https://gitlab.eox.at/vs/scheduler | release-2.0.2 |
| geopython/pycsw | eoepca-1.3.1 |
| postgis/postgis | 12-3.1 |
| bitnami/redis | 6.0.8-debian-10-r0 |

## Installation Steps

- Update versions in the kubernetes configuration files in the [https://github.com/EOEPCA/open-science-catalog-deploy](https://github.com/EOEPCA/open-science-catalog-deploy) repository
- Clear the Resource Catalog database
- Trigger a manual harvest or wait for the first harvest to happen automatically

## Reverting to a previous version

- Revert versions in the kubernetes configuration files in the [https://github.com/EOEPCA/open-science-catalog-deploy](https://github.com/EOEPCA/open-science-catalog-deploy) repository
- Clear the Resource Catalog database
- Trigger a manual harvest or wait for the first harvest to happen automatically