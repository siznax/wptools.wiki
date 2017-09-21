* [Page methods](Page-methods)
* [Category methods](Category-methods)
* [Site methods](Site-methods)

`WPTools` (core) provides the following methods:

```
info(self, action=None)
    returns cached request info for given action,
    or list of cached actions

query(self, action=None)
    returns cached query string (without &format=json) for given action,
    or list of cached actions

response(self, action=None)
    returns cached response (as dict) for given action,
    or list of cached actions

show(self)
    Pretty-print instance data
```

Inherited method examples:

```python
>>> page.info()
['imageinfo', 'restbase', 'parse', 'wikidata', 'claims', 'query']
```

```python
>>> cat.query('category')
'https://en.wikipedia.org/w/api.php?action=query&formatversion=2&list=categorymembers&cmlimit=500&cmtitle=Category%3AWikipedia_information_pages'
```

```python
>>> site.show()
In [9]: site.show()
Wikipedia (en) data
{
  activeusers: 127,990
  admins: 1,248
  articles: 5,480,201
  edits: 910,960,879
  images: 854,968
  info: <dict(49)> invalidusernamechars, phpversion, imagewhitelis...
  jobs: 192,951
  mostviewed: <list(500)> {u'count': 18934355, u'ns': 0, u'title':...
  pages: 43,135,087
  queued-massmessages: 0
  random: https://af.wikibooks.org
  site: enwiki
  sites: <list(741)> https://pt.wikipedia.org, https://pt.wiktiona...
  siteviews: 237,147,355
  users: 31,810,626
  visitors: 63,621,999
}
```