# Procedures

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


### Parameters
A procedure can have any number of parameters.
Each parameter can be of any type (either from COBOL or a [[custom defined type|TypeCobolTypes]]).
A parameter can be either:
* an **input** parameter: it is written by the caller but read-only for the callee
* an **output** parameter: it is written by the callee

##### Return code
Each procedure should have the return code as an output parameter. Note that TypeCobol doesn't enforce that.

##### « Intrinsic » procedures
TypeCobol will provide native procédures included directly in our Library. These are called "TypeCobol intrinsic procedures".

### Libraries
Procédures are grouped in libraries.



## Usage

You can pass any data to a procedure, provided each data is of the type expected by the proceduredefinition.
You can pass identifiers or directly literals with no particular concern.
If a procedureneeds more than one parameter, you need to separate parameters with commas (`,`).


#### « Intrinsic » procedure


#### Other custom procedure

TODO

## Code generation

TODO