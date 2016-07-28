Here is a list of features we would like to be implemented, grouped by milestone.


# Milestone 1 (planned for end of 2016)

## Incremental parsing

#### Do lexical analysis \[[?](https://en.wikipedia.org/wiki/Lexical_analysis)\]
* [x] Integrate [ANTLR](http://www.antlr.org/about.html) *current version:* **4.5** *[since then](https://github.com/TypeCobolTeam/TypeCobol/commit/d996c1146acc7a42c40d0e3e6cf30863363bdbf3#diff-9f88ec3e69a2a3e079972ae3a6a48adb)*

#### Do syntactic analysis \[[?](https://en.wikipedia.org/wiki/Parsing)\]
* [x] Write a complete Cobol grammar
* [x] Build ANTLR tokens into into code elements
* [ ] Implement 100% of Cobol _syntactic_ errors

#### Do semantic analysis
* [x] Build an abstract syntax tree \[[?](https://en.wikipedia.org/wiki/Abstract_syntax_tree)\]
* [x] Build a symbol table \[[?](https://en.wikipedia.org/wiki/Symbol_table)\] *[since then](https://github.com/TypeCobolTeam/TypeCobol/commit/a55e4acdabcc655add76d96ace452a86a35fad5d#diff-f42e9105a6b58cd76fdc93b890d1c7be)*
* [x] Be able to resolve naming errors *[since then](https://github.com/TypeCobolTeam/TypeCobol/commit/eceb424d80fb2f8cff349b487bb7cf482500414f#diff-f42e9105a6b58cd76fdc93b890d1c7be)*
* [x] Build a representation for Cobol types
* [x] Be able to resolve type errors
* [ ] Implement COBOL _semantic_ errors for most common statements

#### Propose a Console Interface
* [x] Parse a Cobol file to check for errors
* [x] Convert a TypeCobol source file to a Cobol 85 file
* [ ] Convert a TypeCobol source file to a Cobol 2002 or Cobol 85 file

## Cobol 85
* [ ] Full Cobol 85 support (full grammar is written, but we still need to implement semantic checks)

## Cobol 2002
* [x] Type (weaked and strong)

## TypeCobol language
* [x] Intrinsic type based on Cobol 2002 type:
    * Types Date, bool, amount
* [ ] "::" operator which is used as the dot operator in modern language
* [ ] Functions and Procedures


## Multiple layer of (Type)Cobol language
#### Integration to the incremental parser
* [x] Write the language grammar (TypeCobol and Cobol 2002) as a superset of Cobol 85 grammar
* [x] Extend the Cobol 85 AST with Cobol 2002 and TypeCobol CodeElements

#### Code generation
* [x] Generate Cobol 85 code from a Cobol 2002 AST
* [ ] Generate Cobol 2002 code from a TypeCobol AST
* [ ] Make the generated code [[RCS|https://en.wikipedia.org/wiki/Revision_Control_System]] friendly
* [ ] Make the generated code Cobol debugging friendly

## IDE integration
* [x] Preprocessor integration for RDz
* [ ] vscode implementation


# Milestone 2 (planned for ..when it's done) - TypeCobolEditor for Eclipse

## Incremental parsing
#### Do semantic analysis
* [ ] Implement 100% of COBOL _semantic_ errors

#### Run as a server to be incremental
* [x] Be able to run as a stateful server *[since then](https://github.com/TypeCobolTeam/TypeCobol/commit/e589176ba4df8ec7ef3ead5d850c4cecb95ffd8b)*
* [ ] Optimize data serialization
* [ ] Define an interface for the server allowing to support all features of a modern IDE


## IDE integration
* [ ] TypeCobolEditor for Eclipse