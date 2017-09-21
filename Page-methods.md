Get help on page methods like this:

```python
>>> help(wptools.page)
```
```
get(self, show=True, proxy=None, timeout=0)
    Make Mediawiki, RESTBase, and Wikidata requests for page data
    some sequence of:
    - get_parse()
    - get_query()
    - get_restbase()
    - get_wikidata()

get_imageinfo(self, show=True, proxy=None, timeout=0)
    GET MediaWiki request for API:Imageinfo

    https://www.mediawiki.org/wiki/API:Imageinfo

    Required {data}:
    - image: <list> member (<dict>) with 'file' and not 'url'

    Optional arguments:
    - [show]: <bool> echo page data if true
    - [proxy]: <str> use this HTTP proxy
    - [timeout]: <int> timeout in seconds (0=wait forever)

    Data captured:
    - image: <list> member (<dict>) image URLs, sizes, etc.

get_more(self, show=True, proxy=None, timeout=0)
    Calls get_querymore() Is for convenience. You like.

get_parse(self, show=True, proxy=None, timeout=0)
    GET MediaWiki:API action=parse request

    https://en.wikipedia.org/w/api.php?action=help&modules=parse

    Required {params}: title OR pageid
    - title: <str> article title
    - pageid: <int> Wikipedia database ID

    Optional arguments:
    - [show]: <bool> echo page data if true
    - [proxy]: <str> use this HTTP proxy
    - [timeout]: <int> timeout in seconds (0=wait forever)

    Data captured:
    - image: <dict> {parse-image, parse-cover}
    - infobox: <dict> Infobox data as python dictionary
    - links: <list> interwiki links (iwlinks)
    - pageid: <int> Wikipedia database ID
    - parsetree: <str> XML parse tree
    - wikibase: <str> Wikidata entity ID or wikidata URL
    - wikitext: <str> raw wikitext URL

get_query(self, show=True, proxy=None, timeout=0)
    GET MediaWiki:API action=query selected data

    https://en.wikipedia.org/w/api.php?action=help&modules=query

    Required {params}: title OR pageid
    - title: <str> article title
    - pageid: <int> Wikipedia database ID

    Optional arguments:
    - [show]: <bool> echo page data if true
    - [proxy]: <str> use this HTTP proxy
    - [timeout]: <int> timeout in seconds (0=wait forever)

    Data captured:
    - description: <str> Wikidata description (via pageterms)
    - extext: <str> plain text (Markdown) extract
    - extract: <str> HTML extract from Extension:TextExtract
    - image: <dict> {query-pageimage, query-thumbnail}
    - label: <str> Wikidata label (via pageterms)
    - modified (page): <str> ISO8601 date and time
    - pageid: <int> Wikipedia database ID
    - random: <str> a random article title with every request!
    - url: <str> the canonical wiki URL
    - url_raw: <str> ostensible raw wikitext URL
    - watchers: <int> number of people watching this page

get_querymore(self, show=True, proxy=None, timeout=0)
    GET MediaWiki:API action=query for MORE data
    A much more expensive (slower!) query for popular pages

    https://en.wikipedia.org/w/api.php?action=help&modules=query

    Required {params}: title OR pageid
    - title: <str> article title
    - pageid: <int> Wikipedia database ID

    Optional arguments:
    - [show]: <bool> echo page data if true
    - [proxy]: <str> use this HTTP proxy
    - [timeout]: <int> timeout in seconds (0=wait forever)

    Data captured:
    - categories: <list> list of categories used on the page
    - contributors: <int> total number of contributors
    - files: <list> list of files contained in the page
    - languages: <int> number of wiki languages having this page
    - views: <int> average daily page views over past 60 days

get_random(self, show=True, proxy=None, timeout=0)
    GET MediaWiki:API (action=query) list=random

    https://www.mediawiki.org/wiki/API:Random

    Required {params}: None

    Optional arguments:
    - [show]: <bool> echo page data if true
    - [proxy]: <str> use this HTTP proxy
    - [timeout]: <int> timeout in seconds (0=wait forever)

    Data captured:
    - pageid: <int> Wikipedia database ID
    - title: <str> article title

pageimage(self, token=None)
    returns first pageimage info with kind containing token
    or list of pageimage kinds
```

Methods inherited from `wptools.restbase`:

```
get_restbase(self, endpoint=None, show=True, proxy=None, timeout=0)
    GET RESTBase /page/ endpoints needing only {title}

    https://en.wikipedia.org/api/rest_v1/

    for example:
        /page/html/{title}
        /page/summary/{title}
        /page/mobile-sections-lead/{title}

    Required {params}: None
    Without arguments, lists RESTBase /page/ entry points

    Optional {params}:
    - [title]: <str> Mediawiki page title, file, category, etc.
    - [endpoint]: the RESTBase entry point (default=/page/)
    - [lang]: <str> Mediawiki language code (default=en)

    Optional arguments:
    - [endpoint]: the RESTBase entry point (default=/page/)
    - [show]: <bool> echo page data if true
    - [proxy]: <str> use this HTTP proxy
    - [timeout]: <int> timeout in seconds (0=wait forever)

    Data captured:
    - exhtml: <str> "extract_html" from /page/summary
    - exrest: <str> "extract" from /page/summary
    - html: <str> from /page/html
    - image: <dict> {rest-image, rest-thumb}
    - lead: <str> section[0] from /page/mobile-sections-lead
    - modified (page): <str> ISO8601 date and time
    - title: <str> the article title
    - url: <str> the canonical wiki URL
    - url_raw: <str> probable raw wikitext URL
    - wikibase: <str> Wikidata item ID
    - wikidata_url: <str> Wikidata URL
```

Methods inherited from `wptools.wikidata`:

```
get_claims(self, show=True, proxy=None, timeout=0)
    GET Wikidata:API (action=wbgetentities) claims labels

    https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities

    Required {data}: claims
    e.g. claims: {'Q298': 'country'}

    Data captured:
    e.g. wikidata: {'country': 'Chile'}

    Use wikidata.get_wikidata() to populate data['claims']

get_wikidata(self, show=True, proxy=None, timeout=0)
    GET Wikidata:API (action=wbgetentities) wikidata

    https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities

    Required {params}: title OR wikibase
    - title: <str> Mediawiki page title, file, category, etc.
    - wikibase: <str> Wikidata item ID

    Optional {params}:
    - [lang]: <str> Mediawiki language code (default='en')
    - [variant]: <str> Mediawiki language variant

    Optional arguments:
    - [show]: <bool> echo page data if true
    - [proxy]: <str> use this HTTP proxy
    - [timeout]: <int> timeout in seconds (0=wait forever)

    Data captured:
    - aliases: <list> list of "also known as"
    - claims: <dict> Wikidata claims (see get_claims())
    - description: <str> Wikidata description
    - image: <dict> {wikidata-image} Wikidata Property:P18
    - label: <str> Wikidata label
    - modified (wikidata): <str> ISO8601 date and time
    - pageid: <int> Wikipedia database ID
    - properties: <dict> Wikidata properties
    - title: <str> article title
    - what: <str> Wikidata Property:P31 "instance of"
    - wikibase: <str> Wikidata item ID
    - wikidata: <dict> resolved Wikidata properties
    - wikidata_url: <str> Wikidata URL

update_labels(self, labels)
    Update wikidata property labels to capture
```
