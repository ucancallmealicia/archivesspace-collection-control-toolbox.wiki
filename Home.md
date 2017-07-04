# Welcome to the ArchivesSpace Collection Control Toolbox wiki!

Do you want to gain better physical control over your collections in ArchivesSpace, but don't know where to start? This guide is for you!

## What's in the ArchivesSpace Collection Control Toolbox

* Standalone SQL scripts to: 
  * analyze collection control data before update
  * prepare update spreadsheets
  * report on data after update
* ...Coming Soon: Standalone Python scripts to analyze EAD...
* ...In Progress: Data cleaning tools...
* Spreadsheet templates in which to enter collection control data
* Standalone Python scripts to make bulk updates to collection control data
* Simple GUIs which package standalone scripts into easy-to-use interfaces
* ....FAQ - Logistics, APIs, SQL, etc....
* ...Screencast tutorials...
* Suggestions for further study

## General Tips:

* Test all scripts thoroughly before running in production
  * ...How to install a TEST instance of AS if you don't already have one...
* Use SQL queries to analyze and report on ArchivesSpace collection control data; don't make updates/changes to your data via the database/SQL unless you absolutely have to
* Instead, use/modify the included Python scripts to add and update collection control data quickly and in bulk via the ArchivesSpace API
* ...