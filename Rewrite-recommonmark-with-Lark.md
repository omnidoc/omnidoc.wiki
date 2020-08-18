Ideally, there'll be 3 components:


1. commonamrk_ast -> Tree - a very simple function
2. Tree -> Tree - a lark Transformer with most of the logic
3. Tree -> docutils - a very simple function too

Tree and Transformer are from [lark package](lark-parser.readthedocs.io).

# Resources:

* [Sphinx node api](http://code.nabla.net/doc/docutils/api/docutils/docutils.nodes.html)
* [recommonmark parser](https://github.com/readthedocs/recommonmark/blob/master/recommonmark/parser.py)
* [commonmark.py](https://commonmarkpy.readthedocs.io/en/latest/)