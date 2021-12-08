# Introduction
## Purpose
This document is a Software Requirement Specification for the Digital Commons project.

## Scope
This document describes software requirements as defined in section 8.4 of ISO/IEC/IEEE 29148:2018(E) standard.

Author: David Salac

Organization: Liverpool City Region Civic Data Cooperative (University of Liverpool)

Version: 0.0.1

## Product overview
Digital Commons is a data management system for public use developed and maintained by the University of Liverpool. The main goal of the project is to provide access to various data sets related to healthcare. Data sources are supposed to be associated with the Liverpool city region (although not exclusively). From the technical perspective, it is a web application that everyone can access and see data sets in a simple, human-readable way, download them and use them under a specific license related to a particular data set.

# References
Operational concept document (OpsCon)

# System requirements
## Functions
### Overall composition
| ID | Requirement |
| --- | --- |
| F10 | The main functional parts of the system shall be data catalogue, blog, and code repository sub-systems. |

### Blog sub-system
| ID | Requirement |
| --- | --- |
| F20 | The blog sub-system shall provide functionality for listing, filtering, searching, and detailed view of articles. |
| F30 | Listing of articles shall list articles matching filtering criteria (if defined) and ordered by sorting criteria. |
| F40 | Listing of articles shall support pagination with various page sizes (default 14, optional 25, and 50). |
| F50 | Filtering criteria shall be by publishing date, date of last update, author(s), tag(s) or any combination. |
| F60 | Sorting criteria shall be by the date of publishing, by author, by estimated read time (all available in ascending and descending order). |
| F70 | The default sorting shall be by the date of publishing from newest to oldest. |
| F80 | The article detail shall present all data described in Logical Database requirements. |
| F90 | The searching logic shall perform a full-text search in title, lead, body, authors, and tags. |

### Data catalogue sub-system
| ID | Requirement |
| --- | --- |
| F100 | The data catalogue sub-system shall provide functionality for listing, filtering, searching, and detailed view of data catalogue entities. |
| F110 | Listing of entities shall provide a list of entities matching filtering criteria (if defined) and ordered by sorting criteria. |
| F120 | Listing of entities shall support pagination with various page sizes (default 14, optional 25, and 50). |
| F130 | Filtering criteria shall be by date of creation, date of last update, author(s), maintainer(s), tag(s) or any combination. |
| F140 | Sorting criteria shall be by the date of creation, by author, by the maintainer (s) (all available in ascending and descending order). |
| F150 | The default sorting shall be by the date of creation from newest to oldest. |
| F160 | The entity detail shall present all data described in Logical Database requirements. |
| F170 | The underpinning 2D data interpretable using data tables shall be stored using Apache Avro format. |
| F180 | The 2D data shall support table preview. |
| F190 | The 2D data shall support chart representation (either portion or trend chart type). |
| F200 | The 2D data shall support choosing column(s) presented in a chart. |
| F210 | The georeferenced data shall be GeoJSON serializable. |
| F220 | The georeferenced data shall have a map representation. |
| F230 | The stored data files shall be downloadable. |
| F240 | The 2D sets shall be serializable to downloadable CSV (and Excel, if possible) files. |
| F250 | The searching logic shall perform a full-text search in name, description, short description, tags, authors, maintainer. |

### Code repository sub-system
| ID | Requirement |
| --- | --- |
| F260 | The code repository shall represent the functionality for listing, filtering, searching, and browsing GIT repositories. |
| F270 | Listing repositories shall list matching filtering criteria (if defined) and be ordered by sorting criteria. |
| F280 | Listing of repositories shall support pagination with various page sizes (default 14, optional 25, and 50). |
| F290 | Filtering criteria shall be by publishing date, date of last update, author(s), tag(s) or any combination. |
| F300 | Sorting criteria shall be by the date of publishing, by author, by estimated read time (all available in ascending and descending order). |
| F310 | The default sorting shall be by name. |
| F320 | The public interface for browsing of GIT repo shall follow the logic of GitHub or GitLab. |
| F330 | The searching logic shall perform a full-text search in name, description, tags, authors. |

### Tags
| ID | Requirement |
| --- | --- |
| F340 | Tags in the system shall be usable for all components (which are blog posts, code repository, data catalogue). |
| F350 | Tags shall be split into system and standard tags. |
| F360 | System tags shall have the opportunity to have a parent tag (so they define hierarchy). |
| F370 | The system shall have a separate page that lists system tags (or the specific branch of the system tags tree). |

### Users
| ID | Requirement |
| --- | --- |
| F380 | The system shall operate with administrators and regular users (aka visitors) as two separate groups. |
| F390 | The system shall use token-based authentication. |

### Searching
| ID | Requirement |
| --- | --- |
| F400 | The system shall support full-text search in all components (blog, data catalogue, code repository). |
| F410 | The searching shall be restricted to tags, authors, blog, code repository, data catalogue or any combination. |
| F420 | The searching shall use a partial match or exact match mode. |
| F430 | The partial match mode shall search for required string occurrence anywhere in all strings. |
| F440 | The exact match mode shall search for a precise match of the required string with every available string. |

### Administrator control panel
| ID | Requirement |
| --- | --- |
| F450 | The access to the admin panel shall be available only to administrators (user-defined as admins). |
| F460 | The admin panel shall provide CRUD operations on blog articles. |
| F470 | The admin panel shall provide CRUD operations on blog tags. |
| F480 | The admin panel shall provide CRUD operations on blog code repositories. |
| F490 | The admin panel shall provide CRUD operations on the blog data catalogue. |
| F500 | The admin panel shall provide CRUD operations on user account management. |
| F510 | The admin panel shall provide CRUD operations on static pages. |

### Static pages
| ID | Requirement |
| --- | --- |
| F520 | The system front-end shall display menus and sub-menus based on the Static Page database object (display name of item and position). |
| F530 | The system shall interpret tags as keywords (for meta tags). |
| F540 | The system shall interpret the body of a standard system page as the content of a concrete website. |
| F550 | The system static page body shall represent a specific page's unique component defined in the design document. |

## Performance requirements
| ID | Requirement |
| --- | --- |
| P10 | The latency in communication between internal back-end components shall not exceed 0.2 seconds (at probability quantile 0.99). |
| P20 | The latency in communication between front-end clients located in UK and back-end services shall not exceed 1 second (at probability quantile 0.6). |

## Usability requirements
| ID | Requirement |
| --- | --- |
| U10 | The system front-end shall be optimized for mobile usability following ISO 9241 and ISO 25062 standards. |
| U20 | The system front-end shall meet legal requirements for cookie permissions, privacy statement, and accessibility statement. |

### Accessibility requirements
| ID | Requirement |
| --- | --- |
| U30 | The system front-end shall be optimised for accessibility following the international WCAG 2.1 AA accessibility standard. |

## Interface requirements
| ID | Requirement |
| --- | --- |
| I10 | System back-end shall implement a GraphQL interface. |
| I20 | Front-end (both admin panel and public interface) shall use only GraphQL interface of back-end and external interfaces (if required). |

## Logical database requirements
| ID | Requirement |
| --- | --- |
| D10 | Blog article shall be composed of authors (type Person); tags; links to related entities in blog, code repository and data catalogue; publication date; last modification date; name; lead; body; estimated time to read; appended files (attachments); sources; license. |
| D20 | Tags shall be composed of name; text identifier; description; parent tag; system tag flag. |
| D30 | Data catalogue shall be composed of Data Source(s); name; description; short description; date of creation; date of the last update; tags; authors (type Person); maintainers (type Person); license info; related entities in blog or code repository; parent data catalogue entity; mode (dependent/independent); additional info. |
| D40 | The Data Source shall contain a reference to the file; 2D data interpretation info; georeferenced data interpretation info; metadata info if applicable (extension; icon; downloadable flag); external reference to data. |
| D50 | The 2D data interpretation info shall contain description and name of columns; plottable flag (if true, can draw a chart on column data); preferred chart type for column (portion or trend); data definition (using Avro); default chart configuration. |
| D60 | The georeferenced data interpretation info shall contain geometry definition: point, set of points, polygon, or multiple polygons. |
| D70 | The code repository sub-system shall contain the name of a repository, description, plain-language explanation, tags, authors, and maintainers (type Person), license, date of creation, date of the last update, and link to git source. |
| D80 | The Person type shall be composed of name, type (organization, individual), external link, description, icon/logo, joined date. |
| D90 | The Static Page shall be composed of name, description, body, tags, menu position, menu name, menu ID, system page flag, parent page. |

### Database table overview
The following represents the overview of database table content. This is not the ERA model.

[![Database overview](https://github.com/civicdatacoop/digital-commons/wiki/files/db_schema.png)](https://github.com/civicdatacoop/digital-commons/wiki/files/db_schema.png)

## Design constraints
| ID | Requirement |
| --- | --- |
| C10 | The system shall operate with user data under constraints defined by GDPR. |
| C20 | The system's front-end shall be developed using the Vue.JS framework. |
| C30 | The system's back-end shall be developed using the Django framework with extension for GraphQL and PostgreSQL database engine. |
| C40 | The system back-end shall be deployed on Amazon Web Services. |

## Software system attributes
| ID | Requirement |
| --- | --- |
| A10 | The system shall be available 99.5 per cent of the time. |
| A20 | The system back-end shall be available only through encrypted SSL protocol. |
| A30 | The system shall log every log-in attempt. |

## Supporting information
| ID | Requirement |
| --- | --- |
| S10 | The system shall be a standard web application with a strictly separated back-end and front-end. |
| S20 | The system is composed of a public front-end interface, administrator control panel, and RESTful back-end service on a high level. |
| S30 | Data catalogue mode describes whether the entity should act as an independent page or just a dependent entity on other data catalogue entities. This impacts the listing of data catalogue entities (only independent entities are listed). |
| S40 | Data catalogue entities can be composed of multiple dependent catalogue entities or just themselves (stand-alone). |

# Appendices
## Acronyms and abbreviations
**CRUD:** Create, Read, Update, Delete
