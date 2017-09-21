Simply import wptools to get started.

```python
>>> import wptools
```

You can instantiate one of the following:

* [Page object](Page-object) to get info about a Mediawiki page
* [Category object](Category-object) to get info about Mediawiki categories
* [Site object](Site-object) to get Wikimedia site info


The optional flags and arguments below work for `page`, `category`, and `site` objects.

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