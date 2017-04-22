Get help on instance methods like this:

```python
>>> help(wptools.core)
>>> help(<instance>)
```

**get** (self, show=True, proxy=None, timeout=0)

> make all requests necessary to populate all the things.
> some sequence of:
> 
> - get_query()
> - get_parse()
> - get_wikidata()

**get_claims** (self, show=True, proxy=None, timeout=0)

> Wikidata:API [action=wbgetentities](https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities) for labels of claims
> 
> - e.g. {'Q298': 'country'} resolves to {'country': 'Chile'}
> - use get_wikidata() to populate claims

**get_imageinfo** (self, show=True, proxy=None, timeout=0)

> MediaWiki request for [API:Imageinfo](https://www.mediawiki.org/wiki/API:Imageinfo)
> 
> - images: <dict> updates image URLs, sizes, etc.

**get_parse** (self, show=True, proxy=None, timeout=0)

> MediaWiki:API [action=parse](https://en.wikipedia.org/w/api.php?action=help&modules=parse) request for:
> 
> - images: <dict> {parse-image, parse-cover}
> - infobox: <dict> Infobox_ data as python dictionary
> - links: <list> interwiki links ([iwlinks](https://www.mediawiki.org/wiki/API:Iwlinks))
> - pageid: <int> MediaWiki database ID
> - parsetree: <str> [XML parse tree](https://www.mediawiki.org/wiki/User:Kephir/XML_parse_tree)
> - wikibase: <str> Wikidata [entity ID](https://www.wikidata.org/wiki/Wikidata:Glossary#Entities.2C_items.2C_properties_and_queries) or wikidata URL
> - wikitext: <str> raw wikitext URL

**get_query** (self, show=True, proxy=None, timeout=0)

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

**get_random** (self, show=True, proxy=None, timeout=0)

> MediaWiki:API `action=query`_ request for:
> 
> - pageid: <int> MediaWiki database ID
> - title: <str> article title

**get_rest** (self, show=True, proxy=None, timeout=0)

> [RESTBase](https://www.mediawiki.org/wiki/RESTBase) ``/page/mobile-text/`` request for:
> 
> - description: <str> apparently, Wikidata description
> - exhtml: <str> HTML extract from RESTBase (includes wikilinks)
> - images: <dict> {rest-image, rest-thumb}
> - lead: <str> encyclopedia-like [lead section](https://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style/Lead_section)
> - modified (page): <str> ISO8601 date and time
> - url: <str> the canonical wiki URL
> - url_raw: <str> ostensible raw wikitext URL

**get_wikidata** (self, show=True, proxy=None, timeout=0)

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

**image** (self, token)

> returns first image info with kind containing token (e.g. 'thumb')

**info** (self, action=None)

> returns cached query info for given action,
> or list of cached actions

**query** (self, action=None)

> returns cached query (without &format=json) for given action,
> or list of cached actions

**response** (self, action=None)

> returns cached query response (as dict) for given action,
> or list of cached actions

**show** (self)

> pretty-print instance attributes

**update_wikiprops** (self, props)

>updates WIKIPROPS dict with props
