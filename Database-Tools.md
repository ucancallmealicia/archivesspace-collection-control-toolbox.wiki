## ArchivesSpace Database Tools

* Analyze your data to identify remediation needs
* Generate data for cleaning via OpenRefine or other tools
* Use data (URIs, etc.) returned from queries to make updates via the ArchivesSpace API
* Run reports on your holdings once collection control data has been added to ArchivesSpace
* Most scripts can be used to both identify issues with/lack of current collection control data in ArchivesSpace and to create reports once these issues have been addressed

### Requirements:
* ArchivesSpace 1.5+ (NOT TESTED ON AS 2.0+)
* Access to ArchivesSpace database, login credentials (host name, database name, port, username, password)
* LibreOffice: https://www.libreoffice.org - free and open source; works particularly well for CSVs; Excel tends to mess with barcodes, so avoid if possible, especially when making changes to containers
* Standalone scripts: SQL Client
  * Software Recommendations:
    * MySQL Workbench - https://dev.mysql.com/downloads/workbench/
    * HeidiSQL - https://www.heidisql.com/download.php 
* GUI: Python 3.4+, `pymysql` module
  * Software Recommendation: 
    * Anaconda - https://www.continuum.io/downloads. Anaconda is a free, open source Python distribution which comes with a number of useful modules for data analysis and manipulation. The `requests` and `pandas` modules are included in the installation, and `pymysql` is one of hundreds of modules which can be installed simply by typing `conda install <module_name>` into the Anaconda shell. See https://docs.continuum.io/anaconda/ for full documentation and installation instructions.
* ...Reporting Scripts:...
  * ...Python 3.4+, `pandas` module...docs: http://pandas.pydata.org

### Container Profiles

#### get_container_profiles.sql

* Gets a list of container profiles with titles and URIs
* Container profile URIs can be used to add or update top containers via the AS API

### Locations

#### get_locations.sql

* Gets a list of locations with titles and URIs
* Location URIs can be used to add or update top containers via the AS API

### Archival Objects, Top Containers, and Top Container Instances

#### get_archival_objects.sql

* Retrieve a list of archival objects for a given collection, with parent-child relationships indicated
* Archival Object URIs can be used when attaching top container instances (see get_top_containers.sql) to archival objects via the AS API

#### get_top_containers.sql

* Gets a list of existing top containers, with location and container profile data
* Top container URIs can be used in conjunction with Archival Object URIs (see get_archival_objects.sql) to create top container instances via the AS API

#### get_archival_object_instances.sql

* Retrieve a list of archival object instances (a container list, essentially) for a given collection

### Restrictions

#### get_arch_obj_restrictions.sql

* Retrieves a list of access restrictions at the archival object level

#### get_resource_restrictions.sql

* Retrieves a list of access restrictions at the resource level

#### get_restriction_dates.sql

* Retrieves a list of begin and end dates for access restrictions

#### get_marestrictions.sql

* Retrieves a list of machine-actionable access restrictions

### `pymysql` Reporting Scripts

#### get_restriction_end_date.py

* Get all restrictions that end on a user-defined date

#### barcode_audit.py

* ...Using a list of barcodes as input, retrieve information about attached archival objects...

### `pandas` Reporting Scripts

### ArchivesSpace Database GUI

* Packages all of the above scripts into an easy-to use GUI. Must have login credentials to run queries. Must also know your repository's assigned number in the ArchivesSpace database, and, for some scripts, the EAD ID of the collection you want to analyze (note: EAD ID could be changed to identifier)
* To run GUI from Anaconda, open Anaconda Navigator, click on Environments tab, select <include both Mac and PC scenarios>...etc.