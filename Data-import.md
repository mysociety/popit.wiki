## Magic column names

I think we should only supported a limited format for bulk uploads. If people want do something more complicated then they should write some code. 80:20 principle.

Any column whose header starts with ‘--’ is ignored in the import. Non-commented and unrecognised column headers are an error.

By specifying some column names (eg ‘name’, ‘job_title’, ‘organisation’, ‘telephone’, ‘mobile’ ) we can then map the flat data uploaded into the nested structure that we actually store.

## Insert data, not update or delete

The intention of the uploads should be to populate the database with new content, not to modify content that is already there. So for example if you upload (name, mobile) = (‘Joe Bloggs’, ‘07900 123 456’) and there is already a Joe Bloggs in the database with a mobile number then this number is added as a second mobile to their entry. If it already exists then no changes are made.

## Allow CSV template download

If you are about to upload a whole set of new people you could create a template with the correct field headers to fill in.

If you are adding contact details to a partially populated database the template would contain the ids and names of the people already in the system. This would allow you to match them to the entries you have in your spreadsheet and ensure that the correct id is used for the row and so avoids creating duplicates.

Many people seem very happy doing this sort of matching it so it must be possible (and even trivial if you know what you’re doing, which I don’t).

## Duplicate matching

It is very hard to match duplicates with any certainty so the identifying fields should match exactly (name, id, slug). Any close matches should be treated as new entries. Given that you can download a template to fill in this should not be an issue.

## External data sources

People might well want to import data from external sources, like ScraperWiki (eg https://scraperwiki.com/scrapers/canada_mps_1/ ). Many of the above apply to the JSON or CSV output that these scrapers can produce. We will need to provide the user with an input that is a url to the data to make it really convenient.

An advanced feature would be to regularly (daily, weekly) fetch that url and apply the results - for example you could use it to maintain a list of political parties (the UK currently has 480 according to https://pefonline.electoralcommission.org.uk/Search/EntitySearch.aspx).