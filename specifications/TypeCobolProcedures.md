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
__TODO__



<a name="codegen"/>
## COBOL equivalent
__TODO__