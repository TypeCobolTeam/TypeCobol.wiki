# Functions

__Format : function__
```cobol
FUNCTION function-name (parameters)
```
This syntax is the same as the syntax for COBOL intrinsic functions and can be used in the same contexts (in particular as part of any statement where an intrinsic function would be acceptable).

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

##### « Intrinsic » functions
TypeCobol will provide native functions included directly in our Library. These are called "TypeCobol intrinsic fucnctions".

### Libraries
Functions are grouped in libraries.



## Usage

You can pass any data to a function, provided each data is of the type expected by the function definition.
You can pass identifiers or directly literals with no particular concern.
If a function needs more than one parameter, you need to separate parameters with commas (`,`).

#### Implied parameters
If the method implementation allows it, you can imply some parameters you don't want to bother with.
To do this, you just have to put nothing between the parameters separators.

##### Examples
To imply the third parameter of a call to `fun`, a four-parameters function:
```cobol
FUNCTION fun(param1, param2, , param4)
```
To imply the second and third parameters of a call to `fun2`, a three-parameters function, you could write any of the following:
```cobol
FUNCTION fun2(param1)
FUNCTION fun2(param1, , )
FUNCTION fun2(param1, )
```

#### « Intrinsic » functions
Once defined, a custom function which has only one output parameter (in addition to its return code) can be used the same way a COBOL intrinsic function would be.
For example, the following would be perfectly valid:
```cobol
MOVE FUNCTION SOFUN(myVar1, 'literal', , myVar4) TO myResultVar.
```

#### Other custom functions

TODO

## Code generation

TODO

## How to declare a function
There are 2 types of functions:
 * private
 * public

### Private functions
Inside a procedure division in any section or paragraph, you can declare private functions.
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

### Public functions
If there is at least one public function, then you can't write section or paragraph.
All code inside procedure division must be put inside functions or procedures declaration.
The only way to call your program is through a public function or procedure.

Technically all functions and procedure will be generated into a sub-programs and your procedure division will contains code to call thèses sub-programs.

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