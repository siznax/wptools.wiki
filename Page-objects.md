Page objects
============

A page can be initialized by:

**wptools.page()**

- ``None``: <NoneType>
- ``lang``: <str> MediaWiki `language code`_ (default='en')
- ``pageid``: <int> a MediaWiki Page ID
- ``title``: <str> a MediaWiki article title
- ``wiki``: <str> any MediaWiki site
- ``wikibase``: <str> Wikidata item `entity ID`_

.. _`language code`: https://github.com/siznax/wptools/wiki/Language-Codes
.. _`entity ID`: https://www.wikidata.org/wiki/Wikidata:Glossary#Entities.2C_items.2C_properties_and_queries


The simplest way to begin is with a title:

.. code-block:: python

    >>> flannery = wptools.page("Flannery O'Connor")
    Flannery_O'Connor (en)
    {
      lang: en
      title: Flannery_O'Connor
    }

The default language_ is 'en' (English):

.. code-block:: python

    >>> toshiko = wptools.page('穐吉敏子')
    穐吉敏子 (en)
    {
      lang: en
      title: 穐吉敏子
    }

.. _language: https://github.com/siznax/wptools/wiki/Language-Codes

If you specify only *lang*, you get a random_ article in that language:

.. code-block:: python

    >>> tubman = wptools.page(lang='zh')
    zh.wikipedia.org (random) 🍰
    哈莉特·塔布曼 (zh)
    {
      lang: zh
      pageid: 211070
      title: 哈莉特·塔布曼
    }

Leaving off arguments invokes a random_ lookup in English:

.. code-block:: python

    >>> page = wptools.page()
    en.wikipedia.org (random) 🍜
    Sylvia_Rivera (en)
    {
      lang: en
      pageid: 3296309
      title: Sylvia_Rivera
    }

.. _random: https://www.mediawiki.org/wiki/API:Random

You can also start with a wikibase_ item:

.. code-block:: python

    >>> malcolmx = wptools.page(wikibase='Q43303')
    Q43303 (en)
    {
      lang: en
      wikibase: Q43303
    }

.. _wikibase: https://www.mediawiki.org/wiki/Wikibase

Or, another wiki_ site:

.. code-block:: python

    >>> page = wptools.page(wiki='en.wikiquote.org')
    en.wikiquote.org (random) 🍪
    Malala_Yousafzai (en)
    {
      lang: en
      pageid: 146817
      title: Malala_Yousafzai
      wiki: en.wikiquote.org
    }

.. _wiki: https://en.wikipedia.org/wiki/List_of_wikis
