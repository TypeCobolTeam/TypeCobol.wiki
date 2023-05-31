**Introduction**
* [[The TypeCobol Initiative|Introduction]]
* [[License]]
* [[Roadmap]]
* [[FAQ]]
* [[Limitations of our Cobol parser|Limitations]]

**TypeCobol language**
* In a nutshell
  * [[Types|TypeCobolTypesNutshell]]
  * [[Type samples|TypesSample]]
  * [[Procedures & Functions|TypeCobolFunctionNutshell]]

* TypeCobol concepts
    * [[Types|TypeCobolTypes]]
      * [[Booleans|TypeCobolTypeBool]]
      * [[Date|TypeCobolTypeDate]]
    * [[:: operator|TypeCobolNameQualification]]
    * [[Procedures & Functions|TypeCobolFunctions]]
    * [[Namespaces|Namespaces]]
    * [[Error|TypeCobolError]] 
* [[Detailed Rules|DetailedRules]] 
  * Syntax reference
    * [[TYPE & TYPEDEF clauses|Cobol02TYPEDEF]]
    * [[UNSAFE clause|TypeCobolUnsafe]]
    * [[:: operator|TypeCobolNameQualificationSyntax]]
      * [[:: operator with Index|TypeCobolIndexQualification]]
    * [[Procedures & Functions|TypeCobolFunctionsSyntax]]
    * [[Error|TypeCobolErrorSyntax]] 
    * [[Comment|TypeCobolComment]] 
    * [[Pointer|Pointer]] 
  * [[Code generation|TypeCobolCodegen]]
    * [[Type |TypeCobolTypeCodegen]]
    * [[Procedures & Functions |TypeCobolFunctionsCodegen]]
    * [[Error|TypeCobolErrorCodeGen]] 




**[[Command Line Interface|Command-Line-Interface]]**

**TypeCobol Editor**
* [[TypeCobol Editor|EditorIntro]]
* [[RDZ minimal integration|RDZPreprocessor]]

**(Type)Cobol parser API**
  * [[How to parse a (Type)Cobol program using our API|How-to-parse-a-program]]
  * [[How to read data from a program|How-to-read-data-from-a-program]]

**TypeCobol architecture**
  * [[Glossary|ArchitectureGlossary]]
  * [[Main phases|TypeCobolMainPhases]]
  * [[How to extend the grammar and semantic check (full example) | https://github.com/TypeCobolTeam/TypeCobol/issues/1176]]
  * [[File|TypeCobolFile]]
    * [[Find on disk|TypeCobolFileLocation]]
    * [[Encoding|TypeCobolFileEncoding]]
    * [[End of lines|TypeCobolFileLines]]
  * [[Text|TypeCobolText]]
  * Code analysis steps
    * [[Scanner|TypeCobolStepScanner]]
    * [[Preprocessor|TypeCobolStepPreprocessor]]
    * [[Code elements parser|TypeCobolStepParserCodeElements]]
  * [[Program class parser|TypeCobolStepParserProgramClass]]
  * [[Type checker|TypeCobolStepTypeChecker]]
  * [[Error handler|TypeCobolStepErrorHandler]]
  * [[Grammars Composition|GrammarComposition]]
  * [[Code generation|TechCodeGeneration]]
  * [[Compilation process (old)|TypeCobolIncrementalPipeline]]
  * [[TypeCobol Incremental Pipeline|TypeCobolIncrementalPipeline]]
  * [[Compilation process|Compilation-process]]

**(Type)Cobol concepts / reference doc**
* [[Cobol concepts|CobolConcepts]]
  * [[Program structure|CobolProgramStructure]]

**Contributing**
* [[How to contribute|DevHowTo]]
* [[Git branching model|BranchingModel]]
* [[Commit guidelines|CommitRules]]
* [[How to create a release|HowToRelease]]
