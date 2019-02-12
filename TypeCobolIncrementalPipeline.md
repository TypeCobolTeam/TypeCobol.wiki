# TypeCobol Incremental - Code analysis steps

## Text Line Update
In this part of the indremental pipeline, we are going details the code used to update the pure document text lines and CodeElements.
 
### Step 1 - Text Change Notification handling
The DidChangeNotification event is trigered by a Langage Server Protocol Client when the text of the document change.

File | Method | Input | Output 
---|---|---|---
TypeCobolServer.cs | OnDidChangeTextDocument() | LSP Parameters for text change | List(TextChangedEvent)

**Goals**: Collect changes in the text document stored inside CompilationUnit and send it to the Update method. The changes are detected by comparing, the text sent by the client and the text stored in TypeCobol parser. 


### Step 2 - Update lines
In this step, the code is going to use the TextChangeEvent list given by Step 1 and update the document text line by creating a new Document text version. 

File | Method | Input | Output 
---|---|---|---
Workspace.cs | UpdateSourceFile() | List(TextChangedEvent) | void
CompilationDocument.cs | UpdateTextLines() | List(TextChangedEvent) | void

**Goals**: This step is going to make the document text lines updated. It will use the TextChangeEvent list, to update, add or delete the modified lines of the document. The goals is to synchronize the text between the client and the server. 

_**Notes:** After updating the lines, a timer is going to be started and the event will be queued on LSP ServerHost. When this event is trigger, it will start to parse the whole document. We will see that in the next steps._


### Step 3 - Update CodeElements
In this step, we are always located into Workspace.cs | UpdateSourceFile() method. In this step the maximal execution step will be set up to SemanticCheck, so that only the CodeElement of the document will be refreshed. This phase is essential to run before the RefreshSyntaxTree steps coming after. 

File | Method | Input | Output 
---|---|---|---
Workspace.cs | UpdateSourceFile() | List(TextChangedEvent) | void
FileCompiler.cs | CompileOnce() | ExecutionStep? exec2Step, bool haltOnMissingCopy, bool useAntlrProgramParsing | void

**Goals**: This step is going to refresh the CodeElements of the CompilationDocument.  
Refreshing CodeElements can be done incrementally by

- First incrementally refreshing Tokens using the method CompilationDocument.UpdateTokensLines(...). **This method ensure that all lines having the tokens updated, will also have their code element reset to null, so that incremental parsing of CodeElement will also invalidate these lines.** This method uses another method  *ScannerStep.ScanTextLinesChanges(...)* which does the main job of incrementally updating text lines changed. The incremental scanning algorithm will be described in [#1277](https://github.com/TypeCobolTeam/TypeCobol/issues/1277). The main idea behind incremental scanning is to associated a state at each line and to parse previous line until the the state does not change anymore and to parse lines that follow until the state and tokens no longer change. Then Code Element incremental parsing will reparse all invalidated line having thier code element reset to null.



***

## Syntax Tree Refresh
In this part of incremental pipeline, the syntax tree will be completly updated after the event timer is triggered. 

### Step 1 - Produce Semantic Document snapshot
After the event timer is triggered, the method RefreshSyntaxTree() is called. The first thing done is to produce a new semantic document snapshot. This one will contains the Nodes resulting of CUP / ANTLR Node parsing. It will only produce a temporary document. This document will be used in the next phase in order to CrossCheck the syntax tree. 

File | Method | Input | Output 
---|---|---|---
Workspace.cs | RefreshSyntaxTree() | FileCompiler fileCompiler, bool forceRefresh = false  | void
CompilationUnit.cs | ProduceTemporarySemanticDocument() |  | void *but it will create a temporary nodes snapshot*

### Step 2 - Refresh ProgramClassDocument (CrossCheck Phase)
After creating a temporary semantic snapshot containing all the new Nodes, this step will do the CrossCheck phase of TypeCobol Parser. 

File | Method | Input | Output 
---|---|---|---
CompilationUnit.cs | RefreshProgramClassDocumentSnapshot() | none | void *but it will create a final ProgramClassResult*

**Goals**: This step is the final step of the incremental pipeline. The document will be completly updated. 