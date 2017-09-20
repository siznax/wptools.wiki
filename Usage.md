Simply import wptools to get started.

```python
>>> import wptools
```

You can instantiate one of the following:

* [Page object](Page-object) to get info about a Mediawiki page
* [Category object](Category-object) to get info about Mediawiki categories
* [Site object](Site-object) to get Wikimedia site info

The following apply to all wptools objects...

Object data echoes automatically. You can turn that off with ``silent=True``:

```python
>>> page = wptools.page(silent=True)
```

HTTP request/response details echo to _stderr_ with ``verbose=True``:

```python
>>> page = wptools.page(verbose=True)
```

All [request actions](Request-actions) support setting ``proxy`` and ``timeout`` (in seconds):

```python
>>> page.get(proxy='http://example.com:80', timeout=5)
```

You can skip [request actions](Request-actions) using ``skip``:

```python
>>> page = wptools.page(skip=['claims', 'imageinfo'])
```

All [request actions](Request-actions) are cached:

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
```
```
category.cache
{
  category:     {query, response, info},
}
```
```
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
