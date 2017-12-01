Basic functionality on the command-line is provided by the ``wptool`` command.

```shell
$ wptool -h
usage: wptool.py [-h] [-H] [-l L] [-n] [-q] [-s] [-t T] [-v] [-w W]

Get Wikipedia article info and Wikidata via MediaWiki APIs.

Gets a random English Wikipedia article by default, or in the
language -lang, or from the wikisite -wiki, or by specific
title -title. The output is a plain text extract unless -HTML.

optional arguments:
  -h, --help      show this help message and exit
  -H, -HTML       output HTML extract
  -l L, -lang L   language code
  -n, -nowrap     do not wrap text
  -q, -query      show query and exit
  -s, -silent     quiet output to stderr
  -t T, -title T  get a specific title
  -v, -verbose    HTTP status to stderr
  -w W, -wiki W   use alternative wikisite

Powered by https://github.com/siznax/wptools/ 0.4.4
```

For example:

```shell
$ wptool -t "Jeanne d'Arc" -l fr
Jeanne d'Arc
============

_sainte et héroïne de l'histoire de France_

<https://fr.wikipedia.org/wiki/Jeanne_d%27Arc>

**Jeanne d'Arc** , née vers 1412 à Domrémy, village du duché de Bar
(actuellement dans le département des Vosges en Lorraine), et morte
sur le bûcher le 30 mai 1431 à Rouen, capitale du duché de Normandie
alors possession du royaume d'Angleterre, est une héroïne de
l'histoire de France, chef de guerre et sainte de l'Église catholique,
surnommée depuis le XVIe siècle « _la Pucelle d'Orléans_  » et, depuis
le XIXe siècle, «  _mère de la nation française_  ».

Au début du XVe siècle, cette jeune fille de dix-sept ans d'origine
paysanne affirme avoir reçu de la part des saints Michel, Marguerite
d'Antioche et Catherine d'Alexandrie la mission de délivrer la France
de l'occupation anglaise. Elle parvient à rencontrer Charles VII, à
conduire victorieusement les troupes françaises contre les armées
anglaises, à lever le siège d'Orléans et à conduire le roi au sacre à
Reims, contribuant ainsi à inverser le cours de la guerre de Cent Ans.

Capturée par les Bourguignons à Compiègne en 1430, elle est vendue aux
Anglais par Jean de Luxembourg, comte de Ligny, pour la somme de dix
mille livres. Elle est condamnée à être brûlée vive en 1431 après un
procès en hérésie conduit par Pierre Cauchon, évêque de Beauvais et
ancien recteur de l'université de Paris. Entaché de nombreuses
irrégularités, ce procès voit sa révision ordonnée par le pape Calixte
III en 1455. Un second procès est instruit qui conclut, en 1456, à
l'innocence de Jeanne et la réhabilite entièrement. Grâce à ces deux
procès dont les minutes ont été conservées, elle est l'une des
personnalités les mieux connues du Moyen Âge.

Béatifiée en 1909 puis canonisée en 1920, Jeanne d'Arc est devenue une
des quatre saintes patronnes secondaires de la France. Sa fête
nationale est instituée par la loi en 1920 et fixée au 2e dimanche de
mai.

Elle est dans de nombreux pays une personnalité mythique qui a inspiré
une multitude d’œuvres littéraires, historiques, musicales,
dramatiques et cinématographiques.

  *[XVIe]: 16ᵉ siècle   *[XIXe]: 19ᵉ siècle   *[VII]: 7   *[XVe]: 15ᵉ
siècle   *[2e]: Deuxième

![Jeanne d'Arc](https://upload.wikimedia.org/wikipedia/commons/6/6e/Contemporaine_afb_jeanne_d_arc.png)

0.490 seconds
```
