We're kinda writing a modern type setting system. Latex is awesome but it's place was one that of books. Modern type setting is websites, pdfs, epubs, kindles etc. People could be using our system to write books in whatever the format they want!

# Resources

* Pandoc: https://pandoc.org/
* Sphinx: https://www.sphinx-doc.org/en/master/
* Docutils: https://docutils.sourceforge.io/
* Docbook: https://docbook.org/
* Recommonmark: https://github.com/readthedocs/recommonmark

In some sense, pandoc and sphinx are not different. See [this slide deck](https://speakerdeck.com/stephenfin/who-needs-pandoc-when-you-have-sphinx) for more details. These slides gave the main idea for this project.

# Questions

### What is the target format?

[Sphinx node API](http://code.nabla.net/doc/docutils/api/docutils/docutils.nodes.html) is the immediate target format. But we should design to support multiple target formats like word/rst/html etc.

### What features do we want to support?

Conversion from any format to any format using doing graph search on multiple parsers  available. 

### What are the three main formats to convert from?

1. Docbook xml
2. Markdown
3. Docx

### Have you considered using pandoc to convert to JSON, and then generating from that JSON?

Yes! In fact, the plan is to use pandoc json ast representation to support most of the document formats out there. But pandoc json is not complete. This is where we can use AST composition idea to easily extend pandoc. Pandoc already has an extension API called [filters](https://pandoc.org/filters.html). We could integrate this API to use Lark. We could write custom parsers to convert specific formats. This is where we could do some graph search.

![graph idea](https://user-images.githubusercontent.com/9305875/90502883-33343b00-e16c-11ea-97cc-9340a97f1be0.png)

Some resources on pandoc:

* Pandoc manual https://pandoc.org/MANUAL.html 
* Pandoc architecture https://pandoc.org/using-the-pandoc-api.html#pandocs-architecture
* Pandoc AST definition - https://hackage.haskell.org/package/pandoc-types-1.21/docs/Text-Pandoc-Definition.html


# Project roadmap

* ~~Learn basics of lark - do tutorials on dsl, on json~~
* ~~Make lark documentation awesome - in process learn the internals of lark~~
* Use lark to rewrite [recommonmark](https://github.com/readthedocs/recommonmark/blob/master/recommonmark/parser.py) - to get understanding of how AST works for documents and sphinx
* Use lark to write redocbook - convert docbook to sphinx. Use this to for revamp [DICOM documentation](https://www.dicomstandard.org/current)
* Write repandoc - pandoc ast json to sphinx converter using lark
* Do graph search on all available converters (pandoc, recommonmark, redocbook, etc.) and provide the best output possible.

What we’re trying to do has some parallels to XML:

* XMLs have schemas
* Schemas can be transformed
