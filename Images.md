As noted in the README, a page image can come from the pageimage or thumbnail via `get_query()`, from an [Infobox](https://en.wikipedia.org/wiki/Template:Infobox) (via `get_parse()`), from Wikidata [Property:P18](https://www.wikidata.org/wiki/Property:P18) (via `get_wikidata()`), or from the [RESTBase](https://www.mediawiki.org/wiki/RESTBase) image or thumb (via `get_rest()`). 

All images are stored in the `images` attribute:

```python
images = [
  {'kind': 'parse-image', <imageinfo>},      # infobox['image']
  {'kind': 'parse-cover', <imageinfo>},      # infobox['Cover']
  {'kind': 'query-pageimage', <imageinfo>},  # query['page'][i]['pageimage']
  {'kind': 'query-thumbnail', <imageinfo>},  # query['page'][i]['thumbnail']
  {'kind': 'rest-image', <imageinfo>},       # rest['image']
  {'kind': 'rest-thum', <imageinfo>},        # rest['thumb']
  {'kind': 'wikidata-image', <imageinfo>},   # wikidata['image']
]
```

Image info is supplied by `get_imageinfo()` (automagically):

```python
>>> p = wptools.page().get_parse()
en.wikipedia.org (parse) Let_It_Be
en.wikipedia.org (imageinfo) File:LetItBe.jpg
...
```

and can be queried with the `image(~kind)` method:

```python
>>> p.image('cover')['url']
u'https://upload.wikimedia.org/wikipedia/en/2/25/LetItBe.jpg'
```

Further reading

* https://www.mediawiki.org/wiki/API:Images
* https://www.mediawiki.org/wiki/Extension:PageImages
* https://github.com/siznax/wptools/issues/14 Figure out "best" image


