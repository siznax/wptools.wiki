## wptools.page()

Returns a wptools.page object

Optional positional args:

- `[title]`: `<str>` Mediawiki page title, file, category, etc.

Optional keyword {params}:

- `[endpoint]`: `<str>` RESTBase entry point (default=summary)
- `[lang]`: `<str>` MediaWiki [language code](https://github.com/siznax/wptools/wiki/Language-Codes) (default='en')
- `[pageid]`: `<int>` a MediaWiki Page ID
- `[variant]`: <str> Mediawiki language variant
- `[wiki]`: `<str>` any MediaWiki site
- `[wikibase]`: `<str>` Wikidata item [entity ID](https://www.wikidata.org/wiki/Wikidata:Glossary#Entities.2C_items.2C_properties_and_queries)

Optional keyword {flags}:
- `[silent]`: `<bool>` do not echo page data if True
- `[skip]`: `<list>` skip actions in this list
- `[verbose]`: `<bool>` verbose output to stderr if True

The simplest way to begin is with a title:

```python
>>> flannery = wptools.page("Flannery O'Connor")
Flannery_O'Connor (en)
{
  lang: en
  title: Flannery_O'Connor
}


The default [language](https://github.com/siznax/wptools/wiki/Language-Codes) is 'en' (English):

```python
>>> toshiko = wptools.page('穐吉敏子')
穐吉敏子 (en)
{
  lang: en
  title: 穐吉敏子
}
```


If you specify only *lang*, you get a random_ article in that language:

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