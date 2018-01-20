Getting data in wptools centers on request "actions". We make API requests to get data, and then we assign values from the data to select [data members](Data-captured). Most actions map to a ``get_{action}`` method. All request actions are [cached](https://github.com/siznax/wptools/wiki/Caching) to prevent requests for the same data.

* [Page actions](#page-actions)
* [Category actions](#category-actions)
* [Site actions](#site-actions)
* [User-agent](#user-agent)


## Page actions

| Action    | Method          | Description |
| --------- | --------------- | ----------- |
| *         | get()           | some mix of all actions below |
| imageinfo | get_imageinfo() | Mediawiki [API:Imageinfo](https://www.mediawiki.org/wiki/API:Imageinfo) request for image info |
| labels    | get_labels()    | Wikidata:API [action=wbgetentities](https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities) request for entity labels |
| parse     | get_parse()     | MediaWiki:API [action=parse](https://en.wikipedia.org/w/api.php?action=help&modules=parse) request for parsetree/infobox data |
| query     | get_query()     | MediaWiki:API [action=query](https://en.wikipedia.org/w/api.php?action=help&modules=query) request for extracts, image, etc. |
| querymore | get_more()      | MediaWiki:API [action=query](https://en.wikipedia.org/w/api.php?action=help&modules=query) request for files, categories, views, etc. |
| random    | get_random()    | Mediawiki [API:Random](https://www.mediawiki.org/wiki/API:Random) for random page |
| restbase  | get_restbase()  | RESTBase [/page/](https://en.wikipedia.org/api/rest_v1/) requests for page content |
| wikidata  | get_wikidata()  | Wikidata:API [action=wbgetentities](https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities) for page wikidata |

### page.cache

```
page.cache
{
  imageinfo: {query, response, info},
  labels:    {query, response, info},
  parse:     {query, response, info},
  query:     {query, response, info},
  querymore: {query, response, info},
  restbase:  {query, response, info},
  wikidata:  {query, response, info}
}
```

## Category actions

| Action          | Method        | Description |
| --------------- | ------------- | ----------- |
| categorymembers | get_members() | Mediawiki [API:Categorymembers](https://www.mediawiki.org/wiki/API:Categorymembers) for category members |
| random:14       | get_random()  | Mediawiki [API:Random](https://www.mediawiki.org/wiki/API:Random) for random category (ns=14) |

### category.cache

```
category.cache
{
  category: {query, response, info},
  category: {query, response, info},
}
```


## Site actions

| Action       | Method      | Description |
| ------------ | ----------- | ----------- |
| siteinfo     | get_info()  | Mediawiki [API:Siteinfo](https://www.mediawiki.org/wiki/API:Siteinfo) and [Extension:PageViewInfo](https://www.mediawiki.org/wiki/Extension:PageViewInfo) for site info |
| sitematrix   | get_sites() | Wikimedia Commons [Extension:SiteMatrix](https://www.mediawiki.org/wiki/Extension:SiteMatrix) for sitematrix and a randomly selected site |
| sitevisitors | get_info()  | Mediawiki [Extension:PageViewInfo](https://www.mediawiki.org/wiki/Extension:PageViewInfo) for sitewide unique visitors |

### site.cache

```
site.cache
{
  siteinfo:     {query, response, info},
  sitematrix:   {query, response, info},
  sitevisitors: {query, response, info}
}
```

## User-agent

The ``wptools`` [user-agent](https://meta.wikimedia.org/wiki/User-Agent_policy) will look like this:

```
wptools/<version> (https://github.com/siznax/wptools) <libs>
```
