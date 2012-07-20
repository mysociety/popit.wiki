# dummy
# Status

The migration tool has been added to the main branch. If you want to try it out, go to http://www.gsoc12-popit.devtation.de/migration and start importing (user: test@test.co.uk, password: tJo1zBum).


# Purpose

The migration tool lets you take existing data and import it easily into PopIt. The import is done only once when you create the site. Further edits will happen through the admin interface or the [API](API-Overview). The migration tool is aimed at non-technical users who wouldn't be expected to script the import using the API.

# Requirements

## Not technical

* easy to use and easy to perceive
* import common file types
* offer an easy to understand workflow with clear position within the activity
* let the user define mapping between names in import file and PopIt DB

## Technical

* stable importer
* avoid conflicts
* non blocking (don't do the import in the time of one http request)

# No requirements

* transaction support
* import very complicated schemas
* data integration into existing data

# How to use

Go to the migration page and select a file from your computer. Then use the *upload* button to get to the mapping page where you can define which columns are imported and which attribute the represent. By hitting the *start migration* button the migration process will start. In case you have a few thousand lines this might take a while. Less than a thousand lines should be imported in less than a few seconds. 

# Formats

PopIt only supports the import of `csv` ([comma-separated values](http://en.wikipedia.org/wiki/Comma-separated_values)). Other formats (`json`, `xml`, ...) may follow.
