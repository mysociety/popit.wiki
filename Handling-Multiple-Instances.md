Although we will start with a hosted service we should make it work as a separate single install without any code changes.

## Instance keys

Each instance should have their own unique identifier. This would be used in the default domain name eg foobar.popitdomain.org. It would also be used to select the correct DB to connect to, and act as part of the key in anything saved to a cache. 

Each instance has a database that is self contained and isolated from all other instances. In this database is everything required to run the instance - users, config, access control, branding etc.

The server knows which instance_key to use because it is established at the start of every request. For the hosted service it is determined from the domain name. For a separate install it is set in a config file. By being present in both settings we can use the same code for both scenarios as long as we make sure that the instance key is used in any caching or persisted state.

External storage (like images for example) would also use the instance key in their path.

The form of the instance key should be tightly controlled - something like m/[a-z][a-z0-9\-]{3,19}/ I’d suggest. Instance keys cannot be changed. They should also not infringe on trademarks or misrepresent who runs the site. So ‘mzalendo’ is good, ‘kenyan-parliament’ not so good and ‘aol-time-warner’ very bad indeed.

## Domain routing

All instances will be accessible using a domain name like instancekey.popitdomain.org. But it should be possible to use other custom domains: like popit.mzalendo.com We will need a DNS wildcard to permit this.

All requests must reach the correct server on our hardware. This might mean giving the popit server its own IP address that the DNS resolves to, or making sure that the vhost handling popit is the default one if no other vhosts match. Not sure which is best.

Routing of domains could be done using a database lookup - so popit.mzalendo.com is known to resolve to the instance key ‘mzalendo’. Or we could use the DNS system, and when we see a domain name that is not of the form *.popitdomain.org we lookup (and cache) the domain. We then see if it resolves to a .popitdomain.org domain and use that to route the request. This is neat as we could allow other domains to be mapped with no action needed on our part. CNAME based resolution precludes origin domains (eg foo.com) but that may not be an issue.

Once routed the instance database could carry information on the canonical name that it would like to have used. If the request was not to that domain it could be redirected. This should be an option that can be set, as it could lead to trouble whilst DNS changes are propagating, and when developing on localhost and sharing the machine with others through an SSH tunnel.

If a user tries to access an instance that does not exist we should give them a custom 404 page that offers them an easy way to sign up that name as their instance.

## Instance Creation

This should be as simple as possible for the user. The code that handles this could be a separate codebase from the other popit code that runs an instance.

The steps required are to check that the desired instance name is available, create a new database for the instance, add the provided user details to the database, setup any other services needed (eg area to store images in), email log in details to the user and then redirect the user to the welcome and log in page on the new instance.

## Usage tracking 

This is an optional but it might be worth building it in from the start - only applies to the hosted environment. I envisage that many sites will be started and then abandoned and I’d like a nice clean way to remove them from the system.

I propose that every time a site is accessed we store some details. If a site has not been accessed  in three months we send an email to the owner saying that they need to hit a button to keep it alive for another three months. If we don’t hear from them we archive the site - meaning that we back it up to storage and remove it from the live database servers (and cron jobs etc). If they come back in future we recreate the site from the backup and they can access it.

What constitutes an ‘access’ might need clarifying. A login is certainly an access, as is an API call. Hits on the web interface might be from spiders so that could be harder to filter down to real traffic. I think we’ll know a dead site when we see one.

The archive/reinstate would use exactly the same process that we would use for backup and restore. And indeed the same process that would let someone remove their site from our hosted servers and install it on their own.

We don’t need to do any of the archive code yet, but we should have the concept of archiving a site at the start so that we can apply it to dead sites in the future. We might also be able to use it to free up instance keys - not that that should be an issue.

The usage tracking could also be used to flag sites that are being overused, or hacked. It might be possible then to migrate them to their own servers, start billing or whatever. Historic usage information might be useful to predict that a site is going to exceed the quotas soon.

## Cron jobs

Periodic jobs will have to be run in a per instance context. We’ll need to create some tools and wrappers to make this easier. It will also require a list of instances that exist, rather than just listing all the databases present.
Gotchas

With the above approach with all the auth embedded in the instance database it will not be trivial to tell a user who knows what their email address is which instances they have access to. I don’t think that this will be an issue and it could be solved by reading out all the email addresses to a central store.

## Hosting config overrides

There are somethings that we might want to enforce in the hosted environment that should be fully user configurable in an installed environment. For example minimum caching periods. We’d set this to maybe five minutes whereas others might switch it off completely. Similarly the maximum number of results returned in an API call.

We could have an external config file that specifies certain minimums and maximums that are applied to config values before they are stored. This file would be present on the hosted server, optional on the installed server.

We should signal in the admin that these limits exist and what they are.