PopIt is a way to create, store and share key facts about people, especially their job titles, photo, contact details and career histories. It is being built to make it much easier to create and maintain lists of public figures like politicians, public servants and company executives.

It is also a starting point for people hoping to build transparency websites - it lets you get started easily and then provides the tools you need as your project grows.

## What problems are we trying to solve through building it?

We don’t think that technical skills should be an absolute requirement to get started running your own website that throws light on the activities of important people and organisations. Whilst writing free-form blogs about individuals has been easy for some years, producing attractive and easy to navigate online databases of lots of people, their career histories and contact details still isn’t. 

We believe this is a gap in the market because the very basics of accountability start from knowing who is responsible for what. Who is head of this government agency? Who are my local politicians? Who is in charge of spending money on my school? PopIt is about helping people share that information quickly and easily, in a way that gets it out far and wide across the internet.

PopIt is not just about getting data online quickly and easily. It’s also about dramatically reducing the time and effort required to built more complicated websites and apps that help hold public figures to account. PopIt has been designed to completely remove all the time and stress associated with storing data about people, so coders can focus more on the hard and interesting new features they want to add. 

PopIt’s code is simultaneously both hosted as a free web service, and open source and easy to install. This means that you can start out by trying PopIt on our servers, and if you really like it you can download the code and data and run it locally. Certain parts are specifically coded to be easy to copy, even if you don’t use the same programming language as we do. It also only deals with one small part of the what is needed for a fully fledged transparency site, so you can use it for that and code you own solutions for the other bits.

Storing data on people in a way that is easy to work with, flexible and correct is hard. All of our experience with many other sites has gone into the data model to make it suitable for real world applications.

## Can I have a go now?

Yes - you can create a site straight away and we’ll host it for you: http://popit.mysociety.org/ . It’s not very pretty yet, and there’s virtually no on-site documentation - but it does work.

## Why wouldn’t I just make my own database table of names?

Because you’re the kind of smart coder who realises when a technology challenge is actually much, much harder than it looks, and who seeks to avoid making other people’s mistakes.

More specifically, we know from our extensive experience of maintaining public lists of politicians that the challenge of storing a good quality list that keeps up to date is way, way harder than it looks at first. At the start of a project the data is simple because people only have one name. And they all hold the positions you are recording.

As time goes on people change positions. They change their names. They use several names. They hold several positions at once. They join a second political party, or change their political allegiance half way through a parliamentary term. They only tell you the year of their date of birth, not the date. They die. And when they do, so does your data structure, your free time and your happiness.

We’ve seen all this happen and so will you if your site runs for a long time. Our data structure can handle all of it, so you can think about more interesting problems.

## What makes this different from Freebase or Wikipedia?

There is only one Wikipedia, and everyone must play by community rules. Each instance of PopIt is separate, and you can do what you want. PopIt is like your blog - it’s yours.

This means that you can be sure that it won’t get deleted because it is not notable enough, or change names without warning, or get edited in an inappropriate way. Whilst both Freebase and Wikipedia are fantastic projects their scope is global, their user interfaces complex, and their community rules may not match your needs as a campaigner.

PopIt is also focussed on just one task and so is tailored to it. This means that the admin is very fluid and the data structures very specific.

## What are we trying to achieve with this architectural approach?

Our observation is that all transparency sites are different and that it is not possible to build a single solution that all of them can share entirely. Instead the answer is to build several small components that can be combined to suit the sites needs. PopIt is one such component.

PopIt would only deal with a relatively small part of a complete transparency site’s data, the people, organisations and positions. However it is data that you need from the very beginning. It is most likely the first component you’d use. This is why we are hosting PopIt instances with a simple website front-end, to help people get started fast and easily.

But the API is more important as it is likely the interface you’ll use once you start to create your own website and to use other components.

More details about the components can be found in our post on [mySociety’s Components Strategy – Our take on Small Pieces Loosely Joined](http://www.mysociety.org/2012/07/04/mysocietys-components-strategy-our-take-on-small-pieces-loosely-joined/).

## What is the Life Cycle for an instance?

If you start a PopIt site and it becomes a huge success then we expect that you may leave our hosting platform. And we regard this as a good thing. 

At the start you’ll just have the desire to run a transparency site. You may or may not have some data that you’ve already gathered. You create a PopIt site and start to enter in the details you have. 

You then share your site with others and they start to suggest details to add, like missing phone numbers or people. You start to give some of these people user accounts so that they can edit the data directly. Others start to build things using your data which is available over an API, which means that more people suggest new data and corrections.

You now have a site with data in, and a small community of people who are helping to maintain it. Perhaps at this point you decide that you’d like your own site so you create one. You access all the data via the PopIt API and use the PopIt web interface to edit and maintain it. This is much easier than creating a whole site from scratch.

Now that you have your own site you want to add more data that PopIt does not support. You continue to maintain some of the data through the PopIt web interface, but some additional data you provide by writing it using the API. Perhaps to create other data-stores that you access through an API.

You’d like your site to be faster, so you move the data and code onto your own server by installing the PopIt code base and us sending you your database.

Finally you’ve made so many changes to the data that you’d rather talk to the database direct - you stop using the PopIt API completely and access the database directly. Perhaps you still run the PopIt code though - so that others can access your data through the API.

We don’t expect all sites to take all the steps above - many will not need to go all the way to fulfil their aims. But if you need to you can - there is no lock-in at all. Our intention is that there should be minimal barriers to getting started and making progress.

## Why both hosted and local versions?

Hosted so that it is easy to start a transparency project without any technical obstacles. Local so that you’re never locked in to us or our hosting.

## Why are there two versions of every page?

One, the web page, is for humans and search engines. The other, the API output, is for code - be that other websites or mobile apps or something else.

## How many ways are there going to be to put data into my PopIt instance?

There are several ways to enter data listed below.

### At the start

You can import existing data that you may have as a spreadsheet using the migration tool. This will quickly let you populate your instance. A step by step guide will help you prepare your data, upload it into PopIt and assign it to the right fields.

There are also pre-prepared spreadsheet templates that you can use and the data will be loaded cleanly.

### Ongoing maintenance

You can also enter and edit all the data over the web interface. This will probably be used for corrections and new data as it becomes available. The web pages are designed so that changing a single detail is fast and easy - there is no separate admin interface to learn.

### Programmatically

If you have technical skills the API can be used to write data directly in from code. If you are gathering data by screen scraping other sites this is probably what you’ll use. With this there is no limit to the edits you can make, and you can add any extra data that you need for your particular scenario.

### Via the community

We want visitors to your site to feel that they can help. When they spot errors or omissions they’ll be able to easily suggest corrections to you and you’ll be able to easily decide wether to accept them or reject them.

### Directly via the database

If you run a local copy of PopIt you can also access the database directly. We suspect that you’ll probably prefer going via the API, but this option is available to you if you need it.

## How many ways are there going to be to get data out of my PopIt instance?

Each instance has a website that will present the data in a simple but elegant way. This will allow you to share your data with others, and for them to find it through search engines.

All the data will also be available over the API so that others can build applications that use it.

## How are we going to handle ambiguous and incomplete data?

People and organisations often have several names. PopIt lets you store them all one one entry in the database to avoid duplicates. You can add a comment to each as well to clarify what it is.

Dates are often incomplete - for example you might only know the year that someone was born or started a job. Or a span of several years when they first joined a political party. PopIt can handle dates being uncertain is this way.

Often very few details are known at the start. PopIt only requires a name to create a record so it is very easy to create entries and then fill them in later when more details are known about them. This closely matches the way that data tends to be found - you don’t get all the details for one person but rather tend to get little bits of information on lots of people - for example a phone directory.


## What about data on other sites - like Wikipedia

We want to make it really easy to link out to other bits of data on the web. For both people and organisations it is easy to add links to other sites.

This would also be a good way to store some other forms of information - such as an organisation's company number. Rather than storing just the number (eg `05798215`) you could store a link to the company details page which would provide much more information: http://opencorporates.com/companies/gb/05798215


## What are we going to do about permissions?

Each instance will have at least one owner and possibly several other users. The following user levels will be available (each one building on the permissions available to the one below):

### Guest / Anonymous

This is anyone who just visits the site. They don’t need to sign in. They can see all public data and leave feedback.

### Contributor (bad name - need something better)

Same as guest but have created a login. They can contribute suggested changes to the data that will be reviewed before being applied.

### Editor

Can edit the data, which includes applying suggested changes.

### Manager

Can edit users levels (manager level and below). Can see user details (email addresses etc).

### Owner

Owns the instance. Can add/delete other owners. Can delete the instance. There must always be one owner, the last one can not be deleted without deleting the instance. By default the owner is the person who created the instance. Need to have a verified email address so we can contact them easily.

Access to the API will be governed by this permission structure too - with everyone having read access but only editors and above being able to write data.


## What’s our approach to identifiers?

PopIt uses URLs as identifiers. This is true for objects stored inside popit as well as links to other data on the web or in other components. By using urls it is possible to easily link together different systems.

We also present all our internal identifiers as URLs so that other systems can easily access the data.


## What we have got working so far?

* You can create a new hosted instance and use it as you see fit
* All data you add is public, on nice simple web pages
* You can add people and their details to your own PopIt instance
* You can add basic details on organisations that people work(ed) for
* You can add casic positions people held with those organisations
* You can use the API (read and write).
* You can upload pictures of the people and image proxy
* You can search for names of people in an instance
* You can use the Python and PHP bindings to the API that we’ve written

## What hasn’t been built/finished yet?

* Users, user levels and third party auth
* Date storage and handling
* Editing on website done through API
* Migration tool still has rough edges
* Feedback and suggested corrections
* Versioning of the data stored
* More complete searching of all the data
* Nicer list pages with pagination
* Complete documentation
* More language bindings to the API
* Image upload via API
* Storing places (as strings or MapIt urls)
* Schemas not presented well as a reference for others.