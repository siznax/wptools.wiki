We get an extract of the "lead section" (content before the first heading) via the Mediawiki API and RESTBase. We consider this lead section to be essentially a summary of the article.

* https://www.mediawiki.org/wiki/Extension:TextExtracts
* https://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style/Lead_section

We get a full extract in limited HTML from Mediawiki, and truncated extracts, or summaries, from RESTBase. We converted the Mediawiki extract to Markdown text. The extract ("ex" prefix) attributes are described in [Attributes](https://github.com/siznax/wptools/wiki/Attributes) on this wiki.

```
page {
  exhtml: <str> RESTBase page extract (truncated summary) in HTML
  exrest: <str> RESTBase page extract (truncated summary) in plain text
  extext: <str> page extract in plain text
  extract: <str> page extract in limited HTML
}
```

Examples

https://en.wikipedia.org/w/api.php?action=query&prop=extracts&exintro&titles=Abraham_Lincoln

https://en.wikipedia.org/api/rest_v1/page/summary/Abraham_Lincoln

