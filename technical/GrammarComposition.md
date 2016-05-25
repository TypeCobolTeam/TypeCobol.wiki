The following composition diagrams shows the dependencies between ANTLR grammar files used for parsing TypeCobol source codes.

![](https://raw.githubusercontent.com/wiki/TypeCobolTeam/TypeCobol/images/grammar_comp.png)

* **CobolBase**: Keywords definition and simple rules describing what contitutes a literal, a figurative constant or a special register

* **CobolCompilerDirectives**: Used by the preprocessor. Contains compiler-directing statements.

* **CodeElements**: Used by the parser during the syntactic analysis (this first parsing phase build `CodeElements` objects, hence the name). This grammar is really just a link to the real grammar we want the parser to parse: 
  * if we want to parse TypeCobol we include **TypeCobolCodeElements**
  * if we just want to parse Cobol 85 we include **CobolCodeElements**

* **CobolCodeElements**: Rules to build `CodeElements` for the COBOL 85 language.

* **Cobol2002CodeElements**: Rules to build `CodeElements` for the COBOL 2002 language. This grammar includes the **CobolCodeElements** grammar and modifies the conflicting rules (because of the new behaviors brought to COBOL 85 by COBOL 2002).

  > _Disclaimer:_ The TypeCobol project doesn't aim at implementing the *whole* COBOL 2002 specification, 
  > but instead just some features that are particulary useful in the context of the TypeCobol language.

* **CobolProgramClass**: Used by the parser during the semantic analysis (this second parsing phase build either a `Program` or a `Class` object, hence the name).

* **TypeCobolCodeElements**: Rules to build `CodeElements` for the TypeCobol language. This grammar includes the **Cobol2002CodeElements** grammar and modifies the conflicting rules (because of the new behaviors brought to COBOL 2002 by TypeCobol).