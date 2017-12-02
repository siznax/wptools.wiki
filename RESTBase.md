RESTBase offers a subset of MediaWiki API functions at much higher performance. It is used by the Mediawiki Foundation for high-volume activities. Wptools provides access to most ``/page`` entry points to the RESTBase API <https://en.wikipedia.org/api/rest_v1/>. Calling ``get_rest()`` without any arguments will print available ``/page`` entry points to stderr:

```python
>>> page.get_restbase()
en.wikipedia.org (restbase) /page/
RESTBase /page/ entry points: [u'data-parsoid', u'graph', u'html', u'mobile-sections', u'mobile-sections-lead', u'mobile-sections-remaining', u'pdf', u'random', u'related', u'revision', u'segments', u'summary', u'title', u'wikitext']
```

RESTBase ``/page`` entry points that require only a title will yield a useful result. RESTBase is still evolving, so we only populate selected page [attributes](https://github.com/siznax/wptools/wiki/Attributes). For example, ``/page/summary``:

```python
>>> page = wptools.page('Mount Everest')
>>> page.get_restbase('/page/summary')
Mount_Everest (en)
{
  lang: en
  title: Mount_Everest
}
en.wikipedia.org (rest) /page/summary/Mount_Everest
Mount_Everest (en)
{
  cache: <dict(1)> {rest}
  description: <str(144)> Earth's highest mountain, with a peak at 8...
  endpoint: /page/summary/Mount_Everest
  exhtml: <str(467)> <p><b>Mount Everest</b>, also known in Nepali a...
  exrest: <str(443)> Mount Everest, also known in Nepali as Sagarmāt...
  images: <list(2)>
  lang: en
  pageid: 42179
  title: Mount_Everest
  url: https://en.wikipedia.org/wiki/Mount_Everest
  url_raw: https://en.wikipedia.org/wiki/Mount_Everest?action=raw
}
```

See the ``get_restbase()`` [method](https://github.com/siznax/wptools/wiki/Methods) for details.
