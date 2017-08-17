* [Page methods](#page-methods)
* [Category methods](#category-methods)

### Page methods

See [usage](https://github.com/siznax/wptools/wiki/Usage) for instantiation details.

```python
>>> page = wptools.page()
```

Get help on instance methods like this:

```python
>>> help(page)
>>> help(page.get)
```

The methods below are available to the ``page`` object.

page.**get**(self, show=True, proxy=None, timeout=0)

> make all requests necessary to populate most the things.
> some sequence of:
> 
> - get_query()
> - get_parse()
> - get_wikidata()

page.**get_claims**(self, show=True, proxy=None, timeout=0)

> Wikidata:API [action=wbgetentities](https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities) for labels of claims
> 
> - e.g. {'Q298': 'country'} resolves to {'country': 'Chile'}
> - use get_wikidata() to populate claims

page.**get_imageinfo**(self, show=True, proxy=None, timeout=0)

> MediaWiki request for [API:Imageinfo](https://www.mediawiki.org/wiki/API:Imageinfo)
> 
> - images: <dict> updates image URLs, sizes, etc.

page.**get_parse**(self, show=True, proxy=None, timeout=0)

> MediaWiki:API [action=parse](https://en.wikipedia.org/w/api.php?action=help&modules=parse) request for:
> 
> - images: <dict> {parse-image, parse-cover}
> - infobox: <dict> Infobox_ data as python dictionary
> - links: <list> interwiki links ([iwlinks](https://www.mediawiki.org/wiki/API:Iwlinks))
> - pageid: <int> MediaWiki database ID
> - parsetree: <str> [XML parse tree](https://www.mediawiki.org/wiki/User:Kephir/XML_parse_tree)
> - wikibase: <str> Wikidata [entity ID](https://www.wikidata.org/wiki/Wikidata:Glossary#Entities.2C_items.2C_properties_and_queries) or wikidata URL
> - wikitext: <str> raw wikitext URL

page.**get_query**(self, show=True, proxy=None, timeout=0)

> MediaWiki:API [action=query](https://en.wikipedia.org/w/api.php?action=help&modules=query) request for:
> 
> - description: <str> Wikidata description (via pageterms)
> - extext: <str> plain text ([Markdown](https://en.wikipedia.org/wiki/Markdown)) extract
> - extract: <str> HTML extract via [Extension:TextExtract](https://www.mediawiki.org/wiki/Extension:TextExtracts)
> - images: <dict> {query-pageimage, query-thumbnail}
> - label: <str> Wikidata label (via pageterms)
> - modified (page): <str> ISO8601 date and time
> - pageid: <int> MediaWiki database ID
> - random: <str> a random article title with every request!
> - url: <str> the canonical wiki URL
> - url_raw: <str> ostensible raw wikitext URL

page.**get_random**(self, show=True, proxy=None, timeout=0)

> MediaWiki:API `action=query`_ request for:
> 
> - pageid: <int> MediaWiki database ID
> - title: <str> article title

page.**get_rest**(self, endpoint=None, show=True, proxy=None, timeout=0)

> [RESTBase](https://www.mediawiki.org/wiki/RESTBase) /page endpoints needing only {title}    
> for example:    
> - /page/html    
> - /page/summary    
> - /page/mobile-sections-lead    
> 
> Arguments:
> - endpoint: the RESTBase entry point
> 
> Without arguments, lists RESTBase /page/ entry points
> 
> Attributes affected:
> - exhtml: <str> "extract_html" from /page/summary
> - exrest: <str> "extract" from /page/summary
> - html: <str> from /page/html
> - images: <dict> {rest-image, rest-thumb}
> - lead: <str> section[0] from /page/mobile-sections-lead
> - modified (page): <str> ISO8601 date and time
> - title: <str> the article title
> - url: <str> the canonical wiki URL
> - url_raw: <str> probable raw wikitext URL
> - wikibase: <str> Wikidata item ID
> - wikidata_url: <str> Wikidata URL
> 
> See https://en.wikipedia.org/api/rest_v1/

page.**get_wikidata**(self, show=True, proxy=None, timeout=0)

> Wikidata:API [action=wbgetentities](https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities) request for:
> 
> - claims: <dict> Wikidata claims (to be resolved)
> - description: <str> Wikidata description
> - images: <dict> {wikidata-image} Wikidata [Property:P18](https://www.wikidata.org/wiki/Property:P18)
> - label: <str> Wikidata label
> - modified (wikidata): <str> ISO8601 date and time
> - props: <dict> Wikidata properties
> - what: <str> Wikidata [Property:P31](https://www.wikidata.org/wiki/Property:P31) "instance of"
> - wikibase: <str> Wikidata item ID
> - wikidata: <dict> resolved Wikidata properties
> - wikidata_url: <str> Wikidata URL

page.**image**(self, token)

> returns first image info with kind containing token (e.g. 'thumb')

page.**info**(self, action=None)

> returns cached query info for given action,
> or list of cached actions

page.**query**(self, action=None)

> returns cached query (without &format=json) for given action,
> or list of cached actions

page.**response**(self, action=None)

> returns cached query response (as dict) for given action,
> or list of cached actions

page.**show**(self)

> pretty-print instance attributes

page.**update_wikiprops**(self, props)

>updates WIKIPROPS dict with props <dict>


### Category methods

You can enumerate category members with via ``wptools.cat`` with a category title or pageid.

```python
>>> cat = wtpools.cat('Category:Book censorship')
>>> cat = wptools.cat(pageid=34830764)
```

The methods below are available to the ``category`` object.

category.**get_members**(self, show=True, proxy=None, timeout=0)

> Mediawiki:API (action=query) for category members
>
> Arguments:
> - proxy: <str> use this HTTP proxy
> - show: <bool> echo category attributes if True
> - timeout: <int> seconds to wait before timeout
>
> Attributes affected:
> - members: <list> category members [{ns, pageid, title}]
>
> See also
>   https://www.mediawiki.org/wiki/API:Categorymembers


