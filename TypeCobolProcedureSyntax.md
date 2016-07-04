# Procedure

__Format : procedure__
```cobol
CALL procedure-name(param1, param2, param3, xxx, paramN) output(outParam1, outParam2, outParam3, outXxx, outParamN)
```

## Definition

A procedure is defined by:
* its name
* its library
* its list of input and output parameters, each parameter being defined by:
  * its type or format
* No returning parameter

### Parameters
A procedure can have any number of parameters.
Each parameter can be of any type (either from COBOL or a [[custom defined type|TypeCobolTypes]]).
A parameter is either an **input** parameter: it is written by the caller but read-only for the callee or an **output** parameter: it is written by the callee 

##### Return code
Each function should have the return code as an output parameter. Note that TypeCobol doesn't enforce that.
*TODO: see if we can enforce that.*

##### « Intrinsic » procedure
TypeCobol will provide native procedure included directly in our Library. These are called "TypeCobol intrinsic procedures".

### Libraries
Procédures are grouped in libraries.
*TODO: Need to specify what libraries are and how namespace works.*


## Usage
You can pass any data to a procedure, provided each data is of the type expected by the procedure definition.
You can pass identifiers or directly literals with no particular concern.
If a procedure needs more than one parameter, you need to separate parameters with commas (`,`).


## How to declare a procedure 
```Cobol
declare procedure FUNCTION_NAME [IS] (public | private)
 data division.
  working storage section. equivalent to Cobol 85 program
  local-storage section. equivalent to Cobol 85 program
  linkage section with restricted data declaration
    RestrictedDataDescriptionEntry
procedure division input  parameter1
                          parameter2
		   output outParameter1
                          outParameter2
end-declare
```
Where to put this declaration?
It depends on the procedure visibility: *private* or *public*

#### Private procedure 
Private procedure declaration must be put outside paragraph and section declaration.

```Cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. TypeCobol.
PROCEDURE DIVISION.
   move a to b
   perform MyParagraph
.
MyParagraph.
   CALL MyProcedure(a, b, output: c)
.
declare procedure MyProcedure private
 data division.
  linkage section.
    01 param1 pic 9(04).
    01 param2 pic 9(04).
    01 outParam1 pic 9(04).
    01 outParam2 pic 9(04).
    01 outParam3 pic 9(04).
procedure division input  param1
                          param2
		   output outParam1 
                          outParam2 
                          outParam3.
   move 1 to outParam1
   move 2 to outParam2
   move 3 to outParam2
   .
end-declare.
.
 END PROGRAM.
```

#### Public procedure
If you want to declare at least one public procedure, then you can't write section or paragraph inside procedure division.
All code inside procedure division must be put inside functions or procedures declaration.
The only way to call your program is through a public function or procedure.

Technically all functions and procedure will be generated into a sub-programs and your procedure division will contains code to call theses sub-programs.

```Cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. TypeCobol.
PROCEDURE DIVISION.
declare procedure MyProcedure private
 data division.                       
  linkage section.
    01 param1    pic 9(04).
    01 outParam1 pic 9(04).
procedure division input  param1
		   output outParam1.
   ...
   .
end-declare.
declare function MyPublic Procedure public
 data division.
  linkage section.
    01 param1pic 9(04).
 procedure division input param1.
   ...
   .
end-declare.
.
END PROGRAM.
```


### Common rules for all types of procedure declaration
Rules:
* No identification division
* No environment division
* Inside Data division:
 * No File section
 * restricted linkage section:
   - No redefines
    - No renames
    - No filler or unnamed variables
    - No global or external  
* List of input parameters can be empty
* *ReturnParameter* is mandatory. It can be omitted.
* Procedure division itself is equivalent to Cobol 85 program


What dataDescriptionEntry may look like:
dataDescriptionEntry:
	( { CurrentToken.Text != "66" && CurrentToken.Text != "88" }? 
	
	levelNumber dataNameDefinition
	( pictureClause
	| blankWhenZeroClause
	| justifiedClause
	| groupUsageClause
	| occursClause
	| signClause
	| synchronizedClause
	| usageClause
	| valueClause
	)* PeriodSeparator
	
	)
	| dataConditionEntry;


## Code generation
Procédures are translated into sub-programs.
Each input and output parameters will be standard pamareters.

```Cobol
declare procedure MyFunction private
 data division. 
  linkage section.
    01 param1    pic 9(04).
    01 outParam1 pic 9(04).
procedure division input  param1
		   output outParam1.
```
Translated into:
```Cobol
PROGRAM-ID. MyFunction .
data division.
  linkage section.
    01 param1    pic 9(04).
    01 outParam1 pic 9(04).
procedure division using param1
		   returning outParam1.
.
```
TODO finish this
