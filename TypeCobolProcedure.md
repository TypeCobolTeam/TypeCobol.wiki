# Procedures (not implemented yet)

__Format : procedure__
```cobol
CALL procedure-name (parameters)
```
This syntax is almost the same as the syntax for COBOL intrinsic functions.

## Definition

A procedure is defined by:
* its name
* its library
* its list of input parameters, each parameter being defined by:
  * its type or format
  * its **input** or **output** state
A procedure doesn't have a return parameter.

### Parameters
A procedure can have any number of parameters.
Each parameter can be of any type (either from COBOL or a [[custom defined type|TypeCobolTypes]]).
A parameter can be either:
* an **input** parameter: it is written by the caller but read-only for the callee
* an **output** parameter: it is written by the callee

##### Return code for error management
Each procedure should have one output parameter that is used as return code. Note that TypeCobol doesn't enforce that.

##### « Intrinsic » procedures
TypeCobol will provide native procedures included directly in our Library. These are called "TypeCobol intrinsic procedures".

### Libraries
Procedures are grouped in libraries.



## Usage
You can pass any data to a procedure, provided each data is of the type expected by the proceduredefinition.
You can pass identifiers or directly literals with no particular concern.
If a procedure needs more than one parameter, you need to separate parameters with commas (`,`).


#### Other custom procedure

TODO

## Code generation

TODO

## How to declare a procedure
```Cobol
declare function PROCEDURE_NAME
 data division.
  working storage section. equivalent to Cobol 85 program
  local-storage section. equivalent to Cobol 85 program
  linkage section with restricted data declaration
procedure division input  parameter1
                          parameter2
		   output outParm1
		          outParm2
	        *> No returning parameter
end-declare
```

Rules:
* No identification division
* No environment division
* Inside Data division:
 * No File section
 * restricted linkage section:
  * No redefines
  * No renames
  * No filler or unnamed variables
  * No global or external  
* List of input or output parameters can be empty
* Procedure division itself is equivalent to Cobol 85 program