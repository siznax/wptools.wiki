You can enumerate category members with via ``wptools.cat`` with a category title or pageid.

```python
>>> cat = wtpools.cat('Category:Book censorship')
>>> cat = wptools.cat(pageid=34830764)
```

The methods below are available to the ``category`` object.

category.**get_members**(self, show=True, proxy=None, timeout=0)

> Mediawiki:API (action=query) for category members
>
> Arguments:
> - proxy: <str> use this HTTP proxy
> - show: <bool> echo category attributes if True
> - timeout: <int> seconds to wait before timeout
>
> Attributes affected:
> - members: <list> category members [{ns, pageid, title}]
>
> See also
>   https://www.mediawiki.org/wiki/API:Categorymembers
