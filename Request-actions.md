Getting data in wptools centers on request "actions". We make API requests to get data, and then we assign values from the data to select [data members](Data-captured). Most actions map to a ``get_{action}`` method that attempts to get as much information as possible through that API entry point.

### Page actions

| Action    | [Method](https://github.com/siznax/wptools/wiki/Methods) | Description |
| --------- | ------------- | ----------- |
| *         | get           | some mix of all actions below |
| claims    | get_claims    | Wikidata:API [action=wbgetentities](https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities) request for Q entity labels |
| imageinfo | get_imageinfo | Mediawiki [API:Imageinfo](https://www.mediawiki.org/wiki/API:Imageinfo) request for image info |
| parse     | get_parse     | MediaWiki:API [action=parse](https://en.wikipedia.org/w/api.php?action=help&modules=parse) request for parsetree/infobox data |
| query     | get_query     | MediaWiki:API [action=query](https://en.wikipedia.org/w/api.php?action=help&modules=query) request for extracts, image files, etc. |
| random    | get_random    | Mediawiki [API:Random](https://www.mediawiki.org/wiki/API:Random) for random page |
| rest      | get_restbase  | RESTBase [/page/](https://en.wikipedia.org/api/rest_v1/) requests for page content |
| wikidata  | get_wikidata  | Wikidata:API [action=wbgetentities](https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities) for page wikidata |

### Category actions

| Action    | [Method](https://github.com/siznax/wptools/wiki/Methods) | Description |
| --------- | ------------- | ----------- |
| categorymembers | get_members | Mediawiki [API:Categorymembers](https://www.mediawiki.org/wiki/API:Categorymembers) for category members |
| random:14  | get_random   | Mediawiki [API:Random](https://www.mediawiki.org/wiki/API:Random) for random category (ns=14) |

### Site actions

| Action     | [Method](https://github.com/siznax/wptools/wiki/Methods) | Description |
| ---------- | ------------- | ----------- |
| siteinfo   | get_info      | Mediawiki [API:Siteinfo](https://www.mediawiki.org/wiki/API:Siteinfo) and [Extension:PageViewInfo](https://www.mediawiki.org/wiki/Extension:PageViewInfo) for site info |
| sitematrix | get_sites     | Wikimedia Commons [Extension:SiteMatrix](https://www.mediawiki.org/wiki/Extension:SiteMatrix) for sitematrix |
| siteviews  | get_info      | Mediawiki [Extension:PageViewInfo](https://www.mediawiki.org/wiki/Extension:PageViewInfo) for sitewide unique visitors |

We cache the end-to-end query data (``request`` URL, HTTP response metadata or ``info``, and the full ``response``) in the ``cache`` attribute of each object. There is typically far more information in the cached response than what is exposed by listing page data with the core ``show()`` method.