Welcome to the hcodez-code-engine wiki!

The code engine is split into multiple packages:

- _com.hcodez.codeengine.builder_
- _com.hcodez.codeengine.json_ (for internal use)
- _com.hcodez.codeengine.model_
- _com.hcodez.codeengine.parser_

## _com.hcodez.codeengine.builder_

- [CodeBuilder](https://github.com/pgang-cnamd/hcodez-code-engine/wiki/CodeBuilder) - used for building **Code**s interactively
- [CodeDbBuilder](https://github.com/pgang-cnamd/hcodez-code-engine/wiki/CodeDbBuilder) - used for building **CodeDb**s interactively

## _com.hcodez.codeengine.model_

- [Code](https://github.com/pgang-cnamd/hcodez-code-engine/wiki/Code) - basic code model
- [CodeDb](https://github.com/pgang-cnamd/hcodez-code-engine/wiki/CodeDb) - code model designed to be used in the server(includes the **id** and **owner_id** from the database)
- [CodeType](https://github.com/pgang-cnamd/hcodez-code-engine/wiki/CodeType) - types of codes that can be used to get a regular expression for parsing, or, in the case of a faulty code, get an error message and a potential fix(or solution)

## _com.hcodez.codeengine.parser_

- [CodeParser](https://github.com/pgang-cnamd/hcodez-code-engine/wiki/CodeParser) - parser for codes
