We get the XML parse tree by [`action=parse`](https://en.wikipedia.org/w/api.php?action=help&modules=parse) and put it into the [`page.data['parsetree']`](https://github.com/siznax/wptools/wiki/Data-captured#pagedataparsetree) attribute. We use it primarily to convert [infobox](https://en.wikipedia.org/wiki/Template:Infobox) to a python dictionary.

* https://www.mediawiki.org/wiki/User:Kephir/XML_parse_tree
* https://www.mediawiki.org/wiki/API:Parsing_wikitext
* https://www.mediawiki.org/wiki/Alternative_parsers
* https://en.wikipedia.org/wiki/Parse_tree


