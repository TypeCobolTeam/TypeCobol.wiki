**NOTE: this page is a work in progress. The content can still change entirely at any time **

#### Table of Contents
* [Motivation](#introduction)
* [Terms & definitions](#terms)
* [Syntax](#syntax)
* [Examples](#examples)
* [Code generation](#codegen)

<a name="introduction"/>
## Introduction and motivation
As Cobol 85 only have intrinsic functions you must rely on custom strategy to encapsulate portion of reusable code into yours programs.  
TypeCobol provides a fast and reliable way to implement and call simple (stackless) cutom-designed functions and procedures.  


<a name="terms"/>
## Terms and definitions

Procedures and functions are defined by:

|Term   |Description| Function|Procedure|
|---	|---	|---	|---	|
|a name  |   	|   	|   	|
|a library|   	|   	|   	|
|an **access modifier**|`private` or `public`   	|   	|   	|
|input parameters|   	|0 to n	|0 to n	|
|output parameters|   	|0	|0 to n	|
|return parameter|same behavior as returning in Cobol85   	|0 to 1	|0	|
|return code parameter|Name of the parameter used to pass return code  |0 to 1	|0 to 1	|
|expected return codes|list of return codes value that the caller should test after the procedure or function call  |0 to n|0 to n	|

### Caller
The program containing a given **function/procedure** call.

### Callee 
The program containing a given **function/procedure** definition.

### Library (*TODO: Need to specify what libraries are and how namespace works.*)
The program containing a given **function/procedure** definition.
#### Namespaces
TypeCobol [[namespaces|TypeCobolNamespaces]] are structured as hierarchies to allow reuse of names in different contexts. 
They group **functions/procedures** around a particular functionality and avoid name collisions.
#### Standard library
TypeCobol provides out-of-the box, ready for production functions and procedures via it standard library.
These are called TypeCobol « Intrinsic » functions.
The TypeCobol standard libray namespace is [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]] *TCSL* (TypeCobol Standard Library).

### Access modifier
A **function/procedure** has exactly one of the two following access modifiers: *private* or *public*.
* *public* makes the **function/procedure** visible to every program which has also access to its namespace.
* *private* maks the **function/procedure** visible only inside in the enclosing program.

### Parameters
A **function** or **procedure** can have any number of data parameters.
When you call a **function/procedure**, you can pass any data to it, provided each data is of the type defined in the **function/procedure** interface contract. You can pass identifiers or directly literals with no particular concern. 
Each parameter can be of any COBOL format or of any TypeCobol [[custom type|TypeCobolTypes]].
If a **function/procedure** needs more than one parameter, you need to use the proper parameter separator.  

#### INPUT parameter
An input parameter is read-only for the **callee**.
It must be set by the **caller** to a value expected by the **calee** prior to the **function/procedure** call.
#### OUTPUT parameter
An output parameter should be written by the **callee** before the end of the **function/procedure** call.
#### INOUT parameter
An inout parameter is defined as input *and* output.
It must be set by the **caller** to a value expected by the **calee** prior to the **function/procedure** call, and should be written by the **callee** before the end of the **function/procedure** call.

#### Return code
The return code is mandatory special output parameter used by **function/procedure** to specify if there've been an error during its treatment. (TODO: only for procedure?)
To be clearly identified from output parameters, the return-code is specified with its own keyword.
The return code is an alphanumeric parameter of length 4 (`pic X(04)`). 
The return code should be equal to `"0000"` if all the mandatory terms of the interface contract are filled. All others values should be treated as error.
The meaning of each values depend on the interface contract of the **function/procedure**.

#### Receiving mode
Input parameters can be passed from the **caller** to the **callee** either by reference (default) or by content.
Output parameters are always passed by reference from the **callee** to the **caller**.
You can't use **by value** with functions or procedures.
Receiving mode are transitive across the parameters like standard Cobol 85. It means, that if you specify "by content" for one parameter, it applies to all following parameters that don't specify a receiving mode.

<a name="syntax"/>
## Syntax
A function or procedure declaration section looks a bit like a nested program:
it must indicate the procedure input and output parameters,
and it has all it needs to fill its interface contract.

### Grammar
<a name="procfun-grammar"/>
```cobol
DECLARE FUNCTION function-name PRIVATE|PUBLIC
  input     **list of parameter-name**
  returning **parameter-name**.

DATA DIVISION.
    working-storage section.
        your data.
PROCEDURE DIVISION.
        (type)cobol statements*
END-DECLARE.
```

### Rules
See detailled syntax rules here: [TypeCobolProcedureFunctionSyntax](https://github.com/TypeCobolTeam/TypeCobol/wiki/TypeCobolProcedureFunctionSyntax)


The declaration of a procedure or a function in TypeCobol follows the same rules as the declaration of a nested program in Cobol 85, with the following exceptions:
* **F01** [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
There must be exactly one of the `PRIVATE` or `PUBLIC` phrases. There is no « default » access modifier.
  * The `PUBLIC` phrases gives a public visibility to the procedure or function.
    * **F02** If you declare a `PUBLIC` procedure or function, then you can't write any section or paragraph inside the same `PROCEDURE DIVISION`. Instead, all the code inside this `PROCEDURE DIVISION` must be put inside procedures or functions declaration. This ensures the only way to use your code is through a `PUBLIC` procedure or function. **TODO Explain why/document it, make a link to the page that explains why** 
  * The `PRIVATE` phrases gives a private visibility to the procedure or function.
    * **F03** A `PRIVATE` procedure or function must be declared outside of any paragraph or section.
* **F04** There is no `IDENTIFICATION DIVISION`
* **F05** There is no `ENVIRONMENT DIVISION`
* Inside the `DATA DIVISION`:
  * **F06** There is no `FILE SECTION`
  * [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]] :
    * **F08** `REDEFINES` are not allowed
    * **F09** `RENAMES` are not allowed
    * **F10** `FILLER` are not allowed
    * **F11** Unnamed variables are not allowed
    * **F12** `GLOBAL` are not allowed
    * **F13** `EXTERNAL` are not allowed
* Inside the `PROCEDURE DIVISION`:
  * **F14** [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
`DECLARATIVES` are not allowed.
  * **F16** If declared, the `INPUT` clause must declare at least one parameter.
  * **F17** The `INPUT` clause can be omitted ; in this case, the function/procedure takes no input parameter.
  * **F18** Input parameters are always received `BY REFERENCE`.
  * **F20** If declared, the `OUTPUT` clause must declare at least one parameter.
  * **F21** The `OUTPUT` clause can be omitted ; in this case, the function/procedure returns no parameter.
  * **F22** Output parameters are always received `BY REFERENCE`.
  * **F24** A function can't have output parameters.
  * **F25** A procedure can have zero to N output parameters.
  * **F26** A function can have 0 to 1 return parameter.
  * **F27** A procedure can't have a return parameter.
 * **F30** The `END-DECLARE.` phrase is mandatory.


<a name="examples"/>
## examples
**TODO make simple examples **
See complete examples here: [TypeCobolProceduresAndFunctionsExamples](https://github.com/TypeCobolTeam/TypeCobol/wiki/TypeCobolProceduresAndFunctionsExamples)

<a name="codegen"/>
## Code generation
Each TypeCobol function or procedure translate in COBOL 85 into a program.
This program is nested in the same `PROCEDURE DIVISION` as the original function or procedure.

### Example
The [above declaration](#procfun-grammar) translates as the following:
```cobol
PROGRAM-ID. function-name.
DATA DIVISION.
    WORKING-STORAGE SECTION.
        your data.
PROCEDURE DIVISION
    USING **list of parameter-name**
    RETURNING parameter-name
    .
         (type)cobol statements*
END PROGRAM.
```
### Rules
See detailled codegen rules here: [TypeCobolProcedureFunctionSyntax](https://github.com/TypeCobolTeam/TypeCobol/wiki/TypeCobolProcedureFunctionSyntax)

* **F27** The procedure or function declaration header becomes a program identification header with neither `INITIAL`, `RECURSIVE` or `COMMON` phrase, nor authoring properties. The information regarding the procedure or function access modifier is not translatable and is therefore lost.
* **F28** Each section of the `DATA DIVISION` will only be present in the generated code if it was present in the original code.
* **F29** Each section of the `DATA DIVISION` is translated with no additional consideration than what is described in [TypeCobol Types codegen](Cobol02TYPEDEF#codegen).
* **F30** All `INPUT` and `output` parameters are be translated using the `USING` phrase, in the following order: `USING input-parameter* output-parameter*`
* [[http://pokemon-revolution-online.net/Forum/ext/rmcgirr83/genders/images/icon_gender_x.png]]
 **F31** The return code is translated using the `RETURNING` phrase.