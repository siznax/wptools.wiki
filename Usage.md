Simply import wptools to get started.

```python
>>> import wptools
```

## page

The simplest way to begin is with a title:

```python
>>> flannery = wptools.page("Flannery O'Connor")
Flannery_O'Connor (en)
{
  lang: en
  title: Flannery_O'Connor
}
```

The default [language](https://github.com/siznax/wptools/wiki/Language-Codes) is 'en' (English):

```python
>>> toshiko = wptools.page('穐吉敏子')
穐吉敏子 (en)
{
  lang: en
  title: 穐吉敏子
}
```

If you specify only *lang*, you get a random article in that language:

```python
>>> tubman = wptools.page(lang='zh')
zh.wikipedia.org (random) 🍰
哈莉特·塔布曼 (zh)
{
  lang: zh
  pageid: 211070
  title: 哈莉特·塔布曼
}
```

Leaving off arguments invokes a [random lookup](https://www.mediawiki.org/wiki/API:Random) in English:

```python
>>> page = wptools.page()
en.wikipedia.org (random) 🍜
Sylvia_Rivera (en)
{
  lang: en
  pageid: 3296309
  title: Sylvia_Rivera
}
```

You can also start with a [wikibase item](https://www.mediawiki.org/wiki/Wikibase):

```python
>>> malcolmx = wptools.page(wikibase='Q43303')
Q43303 (en)
{
  lang: en
  wikibase: Q43303
}
```

Or, another [wiki site](https://en.wikipedia.org/wiki/List_of_wikis):

```python
>>> page = wptools.page(wiki='en.wikiquote.org')
en.wikiquote.org (random) 🍪
Malala_Yousafzai (en)
{
  lang: en
  pageid: 146817
  title: Malala_Yousafzai
  wiki: en.wikiquote.org
}
```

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

## category

Calling `wptools.category()` with no arguments envokes a random _cateogory_ lookup.

```python
>>> cat = wptools.category()
en.wikipedia.org (random:14) 🍕
Category:Jazz Messengers (en) data
{
  pageid: 44375025
  title: Category:Jazz Messengers
}
```

Get category members with `get_members()`:

```python
>>> cat.get_members()
en.wikipedia.org (categorymembers) Category:Jazz Messengers
Category:Jazz Messengers (en) data
{
  members: <list(56)> {u'ns': 0, u'pageid': 43686772, u'title': u'...
}
```