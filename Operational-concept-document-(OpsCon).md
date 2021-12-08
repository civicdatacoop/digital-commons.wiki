# Operational concept document (OpsCon)

## Scope
### General
This document follows the ISO/IEC/IEEE 29148:2018(E) standard for Operational concept document (OpsCon) definition (see Appendix 2).

Author: David Salac

Organization: Liverpool City Region Civic Data Cooperative (University of Liverpool)

Version: 0.0.1

### Identification
This document defines the Digital Common project (and envisioned web application that is the primary project outcome). 

### Document overview
This document mainly describes what the envisioned application (Digital Common) does (not how) and defines all main supported features. It is the reference point for other required requirements documents. Things are described in a natural language so everyone can read this document (without any special technical knowledge). This document is meant to be publicly available (and does not require any level of protection). The document aims to communicate the user’s needs and expectations of the proposed system to the acquirer and supplier.

### System overview
Digital Commons is a data management system for public use developed and maintained by the University of Liverpool. The main goal of the project is to provide access to various data sets related to healthcare. Data sources are supposed to be associated with the Liverpool city region (although not exclusively). From the technical perspective, it is a web application that everyone can access and see data sets in a simple, human-readable way, download them and use them under a specific license related to a particular data set. 

### Referenced documents
Software Requirements Specification (SRS)

## Current system or situation
### General
The Digital Common system is not yet created. This paper presents a concept of what the system should do. The primary motivation for the system is to have publicly available data related to healthcare in the Liverpool region. The closest systems are [London Datastore](https://data.london.gov.uk), [Data.gov.au](https://data.gov.au) (and the whole [CKAN](https://ckan.org/) ecosystem).

## Justification for and nature of changes
### General
There is currently no such system as Digital Commons available in the Liverpool City Region. So if anybody wants to access multiple data sets of various types, the only approach is to collect them from multiple sources (like numerous healthcare providers, agencies etc.). That is highly impractical - considering the possibility of missing some important sources as the user needs to find them first, a lot of time and effort required, etc. Furthermore, many data sources are not even publicly available because organizations in charge do not have capacities to create any interface.

### Justification for changes
The general public has the right to have information that is related to their health. Also, researchers and experts need to have data quickly to do their work efficiently. Many organizations would appreciate having a unified interface for their data (an advantage of Digital Commons). Other big cities already have systems like this (for example, London or Manchester). The existence of such systems in different locations creates natural pressure in the Liverpool region.

### Description of desired changes
Digital Commons represent the system that would change the current undesirable state. It is the revolution in the way of accessing public data related to health and the Liverpool City Region. The system can provide access to various data sets in one place, a simple way to visualize data in-place, download datasets, expert opinions, blog posts and many other features typical for a data management system.

## Concepts for the proposed system
### General
The web application has two parts (mods) - the administration interface and the user interface. The administrator interface allows the management of web application content, whereas the user interface is what users can see (user = anonymous people accessing the website, like the broad public). Generally, the administrator interface provides functionality for creating, editing and deleting entities. At the same time, the user interface provides functionality to view entities only.

[[https://github.com/civicdatacoop/digital-commons/blob/main/docs/dc_raw_comp.png|alt=logic]]

The application mainly works as a generic database (represented by file store, data entities using various data systems, etc.) and data catalogue describing these entities. However, it also supports additional functionality, like blog management, a code repository interface, and cataloguing external data sources (specifications without access to underpinning data sources). 

[[https://github.com/civicdatacoop/digital-commons/blob/main/docs/dc_overall.png|alt=overall]]

Data Catalogue is the central entity of the system; it describes data stored in various databases (like files, relational database tables, time series, etc.). Data description includes details related to the database entity (including the date and time of the file creation, the file extension and suggested software for interpretation, the structure of the database table, like what each column means or similar specific information). It also contains information about the license and additional information (like blog posts relevant to given matters, tags definition, expert opinion, author, maintainer). All data set can be composed of multiple entities - each with its metadata described above.

Data Catalogue can describe concrete data stored in the system database and external entities (available on request or only indirectly). In addition, items in Data Catalogue can be linked with Code Repository (for example, to show how synthetic data are generated or how external entities are processed).

Data Catalogue user interface allows exploring data, downloading data (if possible), visualizing data using various graphics techniques (2D/3D charts), showing geographical location, browsing the data content (for example, table with data, preview, ERA models), generating links to share data. It also supports advanced search techniques, sorting techniques and filters.

Data Catalogue admin interface allows uploading data directly from the browser or creating a placeholder for data (uploaded using a different way, which is particularly useful for large files). In addition, it provides a standard intuitive form for describing data (with template options, like open-source licenses), selecting tags, (pre)configuration for data visualization, etc. Equivalent options are available when editing data stored as a database table (relation database-like logic). In addition, the interface for a definition and description of attributes and relations is available, and the interface for injecting data. 

The Blog component is the standard blogging platform that allows publishing articles. Each post has its author(s), tags, links to related entities in Data Catalogue and Code repository (if applicable), publication date (and modification date). Blog posts are the composition of text and images, figures and other files. 

The user interface for the Blog allows browsing images easily and downloading attached files, see tags, authors (and all standard meta-entities). The admin interface allows uploading various types of files related to post, referencing other files in the Data Catalogue, adding and defining tags, authors and external links (some standard WYSWYG editor needs to be in use for text editing). Also, templates for specific content need to be available (like photo galleries, literature references and similar).

Code Repository is the in-place representation of selected git packages (stored probably on GitHub or a similar system like GitLab). Visualization of code and structure of repositories follows the logic of standard code managers. Moreover, each file in the repository can be linked to other system components (Blog, Data Catalogue). The administrator interface has to allow to connect new repository from the external git repository into the system. The user interface follows standard project management logic. The repository also has to include a plain language description of algorithms and code explaining their purpose and usage to a non-technical audience.

Databases are the internal entity that represents various data types, mainly relational database and file storage. The user interface does not allow direct access (which is available only through Data Catalogue). Admin interface allows modification and insertion of data entities (like database tables and files). It also provides a way to link created datasets with Data Catalogue and allows exploring existing data. Also, support for uploading large files from external entities is available.

Another important entity of the system is a tag. There are reserved system tags and user-defined tags (both with slightly different meanings). System tags work as categories for data or blog articles. User-defined tags work as a simple category that allows sorting similar data sets or blog posts. Every system tag has its name and description, also (optionally) a parent tag (optionally), so tags form a hierarchy. A user-defined tag has just name and description attributes.

The user interface interprets system tags as categories for entities and sorts entities by categories (system tags), lists system tags on a separate page, and browse them. Whereas user-defined tags are just a way to classify entities, they allow listing entities having the same tag (but there is no separate page with all user-defined tags hierarchy). The admin interface provides standard create, update and delete operations for both system and user-defined tags.

Static Pages represents another build-in concept for defining pages in the system. Technically, it is either a standard page or a system page. It always has its title, description and keywords (tags). Optionally, parent page reference and menu position. System pages are restricted standard pages that define a particular part of the system, like the header or footer or the side menu of the data catalogue. The user interface interprets standard pages similarly to blog posts. It also constructs menus based on menu position and tag content based on system pages definition. The admin interface provides standard create, update and delete operations for standard pages and a limited set of operations for system pages.