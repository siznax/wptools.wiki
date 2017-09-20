All [request actions](Request-actions) are cached except `random`:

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
