#### Table of Contents
* [Motivation](#introduction)
* [Terms & definitions](#terms)
* [Syntax](#syntax)
* [Code generation](#codegen)



<a name="introduction"/>
## Introduction and motivation

TypeCobol provides a fast and reliable way to implement and call simple (stackless) cutom-designed functions and procedures.

__TODO__ _explain why it's neat (⌒▽⌒)☆_



<a name="terms"/>
## Terms and definitions

### Function
A function is defined by:
* a name
* a **library**
* an **access modifier**
* a list of **0..n** **input parameters**
* **0..1** **output parameter**
* [[http://pokemon-revolution-online.net/Forum/ext/rmcgirr83/genders/images/icon_gender_x.png]] a **return code**

### Procedure
A procedure is defined by:
* a name
* a **library**
* an **access modifier**
* a list of **0..n** **input parameters**
* a list of **0..n** **output parameters**
* [[http://pokemon-revolution-online.net/Forum/ext/rmcgirr83/genders/images/icon_gender_x.png]] a **return code**

### Library
The program containing a given **function/procedure** definition.
#### Namespaces
TypeCobol [[namespaces|TypeCobolNamespaces]] are structured as hierarchies to allow reuse of names in different contexts. 
They group **functions/procedures** around a particular functionality and avoid name collisions.
#### Standard library
TypeCobol provides out-of-the box, ready for production functions and procedures via it standard library.
These are called TypeCobol « Intrinsic » functions.
The TypeCobol standard libray namespace is [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]] *TCSL* (TypeCobol Standard Library).

### Parameter
A **function** or **procedure** can have any number of data parameters.
When you call a **function/procedure**, you can pass any data to it, provided each data is of the type defined in the **function/procedure** interface contract. You can pass identifiers or directly literals with no particular concern. If a **function/procedure** needs more than one parameter, you need to use the proper parameter separator.
Each parameter can be of any COBOL format or of any TypeCobol [[custom type|TypeCobolTypes]].

#### INPUT parameter
An input parameter is read-only for the **callee**.
It must be set by the **caller** to a value expected by the **calee** prior to the **function/procedure** call.
#### OUTPUT parameter
An output parameter should be written by the **callee** before the end of the **function/procedure** call.
#### INOUT parameter
An inout parameter is defined as input *and* output.
It must be set by the **caller** to a value expected by the **calee** prior to the **function/procedure** call, and should be written by the **callee** before the end of the **function/procedure** call.

#### Return code
A **function/procedure** call always returns from the **callee** to the **caller** at least one alphanumeric value.
This value is called the return code.
The return code should be equal to `ZERO` if all the mandatory terms of the interface contract are filled.
#### Receiving mode
Input parameters can be passed from the **caller** to the **callee** either by reference (default) or by value.
Output parameters are always passed by reference from the **callee** to the **caller**.

### Caller
The program containing a given **function/procedure** call.

### Callee 
The program containing a given **function/procedure** definition.

### Access modifier
A **function/procedure** has exactly one of the two following access modifiers: *private* or *public*.
* *public* makes the **function/procedure** visible to every program which has also access to its namespace.
* *private* maks the **function/procedure** visible inside its own library.


<a name="syntax"/>
## Syntax
A procedure declaration section looks a bit like a nested program:
it must indicate the procedure input and output parameters,
and it has all it needs to fill its interface contract.

### Grammar
<a name="procfun-grammar"/>
```cobol
DECLARE FUNCTION function-name PRIVATE|PUBLIC.
DATA DIVISION.
    WORKING-STORAGE SECTION.
        data-item-description-entry*
    LOCAL-STORAGE SECTION.
        data-item-description-entry*
    LINKAGE SECTION.
        data-item-description-entry*
PROCEDURE DIVISION
    INPUT|USING parameter-name+
    OUTPUT|RETURNING parameter-name+
    .
        sentence*
END-DECLARE.
```

### Rules
Here follow all the rules governing procedure or function declaration:
* **F01** [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
There must be exactly one of the `PRIVATE` or `PUBLIC` phrases.
  * The `PUBLIC` phrases gives a public visibility to the procedure or function.
    * [[http://pokemon-revolution-online.net/Forum/ext/rmcgirr83/genders/images/icon_gender_x.png]] **F02** If you declare a `PUBLIC` procedure or function, then you can't write any section or paragraph inside the same `PROCEDURE DIVISION`. Instead, all the code inside this `PROCEDURE DIVISION` must be put inside procedures or functions declaration. This ensures the only way to use your code is through a `PUBLIC` procedure or function.
  * The `PRIVATE` phrases gives a private visibility to the procedure or function.
    * **F03** A `PRIVATE` procedure or function must be declared outside of any paragraph or section.
* [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
Please confirm there is a `.` after `PRIVATE|PUBLIC`
* **F04** There is no `IDENTIFICATION DIVISION`
* **F05** There is no `ENVIRONMENT DIVISION`
* Inside the `DATA DIVISION`:
  * **F06** There is no `FILE SECTION`
  * [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
**F07** There can be only zero or one `WORKING-STORAGE SECTION`.
  * [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
**F08** If present, the `WORKING-STORAGE SECTION` must be declared before the `LOCAL-STORAGE SECTION` and the `LINKAGE SECTION`.
  * [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
**F09** There can be only zero or one `LOCAL-STORAGE SECTION`.
  * [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
**F10** If present, the `WORKING-STORAGE SECTION` must be declared before the `LINKAGE SECTION`.
  * [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
**F11** The `LINKAGE SECTION` can be omitted ; in this case, the function/procedure doesn't take any input or output parameter.
  * Inside the `LINKAGE SECTION`:
    * [[http://pokemon-revolution-online.net/Forum/ext/rmcgirr83/genders/images/icon_gender_x.png]] **F12** Each data declared in the `LINKAGE SECTION` must be an input or output parameter, or have each of its direct or indirect subordinates be an input or output parameter.
    * **F13** `REDEFINES` are not allowed
    * **F14** `RENAMES` are not allowed
    * **F15** `FILLER` are not allowed
    * **F16** Unnamed variables are not allowed
    * **F17** `GLOBAL` are not allowed
    * **F18** `EXTERNAL` are not allowed
* Inside the `PROCEDURE DIVISION`:
  * **F19** [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
`DECLARATIVES` are not allowed.
  * **F20** All input or output parameters must be fully qualified, either via the `IN|OF` phrases or via the `::` operator.
  * **F21** The `INPUT` clause must declare at least one parameter.
  * **F22** The `INPUT` clause can be omitted ; in this case, the function/procedure takes no input parameter.
  * **F23** Input parameters can be received `BY REFERENCE` or `BY VALUE`.
  * **F24** [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
The `USING` phrase is synonymous with `INPUT`.
  * **F25** The `OUTPUT` clause must declare at least one parameter.
  * **F26** The `OUTPUT` clause can be omitted ; in this case, the function/procedure returns no parameter.
  * **F27** Output parameters are always received `BY REFERENCE`.
  * **F28** The `RETURNING` phrase is synonymous with `OUTPUT`.
  * **F29** A function can have zero output parameter or at most one output parameter.
  * **F30** A procedure can have zero or more output parameters.
  * [[http://pokemon-revolution-online.net/Forum/ext/rmcgirr83/genders/images/icon_gender_x.png]] 
what about the return parameter?
* **F31** [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
The `END-DECLARE.` phrase is mandatory.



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
        data-item-description-entry*
    LOCAL-STORAGE SECTION.
        data-item-description-entry*
    LINKAGE SECTION.
        data-item-description-entry*
PROCEDURE DIVISION
    USING parameter-name+
    RETURNING parameter-name
    .
        sentence*
END PROGRAM.
```
### Rules
* **Fxx** The procedure or function declaration header becomes a program identification header with neither `INITIAL`, `RECURSIVE` or `COMMON` phrase, nor authoring properties. The information regarding the procedure or function access modifier is not translatable and is therefore lost.
* **Fxx** Each section of the `DATA DIVISION` will only be present in the generated code if it was present in the original code.
* **Fxx** Each section of the `DATA DIVISION` is translated with no additional consideration than what is described in [TypeCobol Types codegen](Cobol02TYPEDEF).
* **Fxx** Input parameters will be translated using the `USING` phrase. All original input parameters will be present in the generated code.
* Regarding output parameters:
  * **Fxx** A function output parameter, if present, will be translated using the `RETURNING` phrase.
  * **Fxx** A procedure output parameter, if there is only one, will be translated using the `RETURNING` phrase.
  * [[http://pokemon-revolution-online.net/Forum/ext/rmcgirr83/genders/images/icon_gender_x.png]] 
**Fxx** A procedure output parameters, if there are more than one, are not translatable and are therefore lost.