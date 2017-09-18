Simply import wptools to get started.

```python
>>> import wptools
```

You can instantiate one of the following:

* [Page object](Page-object) — get info about a Mediawiki page
* [Category object](Category-object) - get info about Mediawiki categories
* [Site object](Site-object) - get Wikimedia site data

The following apply to all wptools objects...

Object data echoes automatically. You can turn that off with ``silent=True``:

```python
>>> wptools.page(silent=True)
```

Request details echo to _stderr_ with ``verbose=True``:

```python
>>> wptools.page(verbose=True)
```

All entry points support setting ``proxy`` and ``timeout`` (in seconds):

```python
>>> page.get(proxy='http://example.com:80', timeout=5)
```

You can skip requests using the ``skip`` attribute:

```python
>>> wptools.page(skip=['claims', 'imageinfo']
```

All request [actions](https://github.com/siznax/wptools/wiki/Actions) are cached:

```
page.cache
{
  claims:       {query, response, info},
  imageinfo:    {query, response, info},
  parse:        {query, response, info},
  query:        {query, response, info},
  rest:         {query, response, info},
  wikidata:     {query, response, info}
}

category.cache
{
  category:     {query, response, info},
}

site.cache
{
  siteinfo:     {query, response, info},
  sitematrix:   {query, response, info},
  sitevisitors: {query, response, info}
}
```

The ``wptools`` [user-agent](https://meta.wikimedia.org/wiki/User-Agent_policy) will look like this:

```
wptools/<version> (https://github.com/siznax/wptools) <libs>
```
