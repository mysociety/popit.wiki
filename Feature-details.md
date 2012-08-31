This is an in depth discussion of the features of the PopIt hosting and instance sites.

# Features of the Hosted PopIt Site (popit.mysociety.org)

This site should introduce PopIt to new users and provide a way to find new instances.

It will also be the main place people will go to when wanting to find out about PopIt and I suspect where most search engine links will lead to.


## Home page (/)

* Brief description of what PopIt is
* Call to action to create a new site
* Call to action to browse existing sites
* Embedded video about what PopIt is - perhaps a narrated tour of an existing site?
* Some live content - perhaps links to some notable instances?


## List of  instances page (/instances)

* Paginated list of active instances (name and brief description)
* Search box to find instance by name
* Ability to filter instances by country


## Instance detail page (/instances/<slug>)

Many of these details can be gathered from the instance as a side effect of the instance owner filling in the details needed for the about us page on the instance.

* Name of instance
* link to the instance
* summary
* stats (number of records, last update, etc)


## Create new instance page (/instances/new)

Form requesting instance slug and owner’s email address.

Once the form has been submitted a password in generated and it’s hash stored locally. An email is sent with the login details and an activation link. Once that is clicked the instance is created. After email is sent user is shown the instance page which will be in the ‘pending’ state.


## Info Pages (/info/....)

These pages are mostly static text and can be used to provide SEO content to the sales site. Each one should have:

* Topper text that sets the context for users arriving from a search engine.
* Links to other info pages so that users can easily click through and learn more.
* A call to action at the end to either create a new site or browse existing ones.


### About page (/info/about)

This is the page that we will send people to when introducing them to PopIt. Single page that provides all details to understand what PopIt is. Should be wide rather than deep. http://popit.mysociety.org/info/about currently not too shabby.

### How data is stored

### How data can be added

### How data can be extracted

### How the API works and example use cases

### ....more....


# Instance site

This is an actual database of people, orgs and positions. It is created on request and it is then the owner’s responsibility to populate it and maintain it.


## Schemas

We will have schemas that determine how some of the data is laid out, and carries out some very simple validation. These schemas will be available as JSON over the API for others to inspect.

They should also be displayed in an annotated form on the hosting site explaining the data layout and why we did it that way. Acts as a resource for others building similar sites.


## Data stored

What data is stored is largely a decision that the instance owner needs to make. PopIt will be very permissive of missing data, duplicates etc as it needs to stay general enough to work for everyone.


### People

* Primary name: eg “Bill Clinton”. This is the name that they are most likely to be known by for the users.
* Other names: eg full legal name, aliases, nicknames,pre-marital names. eg “William Jefferson Clinton”, “Eagle”.
* Slug
* Birth and death dates. Can be partial dates.
* Images (see section below)
* Contact details (see section below)
* Links (see section below)

These are other bits of information that we could store:

* gender
* marital status
* religion
* place of birth
* nationality


### Organisations

* Primary name (same as for persons)
* Other names - most likely historic names and acronyms, eg: UNICEF, full name: “United Nations Children's Fund”, original name “United Nations International Children's Emergency Fund”.
* Slug
* Images
* Contact details
* Links


### Positions

A position links a person to an organisation with a job title, with an optional place. For example “David Cameron” is “Leader” of the “Conservative Party”.

* Job title: what the person is, eg “Leader”, “Member of Parliament”, “Bottle Washer”. In the case where there are several roles that go together (eg “President” and “Commander in Chief”) several positions should be created.
* Person - should probably be required.
* Organisation - the org that the person worked for. This is not always easy to determine - for example the US President is “President” of the “USA”. This is fine - but no other position (apart from VP) is for the USA as an org. Pragmatically it might be better to use a pseudo organisation like “US Government” for these sorts of positions.
* Start date (partial date)
* End date (partial date)
* Note (brief comment)


### Direct Person to Person connections (tentative)

These are connections between two people - for example “Bill Clinton” is husband of “Hillary Clinton”. These connections are directed (“Hillary” is wife of “Bill”). They may only apply in one direction (can’t think of a good example).

Perhaps this sort of connection is beyond the PopIt scope but I think it will be frequently requested. It would be possible to fake it with positions but that seems like an unworkable kludge.

* Connection type (eg “Husband”, “Father”, “Golf buddy”)
* Persons (need good terminology for the source and destination people)
* start date
* end date
* note


### Places

Places can be stored in one of two ways - as a string that is their name (eg “Westminster”) or as a URL to a MapIt endpoint (eg “http://mapit.mysociety.org/area/65759”). Either can be used at the same time.

It will be up to the editing interface to handle this well. The instance can have an appropriate MapIt service set as the default (either Global, or the possible GADM). When a use start entering a place it could query it and autocomplete to known places. If a match is selected the url is stored, if not then the string is stored.

Likewise the HTML interface would need to take the URLs and turn them into something human readable (probably caching the response). Other features (such as a map of the place) could be toggled as.

In future other location services might be used. to support this the URL endpoint to data should be abstracted so that if someone wanted they could easily write their own code to query and extract the info from another service.


### Names

Each entry will have a primary name - which is the name that users of the instance are most likely to use to refer to the person or organisation. What form this takes probably depends on the instance. This is a single string.

It will also be possible to store many other names such as aliases, nicknames, etc. These will have the following attributes:

* Name (a single unicode string)
* start date
* end date
* note

Storing the name as just a single string rather than decomposing it into ‘first name’, ‘last name’ etc is feature. It allows any type of name to be represented (eg nicknames) and does not assume Westernised name structures.

This, however, means that searching and parsing becomes harder.


### Slugs

For a name like “Bill Clinton” the slug would be “bill-clinton”. These would be unique identifiers within a collection.

In many ways this is a bad idea - we are creating a meaningful unique identifier for others to use which means that it could be hard to change. If we do allow them to be changed then we’d need to implement a redirect system so that ‘old-slug’ goes to ‘new-slug’ (or, worse, a little note on ‘reused-slug’ pointing at former entries that had that slug). Also we’ll end up with ‘joe-bloggs’ and ‘joe-bloggs2’.

The alternative is to use a non-meaningful identifier (in the API this defaults to MongoDB’s ObjectID). These would avoid all the issues above as they’d never need to be changed, be reused or have collisions.

However providing something readable to put in URLs was considered important enough to warrant using slugs.


### Partial Dates

We want to be able to store dates, but don’t want to force them to appear more accurate than they actually are. Often something like a date of birth might only be approximately known (eg just the year). Other future dates may something like Q3 2015.

To support this we should allow for partial dates - so all of these dates can be stored: ‘1 Jan 1950’, ‘Jan 1950’, ‘Q1 1950’, ‘1950’, ‘future’. Note: the implementation of this used in Mzalendo is an extended version of https://github.com/dracos/django-date-extensions.

We will treat every ‘date’ as two dates - a range start and a range end. For an exact date these will be the same. For something like ‘Q1 1950’ they would be ‘1950-01-01’ and ‘1950-03-30’. Again it is the interfaces job to turn these ranges into something easy to enter and understand.

Dates are stored as strings using the ‘yyyy-mm-dd’ format, or the special case ‘future’.

Filtering of dates would use the appropriate start and end date. So a date of ‘Q1 1950’ is both before and after ‘1 Feb 1950’. Again when sorting the appropriate start or end date needs to be used.

Some dates are in the future and cannot be determined, such as a living persons death date. These should be entered as ‘future’ to distinguish them from being unknown. Both the start and end dates would be the magic string ‘future’ so that they sort after any ‘yyyy-mm-dd’ formatted strings.

Another feature that could be used is to create named dates. These would be used for future dates that several entries will use, but where the date is not yet certain. For example all MPs in the UK will stop being MPs when the Parliament is dissolved (ignoring the recent fixed term changes). Using a named date you could put ‘2010 parliamentary term dissolution’ as the named date for all the end dates of the MP positions. Then, when the date is confirmed, they can all be updated at once. The date name will also allow for quicker data entry (through autocompletion), should make date entry errors easier to avoid and will explain the date to users of the data.

Partial dates would have the following structure:

* range_start: yyyy-mm-dd of the start of the date range, or ‘future’
* range_end: as for range_start. Same as range_start if the date is exact
* name - optional. If used range_start and range_end are not editable and are instead the values are taken from a central store (and updated when the central store is changed).


### Images

Objects can have images associated with them. These can either be uploaded and stored in PopIt or be referenced by url.

* attribution
* file_id or url: where to get the image from
* caption

For each object the images are stored in an array. The order in the array is used to determine their importance, so the first one is used as the “hero” shot.

Only the raw image is stored. A proxy service is provided built in to rescale the image to the size that API users require.


### Contact details

These are things like phone numbers, email addresses, postal addresses, etc.

* type of detail, eg ‘Twitter’, ‘Email’, etc
* value: the actual contact detail, eg ‘bob@foo.com’
* note: eg ‘Constituency Office answering machine”

Possible other fields that might be worth adding.

* source: where did this contact detail come from. Could be a URL to help make checking it is still valid much easier.
* last_checked: to help keep the data healthy

In the HTML display the code could try to do the right thing with the value - for example turning emails into links, @usernames into twitter urls.


### Links

Links are things like a person’s home page, a Wikipedia page on them, other web pages that are relevant.

* url: the url of the link
* comment: description, eg ‘Wikipedia profile’ or ‘Personal homepage’


### Contact Detail / Link overlap

The divide between contact details and links is a bit fuzzy. For example what do you do with a twitter account? “@bob” is a contact detail, but “http://twitter.com/bob” is a link. You should probably add them both.

More confusing is a Facebook page.

I think that we don’t worry too much about this and let the instance owners decide what they want to do about it.


## API

Almost every interaction with a PopIt instance should be possible through the API. This involves querying, reading and writing data.

The API is RESTful and returns JSON.

The API is versioned using a version number embedded in the url’s path.

There is an API home page that acts as a gateway to the rest of it: http://evdb.popit.mysociety.org/api/v1. By maintaining this carefully it should be possible to code API clients that can learn about the API rather than hardcoding in all the specific collections etc.

Meta data is added to entries - for example when retrieving a person record metadata will be added such as the ‘edit_url’ that can be used to update the details. Also urls to searches for all positions relating to this person. By returning all these as urls it is possible to navigate the API is a browser with a JSON viewer extension added which is a great win for getting to know it.


## API bindings

To make use of PopIt as easy as possible we should promote language bindings to it. There are already bindings for Python and PHP (written by the GSoC students). We should encourage others to create bindings in a way that suits the language that they are for.
API access tokens

Users accessing the API should authenticate themselves using API tokens so that they don’t need to give their username and password to the API code. Perhaps use something like OAuth.


## HTML website

In order to make PopIt attractive to non-technical users we offer an HTML website as part of the instance. This should be simple, attractive and deliberately limited. As part of our anticipated lifecycle users should outgrow the precanned website and develop their own, but only after having proved that their site is viable.

The website will have detail pages for people, organisations and positions.

At some point in the PopIt life cycle the pre-canned website might be switched off to anonymous access but the API left running. This would be when the owners have created their own website to present the data but are still using the PopIt site for the data admin.


## Admin interfaces

The other reason for the website is to act as the admin interface. Rather than build separate admin pages all data entry should occur in place on the website. This will be done by using client side javascript that interacts directly with the API. This will make it easier to make small changes (click, edit in place, save) and will force the API to be full featured.
Use of smart auto-completing

Various items in the admin will autocomplete based on previously entered values - for example when creating a new contact detail for a person the list of possible types (phone, email, etc) will be populated based on existing values. Doing this will mean that each instance adapts to the data stored in it.
Preventing duplicate data

When creating new entries autocompletion will also be used to prevent duplicates - so as you enter the name for a new person closely matching existing people are presented.


## Inline creation

Entries can be very minimal - other than requiring a name there is nothing else that is mandated but that cannot be defaulted. This allows entries to be created inline.

For example when adding a position for a person you’d be prompted to enter a ‘job title’ (auto completed from previously used values) and an organisation. The organisation will autocomplete to existing entries, but if one of those is not selected then a new one is created. However this is transparent to the user who stays on the person’s page filling in more details for that person (which is what they probably want to do).

We may need to add a utility to flag entities that could be expanded on with more details.


## Browser compatability

It is assumed that admin interface users will have a recent browser with javascript enabled.


## Corrections suggestions

When people see errors in the data they should be able to suggest changes that then go into a moderation queue for checking before being applied. Initially this will be done through a feedback form where they can suggest the change free form.

Later, if needed, this could be changed so that they edit the entry using the admin interface but the changes are saved to a user specific collection - so that only they see the changes. Once the change has been moderated the main entry is updated and the user specific one is deleted. This has the advantage that trolls (only) will see their own changes. Admins will have less work to copy paste the free form changes into the main record.

Once a user is determined to be reliable their user level can be upgraded to ‘editor’ so that their changes do not need to be moderated.


## Authentication

I’d like to let users authenticate in pretty much any way they want to. This would mean using email address and password, or OAuth (so twitter, facebook) or OpenID. As I imagine that users of bigger setups will need to login to several components I think this is the only reasonable way to do it.

Apart from owners I don’t think that PopIt would ever want to send a user an unsolicited email, so there is no reason to bar people from using Twitter logins.

Related to third party auth is hooking up to other sites for sharing purposes. I don’t see this as something that the PopIt website should support beyond possibly very simple share this links in the footer.


## Instance about page / Discovery

Each instance will have an about page that provides a name, overall summary, contact details. It will also provide some basic metrics like the number of people, orgs, etc. This will be linked to in the footer as ‘About Us’.

This data is also made available via the API and is used to populate the instance page on the hosting site which will occasionally scrape it. This approach means that the hosting site can act as a central place for discovery, even for PopIt instance that we don’t host.


## Analytics

On the hosting site we can add our own Google Analytics account to see what people are doing.

On the instances we should make it optional for the owner to provide a code (for google analytics, possibly others too).

We could also include one of our codes there - it is possible to track one site to several analytics accounts simultaneously. We won’t create one per site, that would be hard to automate, but we could have an account for all the instances and possibly segment the data by host if we want individual instance reporting?


## Feedback and corrections

We should allow users to leave feedback on all pages on the instance. This would then be routed to the instance owner. Could be done with a third party thing, like UserVoice. Or could be simply built in (like on Mzalendo).


## Augmenting the data stored

When writing to the database using the API it is possible to save almost anything you’d like. This means that you can add attributes that we don’t support to the entities in the store. This is intended for situations where creating a whole new component is too overkill.

This augmented data will be returned by API calls but will not appear on the popit instance website. Likewise it will not be editable via the admin (unless we provide a way to edit the raw data in some way, might be worthwhile).

Users of this feature are expected to be interacting mostly through the API and to be displaying the data on their own website.


## Migration Tools

When an instance is first created it is empty. For owners who already have some data the migration tool allows them to upload this data as a CSV and then helps them extract the rows into the database.

We should provide CSV templates that they can download and populate. The headings in these are recognised and the appropriate destinations chosen for the data. Unrecognised headings need to be manually assigned to their destination.

The migration tool is intended to import new data, not to update existing data. It is also intended for simple imports - for anything more complicated the API should be used. Tho rows in the CSV are assumed to map to persons rather than organisations.


## Comments

Comments are publicly displayed, user submitted content that relates in general to a single entity such as a person or organisation. They are not feedback, corrections or notes. Nor should they be messages to the subject of the page.

Managing comments is a pain. We should make comments on the PopIt website optional. Owners can enable them by creating a Disqus account and then providing the short name. This will cause comment forms to appear at the bottom of all pages.

Owners will then need to configure the settings and moderate the comments. If they at a later date create their own site they can move the comments to than one easily.


## Searching

It should be possible to free text search the data via the API, as well as searching specific fields. For some fields (such as name) the searching should be enhanced with things like double metaphone.

Some of the searches will be used for autocompletions and could be considered as views on the data. For example when adding contact details a list of all currently existing contact detail types will be needed. These should be presented as custom list endpoints in the API even though they don’t map to actual collections in the database. They will be readonly.


## Data License

Each instance should have to select an open license that the data is made available under. For our hosted instances we don’t allow closed licenses. Should default to something sensible.

I’m not sure how to handle owners choosing to change the license - I suppose we should just permit it.

Users, when creating accounts, should agree that all the data they contribute may be redistributed under the license chosen.


## Archive

All changes made to the data should be archived so that it is possible to see a change log.
RSS

Could add but I doubt anyone would use them - could be for updates or for changes on an individual page.


## i18n

The key names in the API will always be in English. Initially the hosting site will also be in English.

However the instance site should be fully translatable - ideally in such a way that it is easy for people to contribute translations. The translatable strings should fall into the following categories:

text that anonymous users see - eg footer text etc.
text that only logged in users see - such as field names for the admin interface.
help text for the admin interface.

One approach to the page we don’t intend to translate is to write them is simple clear English that translation engines (such as Google Translate) are likely to be better at translating. This way we would make the content accessible to far more than if we focussed on translating it themselves.


## Marketplace

At some point users of PopIt will want to extend it. We could host a marketplace where developer with PopIt experience could be listed.


## Turning off instances

Because instances are so easy to create some will need to be deleted as they are abandoned.

