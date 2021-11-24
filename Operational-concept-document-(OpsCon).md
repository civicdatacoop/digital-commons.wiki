### System overview
Digital Commons is a data management system for public use developed and maintained by the University of Liverpool. The main goal of the project is to provide access to various data sets related to healthcare. Data sources are supposed to be associated with the Liverpool city region (although not exclusively). From the technical perspective, it is a web application that everyone can access and see data sets in a simple, human-readable way, download them and use them under a specific license related to a particular data set. 

## Concepts for the proposed system
### General
The web application has two parts (mods) - the administration interface and the user interface. The administrator interface allows the management of web application content, whereas the user interface is what users can see (user = anonymous people accessing the website, like the broad public).

[[https://github.com/civicdatacoop/digital-commons/blob/main/docs/dc_raw_comp.png|alt=logic]]

The application mainly works as a generic database (represented by file store, data entities using various data systems, etc.) and data catalogue describing these entities. However, it also supports additional functionality, like blog management, a code repository interface, and cataloguing external data sources (specifications without access to underpinning data sources). 

[[https://github.com/civicdatacoop/digital-commons/blob/main/docs/dc_overall.png|alt=overall]]

Data Catalogue is the central entity of the system; it describes data stored in various databases (like files, relational database tables, time series, etc.). Data description includes details related to the database entity (including the date and time of the file creation, the file extension and suggested software for interpretation, the structure of the database table, like what each column means or similar specific information). It also contains information about the license and additional information (like blog posts relevant to given matters, tags definition, expert opinion, author, maintainer). Each data set can be composed of multiple entities - each with its metadata described above.

Data Catalogue can describe concrete data stored in the system database and external entities (available on request or only indirectly). In addition, items in Data Catalogue can be linked with Code Repository (for example, to show how synthetic data are generated or how external entities are processed).

Data Catalogue user interface allows to download data (if possible), visualize data using various graphics techniques (2D/3D charts), show geographical location, see the data content (for example, table with data, preview), generate links to share data. It also supports advanced search techniques, sorting techniques and filters.

Data Catalogue admin interface allows to upload data directly from the browser or create a placeholder for data (later uploaded using a different way, which is particularly useful for large files).
