Ideally, there'll be 3 components:


1. commonamrk_ast -> Tree - a very simple function
2. Tree -> Tree - a lark Transformer with most of the logic
3. Tree -> docutils - a very simple function too

Tree and Transformer are from [lark package](https://lark-parser.readthedocs.io/en/latest/).

## MarkdownTransformer
It is inherited from `lark.Tranformer`.<br/>
`lark.Transformer` has `transform` function which calls the rules of the matching in the tree and transforms.<br/>
For example: `let tree=Tree('abc', [Tree('cde', [])])` <br/>
You can define function to change `abc` to `ab`

```
class InheritedTranformer(lark.Tranformer)
    def abc(self, child):
        return Tree('ab', child)
```
The output of `InheritedTransformer().transform(tree)` is `Tree('ab', [Tree('cde', [])])`

The `transform` function of `lark.Transformer` has only two outputs `data` and `children`. Modify the `transform` function to return extra outputs by using the `transform` of the parent `lark.Transformer`.


## TODO
Write test cases to verify the output. <br/>
Add support for html output format. <br/>
Parse the extended markdown syntax. (Table, Footnote, Definition List etc;)

# Resources:

* [Sphinx node api](http://code.nabla.net/doc/docutils/api/docutils/docutils.nodes.html)
* [recommonmark parser](https://github.com/readthedocs/recommonmark/blob/master/recommonmark/parser.py)
* [commonmark.py](https://commonmarkpy.readthedocs.io/en/latest/)
* [transform function](https://github.com/lark-parser/lark/blob/e3b813576e09560092a64edfafa829546e08fc5e/lark/visitors.py#L47)
* [Tree class](https://github.com/lark-parser/lark/blob/e3b813576e09560092a64edfafa829546e08fc5e/lark/tree.py#L18)