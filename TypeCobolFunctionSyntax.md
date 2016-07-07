# Functions

__Format : function__
```cobol
FUNCTION function-name (param1, param2, param3, xxx, paramN)
```
This syntax is the same as the syntax for COBOL intrinsic functions and can be used in the same contexts (in particular as part of any statement where an intrinsic function would be acceptable).
*TODO: see if we can allow intrinsic functions in more contexts than Cobol 85.*

## Definition

A function is defined by:
* its function name
* its library
* its list of input parameters, each parameter being defined by:
  * its type or format
* One returning parameter, being defined by:
  * its type or format

### Parameters
A function can have any number of parameters.
Each parameter can be of any type (either from COBOL or a [[custom defined type|TypeCobolTypes]]).
A parameter is always an **input** parameter: it is written by the caller but read-only for the callee

##### Return code
Each function should have the return code as an output parameter. Note that TypeCobol doesn't enforce that.
*TODO: need to clarify. Technically we could allow one special output parameter for return code.
This could be the only output parameter.*

##### « Intrinsic » functions
TypeCobol will provide native functions included directly in our Library. These are called "TypeCobol intrinsic fucnctions".

### Libraries
Functions are grouped in libraries.
*TODO: Need to specify what libraries are and how namespace works.*


## Usage
You can pass any data to a function, provided each data is of the type expected by the function definition.
You can pass identifiers or directly literals with no particular concern.
If a function needs more than one parameter, you need to separate parameters with commas (`,`).


## How to declare a function
```Cobol
declare function FUNCTION_NAME [IS] (public | private)
 data division.
  working storage section. equivalent to Cobol 85 program
  local-storage section. equivalent to Cobol 85 program
  linkage section with restricted data declaration
    RestrictedDataDescriptionEntry
procedure division input parameter1
                         parameter2
		   returning ReturnParameter
end-declare
```
Where to put this declaration?
It depends on the function visibility: *private* or *public*

#### Private functions
Private functions declaration must be put outside paragraph and section declaration.

```Cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. TypeCobol.
PROCEDURE DIVISION.
   move a to b
   perform MyParagraph
.
MyParagraph.
   move MyFunction(c) to e
.
declare function MyFunction private
 data division.
  linkage section.
    01 param1 pic 9(04).
    01 param2 pic 9(04).
    01 returnParam pic 9(04).
procedure division input param1
                         param2
		   returning returnParam.
   if param1 = 0
      move 2      to returnParam
   else
      move param1 to returnParam
   end-if
   .
end-declare.
.
 END PROGRAM.
```

#### Public functions
If you want to declare at least one public function, then you can't write section or paragraph inside procedure division.
All code inside procedure division must be put inside functions or procedures declaration.
The only way to call your program is through a public function or procedure.

Technically all functions and procedure will be generated into a sub-programs and your procedure division will contains code to call theses sub-programs.

```Cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. TypeCobol.
PROCEDURE DIVISION.
declare function MyFunction private
 data division.                       
  linkage section.
    01 param1 pic 9(04).
    01 returnParam pic 9(04).
procedure division input param1
		   returning returnParam.
   if param1 = 0
      move 2      to returnParam
   else
      move param1 to returnParam
   end-if
   .
end-declare.
declare function MyPublicFunction public
 data division.
  linkage section.
    01 returnParam pic 9(04).
 procedure division returning returnParam.
   goback returning 3
   .
end-declare.
.
END PROGRAM.
```


### Common rules for all types of function declaration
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
Function are translated into sub-programs.
Each input parameters and the returning parameter will be standard pamareters.

As the returning parameter is expected as a parameter by function, it must be passed as a parameter Inside the call.


```Cobol
declare function MyFunction private
 data division. 
  linkage section.
    01 param1 pic 9(04).
    01 returnParam pic 9(04).
procedure division input param1
		   returning returnParam.
```
Translated into:
```Cobol
PROGRAM-ID. MyFunction .
data division.
  linkage section.
    01 param1 pic 9(04).
    01 returnParam pic 9(04).
procedure division using param1
		   returning returnParam.
.
```
TODO finish this
