Getting data in wptools centers on request "actions". We make API requests to get data, and then we assign values from the data to selected "data" attribute members. Most actions map to a ``get_{action}`` method that attempts to get as much information as possible through that API entry point. We cache the end-to-end query data (``request`` URL, HTTP response metadata or ``info``, and the full ``response``) in the ``cache`` attribute of each object. There is typically far more information in the cached response than what is exposed by listing page data with the core ``show()`` method.

### Page actions

The methods below are made available to a ``page`` object by the [core](https://github.com/siznax/wptools/blob/master/wptools/core.py) module. 
The [fetch](https://github.com/siznax/wptools/blob/master/wptools/fetch.py) module ultimately forms these requests and executes them.


| Action    | [Method](https://github.com/siznax/wptools/wiki/Methods) | Description |
| --------- | ------------- | ----------- |
| claims    | get_claims    | Wikidata:API [action=wbgetentities](https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities) request for Q entity labels |
| imageinfo | get_imageinfo | Mediawiki [API:Imageinfo](https://www.mediawiki.org/wiki/API:Imageinfo) request for image info |
| parse     | get_parse     | MediaWiki:API [action=parse](https://en.wikipedia.org/w/api.php?action=help&modules=parse) request for parsetree/infobox data |
| query     | get_query     | MediaWiki:API [action=query](https://en.wikipedia.org/w/api.php?action=help&modules=query) request for extracts, image files, etc. |
| rest      | get_rest      | RESTBase [/page/](https://en.wikipedia.org/api/rest_v1/) requests for page content |
| wikidata  | get_wikidata  | Wikidata:API [action=wbgetentities](https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities) for page wikidata |

### Category actions

### Site actions

