**This page is out of date. If you are feeling adventurous, read the [API code](https://github.com/mysociety/popit/blob/master/lib/apps/api/api_v1.js). You can also learn the API by reading the code for the [Python and PHP API clients](https://github.com/mysociety/popit#api-bindings).**

## REST API

There is lots of good writing on APIs that we should refer to and ensure that we don’t make any silly mistakes.

Initially only handle GETs as it will be readonly and only return JSON:

### Request

    GET http://foobar.popitdomain.org/api/v1/person/12345

### Response

Please excuse the sloppy JSON:

    {
      result: {
        id: ‘12345’,
        _type: ‘person’,
        names: [
          { type: 'name', value: 'Jed Bartlet', is_main: true, }, 
          { type: 'name', value: 'Josiah Edward "Jed" Bartlet', is_main: false, }, 
        ],
        profile: {
          date_of_birth: '...',
        },
        contacts: [
          { type: ‘mobile’, value: ‘01234 567 890’, comment: ‘blah blah’ },
          …
        ],
      },
      additional_urls: {
        edit: ‘http://foobar.popitdomain.org/person/12345/edit’,
        positions: ‘http://foobar.popitdomain.org/api/v1/position/?person_id=12345’,
      },
      license: {
        name: ‘Creative Commons Attribution-ShareAlike 3.0 unported’,
        short_name: ‘CC BY-SA 3.0’,
        url: ‘http://creativecommons.org/licenses/by-sa/3.0/’,
      },
      generated: ‘1234567890’,
    }

Embed in the response additional data that might be useful - for example full urls to other related requests and utility urls (eg edit page), the site license etc.

The actual results of the request should be in a distinct chunk so that it is easy to separate out and work with. Within the result the data should be organised in nested sections like ‘contacts’ etc. Possibly there should be no data in the top level of the result.

### Notes

* could set a sharing license for the whole site that is applied to the data
* allow callback wrapping
* include a timestamp for when the response was last generated, might be useful if we apply long caching
* how to handle images - should we provide url to several predefined sizes or to * a url that can then have a size parameter added to it?
* We should consider the API to be used by anyone, not just the site owners. Perhaps a pay-for feature would be to put auth on the API?
* Have ‘complete’ and ‘partial’ responses - eg requesting a single person would give you their complete response. Requesting all the people to hold a certain position would give you their partial response. Also when requesting a position it could embed the person and organisation partial responses to save another two requests. Might not be sensible to embed all the related positions in a person or org response - eg MP position would include a position array that is hundreds of items long.
* might need some form of pagination for the list responses.
* Would be nice if the simple web site we produce mapped neatly to the REST API.
* should embed a version number in the API so that we can support legacy requests

## Native API

This would be written in the target language and would use the REST API. It would present the data in a way that is suitable for the language being used. It could introduce utility methods that make working with it easier. A Python example:

    joe = popit.Person.find(id=12345)
    print joe.name
    for pos in joe.positions:
      print pos.organisation.name

Native APIs should also allow for things like caching, but that is up to the API author to implement in a way that makes sense.