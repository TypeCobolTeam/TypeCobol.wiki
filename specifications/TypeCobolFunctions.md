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
* its list of parameters, each parameter being defined by:
  * its type
  * its size
  * its **input** or **output** state

### Parameters
A function can have any number of parameters.
Each parameter can be of any type (either from COBOL or a [[custom defined type|TypeCobolTypes]]).
A parameter can be either:
* an **input** parameter: it is written by the caller but read-only for the callee
* an **output** parameter: it is written by the callee

##### Return code
Each function has at least one output parameter: its return code.
Any function should have a return code of **0** if the function call was a success (ie. the functions has filled all the mandatory terms of its interface contract).
The return code should be greater than **0** to indicate errors.

##### « Intrinsic » custom functions
To be used exactly the same way as intrinsic COBOL functions, a method must limit itself to only **one output parameter** in addition to its return code. In can however take any number of input parameters.

### Libraries
Functions are grouped in libraries.
In the context of functions, a library is defined by:
* a copy file containing the pointers to each function of the library
* a program file containing the function implementation

### For example
Say you want to define two functions, `SOFUN` and `ITSFUN2`. You want these two functions to belong to the same library `MYLIB`.

Taking advantage of function pointers and programs stacking you'd write the following file:
```cobol
...
LINKAGE SECTION.
01 MYLIB-POINTER-TABLE.
  05 SOFUN ...
  05 ITSFUN2 ...
  ...

PROCEDURE DIVISION USING MYLIB.
  SET SOFUN TO 'FCT01'
  SET ITSFUN2 TO 'FCT02'
  GOBACK.

PROGRAM-ID. FCT01.
  ... SOFUN implementation

PROGRAM-ID. FCT02.
  ... ITSFUN2 implementation
```

The TypeCobol code generator would generate the following copy, corresponding to your program:
```cobol
01 MYLIB-POINTER-TABLE.
  05 SOFUN USAGE PROCEDURE-POINTER.
  05 ITSFUN2 USAGE PROCEDURE-POINTER.
```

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

#### « Intrinsic » custom functions
Once defined, a custom function which has only one output parameter (in addition to its return code) can be used the same way a COBOL intrinsic function would be.
For example, the following would be perfectly valid:
```cobol
MOVE FUNCTION SOFUN(myVar1, 'literal', , myVar4) TO myResultVar.
```

#### Other custom functions

TODO

## Code generation

TODO