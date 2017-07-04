## ArchivesSpace API Tools

Quickly add collection control data to ArchivesSpace using spreadsheets and the ArchivesSpace API

### Requirements

* ArchivesSpace version 1.5+ (NOT TESTED ON AS 2.0+)
* Access to ArchivesSpace API
* Python 3.4+: https://www.python.org/downloads/
  * Software Recommendation: 
    * Anaconda - https://www.continuum.io/downloads. Anaconda is a free, open source Python distribution which comes with a number of useful modules for data analysis and manipulation. The `requests` and `pandas` modules are included in the installation, and `pymysql` is one of hundreds of modules which can be installed simply by typing `conda install <module_name>` into the Anaconda shell. See https://docs.continuum.io/anaconda/ for full documentation and installation instructions.
* Python `requests` module (included with Anaconda installation; see further reading section for instructions on how to install third-party modules in your main Python installation)
* LibreOffice: https://www.libreoffice.org - free and open source; works particularly well for CSVs; Excel tends to mess with barcodes, so avoid if possible, especially when making changes to containers

### Container Profiles
Add container profiles to ArchivesSpace

#### container_profile_template.csv

* Use this spreadsheet to enter your container profile data
* Fields:

#### create_container_profiles.py

* This script takes the data from your container_profile_template spreadsheet and posts to ArchivesSpace

### Locations
Add locations data to ArchivesSpace

#### locations_template.csv

* Use this spreadsheet to enter your location data
* Fields:

#### create_locations.py

* This script takes the data from your completed locations_template spreadsheet and posts to ArchivesSpace

#### location_profiles_template.csv

* Use this spreadsheet to enter your location profile data
* Fields:

#### create_location_profiles.py

* This script takes the data from your completed location_profiles_template spreadsheet and posts to ArchivesSpace

### Top Containers

#### Create Top Containers

##### top_container_template.csv

* Use this spreadsheet to enter your top container data
* Fields:

##### create_top_containers.py

* This script takes the data from your completed top_container_template spreadsheet and posts to ArchivesSpace

#### Link Top Containers to One or More Archival Objects

##### tc_instance_template.csv

* Use this spreadsheet to enter your top container instance data
* Fields:

##### create_container_instance.py

* This script takes the data from your completed tc_instance_template spreadsheet and posts to ArchivesSpace

#### Update Top Containers

### Restrictions

Add machine-actionable restrictions to ArchivesSpace

#### restrictions_template.csv

* Use this spreadsheet to enter your restriction data, at either the resource or archival object levels
* Fields

#### create_restrictions.py

* This script takes the data from your completed restrictions_template spreadsheet and posts to ArchivesSpace