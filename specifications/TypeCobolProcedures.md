#### Table of Contents
* [Motivation](#introduction)
* [Terms & definitions](#terms)
* [Syntax](#syntax)
* [COBOL equivalent](#codegen)



<a name="introduction"/>
## Introduction and motivation

TypeCobol provides a fast and reliable way to implement and call simple (stackless) cutom-designed functions and procedures.

__TODO__ _explain why it's neat_



<a name="terms"/>
## Terms and definitions

### Function
A function is defined by:
* a name
* a **library**
* a list of **0..n** **input parameters**
* **0..1** **output parameter**
* a **return code**

### Procedure
A procedure is defined by:
* a name
* a **library**
* a list of **0..n** **input parameters**
* a list of **0..n** **output parameters**
* a **return code**

### Library
The program containing a given **function/procedure** definition.
#### Namespaces
TypeCobol [[namespaces|TypeCobolNamespaces]] are structured as hierarchies to allow reuse of names in different contexts. 
They group **functions/procedures** around a particular functionality and avoid name collisions.
#### Standard library
TypeCobol provides out-of-the box, ready for production functions and procedures via it standard library.
These are called TypeCobol « Intrinsic » functions.
The TypeCobol standard libray namespace is __TODO__.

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



<a name="syntax"/>
## Syntax
A procedure declaration section looks a bit like a nested program:
it must indicate the procedure input and output parameters,
and it has all it needs to fill its interface contract.

### Grammar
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
* **P01** There is no `IDENTIFICATION DIVISION`
* **P02** There is no `ENVIRONMENT DIVISION`
* Inside the `DATA DIVISION`:
  * **P03** There is no `FILE SECTION`
  * [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
**P04** There can be only zero or one `WORKING-STORAGE SECTION`.
  * [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
**P05** If present, the `WORKING-STORAGE SECTION` must be declared before the `LOCAL-STORAGE SECTION` and the `LINKAGE SECTION`.
  * [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
**P06** There can be only zero or one `LOCAL-STORAGE SECTION`.
  * [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
**P07** If present, the `WORKING-STORAGE SECTION` must be declared before the `LINKAGE SECTION`.
  * [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
**P08** The `LINKAGE SECTION` can be omitted ; in this case, the function/procedure doesn't take any input or output parameter.
  * Inside the `LINKAGE SECTION`:
    * [[http://pokemon-revolution-online.net/Forum/ext/rmcgirr83/genders/images/icon_gender_x.png]] **P09** Each data declared in the `LINKAGE SECTION` must be an input or output parameter, or have each of its direct or indirect subordinates be an input or output parameter.
    * **P10** `REDEFINES` are not allowed
    * **P11** `RENAMES` are not allowed
    * **P12** `FILLER` are not allowed
    * **P13** Unnamed variables are not allowed
    * **P14** `GLOBAL` are not allowed
    * **P15** `EXTERNAL` are not allowed
* Inside the `PROCEDURE DIVISION`:
  * **P16** [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
`DECLARATIVES` are not allowed.
  * **P17** All input or output parameters must be fully qualified, either via the `IN|OF` phrases or via the `::` operator.
  * **P18** The `INPUT` clause must declare at least one parameter.
  * **P19** The `INPUT` clause can be omitted ; in this case, the function/procedure takes no input parameter.
  * **P20** Input parameters can be received `BY REFERENCE` or `BY VALUE`.
  * **P21** [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
The `USING` phrase is synonymous with `INPUT`.
  * **P22** The `OUTPUT` clause must declare at least one parameter.
  * **P23** The `OUTPUT` clause can be omitted ; in this case, the function/procedure returns no parameter.
  * **P24** Output parameters are always received `BY REFERENCE`.
  * **P25** The `RETURNING` phrase is synonymous with `OUTPUT`.
  * **P26** A function can have zero output parameter or at most one output parameter.
  * **P27** A procedure can have zero or more output parameters.
  * [[http://pokemon-revolution-online.net/Forum/ext/rmcgirr83/genders/images/icon_gender_x.png]] 
what about the return parameter?
* **P28** [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
Is the `PRIVATE|PUBLIC` phrase mandatory? What is the default visibility if this phrase is omitted?
* [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
Please confirm there is a `.` after `PRIVATE|PUBLIC`
* **P29** [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
The `END-DECLARE.` phrase is mandatory.



<a name="codegen"/>
## COBOL equivalent
__TODO__