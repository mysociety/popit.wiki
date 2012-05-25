# dummy
# Status

Currently this is only a specification.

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
* non blocking (not in the time of one http request)

# No requirements

* transaction support

# Formats

PopIt only supports the import of `csv` ([comma-separated values](http://en.wikipedia.org/wiki/Comma-separated_values)). Other formats (`json`, `xml`, ...) may follow.
