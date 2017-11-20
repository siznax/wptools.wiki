**Install python**

```shell
$ brew install python python3
$ git clone https://github.com/siznax/wptools.git
$ cd wptools
```

**Test in python2**

```shell
$ mkvirtualenv --python=`which python2` wptools
[wptools]$ pip install --upgrade pip
[wptools]$ pip install -r requirements.txt
[wptools]$ pip install nose
[wptools]$ nosetests tests/test_basic.py
Ran 58 tests in 0.844s

OK
```

**Test in python3**

```shell
$ mkvirtualenv --python=`which python3` wptools_py3
[wptools_py3]$ pip install --upgrade pip
[wptools_py3]$ pip install -r requirements.txt
[wptools_py3]$ pip install nose
[wptools_py3]$ nosetests tests/test_basic.py
Ran 58 tests in 0.507s

OK
```

**Advanced tests**

A small number of tests with random lang, title input.

```shell
$ python tests/test_advanced.py
```

**Stress testing**

New features should be [stress tested](https://en.wikipedia.org/wiki/Stress_testing). We get a random language (from over 100 choices) and get a random title from the Wikipedia of that language and do a ``get()``, forever.

```shell
python tests/stress.py
```
