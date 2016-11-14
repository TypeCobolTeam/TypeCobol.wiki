# Detailled rules of procedures and functions syntax 

#### Table of Contents
* [How to call a function or procedure](#call)
* [How to declare a function or procedure](#declaration)
* [Code generation](#codegen)

<a name="call"/>
#How to call a function or procedure

## Procedure
```cobol
CALL procedure-name INPUT      inputParam1 ... inputParamN
                    INOUT      inoutParam1 ... inoutParamN
                    OUTPUT     outParam1   ... outParamN
end-call
if procedure-name::error-code = '0000'
   ... return OK
else 
   ... return KO, handle error
end-if
```

## Functions
```cobol
FUNCTION function-name (param1, param2, param3, ... paramN)
```
This syntax is the same as the syntax for COBOL intrinsic functions and can be used in the same contexts. In particular:
  * __TCRFUN_TCFUNC_WHERE_COBOL85FUNC___ a custom function can be called as part of any statement where an COBOL 85 intrinsic function call would be acceptable. **TODO: see if we can allow intrinsic functions in more contexts than COBOL 85.**
  * __TCRFUN_OPTIONAL_FUNCTION__ the `FUNCTION` keyword is optional
However, if there is any ambiguity about *function-name*, the function call must be qualified as described in [[Namespaces & imports|Namespaces]].

### Alternate call for function
__TCRFUN_FUNC_ALLOW_CALL__ Functions can also be called like a procedure. This syntax make it easier to test the error-code.
```cobol
CALL function-name INPUT      inputParam1, ... inputParamN
                   RETURNING  returningParameter 
end-call
if function-name::error-code = '0000'
   ... return OK
else 
   ... return KO, handle error
end-if
```

##Common rules for functions and procedures calls

* **TCRFUN_DECLARE_FUNCTION_OR_PROCEDURE**  
A function is declared using the `DECLARE FUNCTION` statement.
A procedure is declared using the `DECLARE PROCEDURE` statement.
The `FUNCTION` or `PROCEDURE` keywords are not mandatory. If both of these keywords are omitted, the following rules apply:
  * The nature of what is declared is decided according to the rules **TCRFUN_NO_INOUT_OR_OUTPUT_FOR_FUNCTIONS** and **TCRFUN_NO_RETURNING_FOR_PROCEDURES**.
  * If the parameter list declaration uses both the `RETURNING` keyword and any of the `INOUT` or `OUTPUT` keywords, the `DECLARE` statement will be in error, as what is declared cannot be either a function or a procedure.
  * If there are only _input_ parameters (or no parameter at all) and no _inout_, _output_ or _returning_ parameter, the `FUNCTION` keyword is assumed.

* __TCRFUN_FUNC_COMMA_SEPARATOR__  You need to separate parameters with a comma (`,`).
* __TCRFUN_INPUT_ALL_BY__ input parameters can be passed 'BY VALUE', 'BY CONTENT' or 'BY REFERENCE'
* __TCRFUN_INOUT_OUT_ONLY_BY_REFERENCE__ inout and output parameters can only be passed by reference.
 * Neither `BY REFERENCE`, nor `BY VALUE`, nor `BY CONTENT` can be specified: `BY REFERENCE` is implied in all cases.

* __TCRFUN_PARAMETER_MATCHING__ The caller must provide the exact number of parameters and each parameter must match the type of function/procedure prototype. Rules for type matching are:
 * The type must be equal (Literal, Number, ...)
 * The logical size (without any concern about comp-*) must identical
 * For input and inout parameters, the physical compression must be equals too (same comp-* between caller and callee)

<a name="declaration"/>
#How to declare a function or procedure

##Procedure declaration
```cobol
DECLARE PROCEDURE procedure-name PRIVATE|PUBLIC
  INPUT       <parameter descriptions>
  INOUT       <parameter descriptions>
  OUTPUT      <parameter descriptions>
  ERROR-CODE  <error-code values description>.

DATA DIVISION.
    WORKING-STORAGE SECTION.
        <data declaration(s)>
PROCEDURE DIVISION.
        <COBOL and/or TypeCobol statement(s)>
END-DECLARE.
```

##Function declaration
```cobol
DECLARE FUNCTION function-name PRIVATE|PUBLIC
  INPUT       <parameter descriptions>
  RETURNING   <parameter-name>
  ERROR-CODE  <error-code values description>.

DATA DIVISION.
    WORKING-STORAGE SECTION.
        <data declaration(s)>
PROCEDURE DIVISION.
        <COBOL and/or TypeCobol statement(s)>
END-DECLARE.
```

## Common rules for procedure and function declaration
The declaration of a procedure or a function in TypeCobol follows the same rules as the declaration of a nested program in COBOL 85, with the following differences:

* __TCRFUN_FIXED_FORMAT__ In fixed column format, all keywords related to function or procedure, can start at any column between columns 8 and 72 included.

* __TCRFUN_NO_DEFAULT_ACCESS_MODIFIER__ There must be exactly one of the `PRIVATE` or `PUBLIC` phrases. There is no « default » access modifier.
  * The `PUBLIC` phrases gives a public visibility to the procedure or function.
  * The `PRIVATE` phrases gives a private visibility to the procedure or function. Only the enclosing program or others procedures and functions inside the same program can call it.

* __TCRFUN_DOTS__ A `.` is mandatory only after the parameters and return-code declaration.

* __TCRFUN_NO_DOT_AFTER_VISIBILITY__ There is no dot after function or procedure visibility.

* __TCRFUN_NO_PERFORM_OF_ENCLOSING_PROGRAM__  
A function or procedure cannot use any `PERFORM` statement that targets a paragraph or section of the enclosing program.

### Parameters description (input, inout, output and returning):
* __TCRFUN_PARAMETER_DECLARATION_ORDER__ Parameters are always declared in this order: input, inout, output, returning.

* __TCRFUN_PARAMETER_DESCRIPTION__ A parameter description must contains the following:
  * a parameter name (ex: `dateToConvert`)
  * either one `PICTURE` clause or one `TYPE` clause
  * Restrictions:
    - No level descriptor, except for level `88`. Level `01` is implied in all cases when `88` is not present.
    - No `REDEFINES`
    - No `RENAMES`
    - Neither `FILLER` nor unnamed variables
    - Neither `GLOBAL` nor `EXTERNAL`
    - Neither `BY REFERENCE`, nor `BY VALUE`, nor `BY CONTENT` can be specified: `BY REFERENCE` is implied in all cases.

* __TCRFUN_0_TO_N_PARAMETERS__
Lists of _input_, _inout_ and _output_ parameters can contain 0 to N parameters.
  * The list of _input_ parameters can be empty. In this case, the function/procedure takes no _input_ parameters and the `INPUT` keyword must not be used.
  * The list of _inout_ parameters can be empty. In this case, the procedure takes no _inout_ parameters and `INOUT` keyword must not be used.
  * The list of _output_ parameters can be empty. In this case, the procedure takes no _output_ parameters and `OUTPUT` keyword must not be used.

* __TCRFUN_NO_INOUT_OR_OUTPUT_FOR_FUNCTIONS__
  A function can only declare _input_ parameters (using the `INPUT` clause) and one _returning_ parameter (using the `RETURNING` clause). A function cannot declare _inout_ or _output_ parameters.

* __TCRFUN_NO_RETURNING_FOR_PROCEDURES__ A procedure cannot have a _returning_ parameter.

* __TCRFUN_0_TO_1_RETURNING_PARAMETER__ A function has exactly one returning parameter. The declaration of returning parameter is mandatory, but it can be omitted (`RETURNING OMITTED`).

* __TCRFUN_NO_COPY_IN_PARAMETERS__ The `COPY` keyword is forbidden inside parameters declaration.



#### Level 88 parameter description
__TCRFUN_LEVEL_88_PARAMETERS__ Level 88 parameters are declared like a standard COBOL 85 parameters:
**TODO: see if we can provide enum grammar, instead of levels 88 **
```cobol
DECLARE FUNCTION function-name PRIVATE
  input     typeOfTransportpic X
              88 typeOfTransport-Car  value 'C'
              88 typeOfTransport-Bike value 'B'.
``` 

### Error-code values
* __TCRFUN_ERROR_CODE_DECLARATION_ORDER__ error-code values are always declared after input, inout, output and returning parameters.
* __TCRFUN_ERROR_CODE_OPTIONAL__ Error-code declaration is optional for procedure and function.

See page [Error](https://github.com/TypeCobolTeam/TypeCobol/wiki/TypeCobolErrorSyntax) for more details about error management.

### Other Rules:
<a name="TCRFUN_DECLARATION_AS_NESTED_PROGRAM"/>
__TCRFUN_DECLARATION_AS_NESTED_PROGRAM__ A procedure or a function is declared like a nested program. The declaration is inside the procedure division and outside of any section or paragraph.

Compared to a nested program declaration, a procedure or function declaration has the following exceptions:
* __TCRFUN_DECLARATION_NO_IDENTIFICATION_DIVISION__ There is no `IDENTIFICATION DIVISION`
* __TCRFUN_DECLARATION_NO_ENVIRONMENT_DIVISION__ There is no `ENVIRONMENT DIVISION`
* Inside the `DATA DIVISION`:
  * __TCRFUN_DECLARATION_NO_FILE_SECTION__  There is no `FILE SECTION`
  * Restricted data declaration inside `WORKING-STORAGE`, `LOCAL-STORAGE` and `LINKAGE` 
    * __TCRFUN_DECLARATION_NO_GLOBAL__ `GLOBAL` are not allowed
    * __TCRFUN_DECLARATION_NO_EXTERNAL__ `EXTERNAL` are not allowed 
    * __TCRFUN_DECLARATION_NO_DUPLICATE_NAME__ No `LINKAGE SECTION` item can have the same name as a parameter declared as `INPUT`, `OUTPUT`, `INOUT` or `RETURNING`.
* `PROCEDURE DIVISION` is equivalent to COBOL 85 program, with the following exceptions:
    * __TCRFUN_DECLARATION_NO_USING__ The `USING` phrase is not allowed.
    * __TCRFUN_DECLARATION_NO_DECLARATIVES__ [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
`DECLARATIVES` are not allowed.
* __TCRFUN_MANDATORY_END_DECLARE__ The `END-DECLARE.` phrase is mandatory.


##Where to put this declaration?
It depends on the procedure visibility: *private* or *public*

#### Private procedure 
Private procedure declaration must be put outside paragraph and section declaration.

```Cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. TypeCobol.
data division.
working-storage section.
01 a pic 9(04).
01 b pic 9(04).
01 c pic 9(04).
PROCEDURE DIVISION.
   move 1 to a
   move 2 to b
   perform MyParagraph
.
MyParagraph.
   CALL MyProcedure input(a, b)
                    output(c)
.
declare procedure MyProcedure private
  input  param1 pic 9(04)
         param2 pic 9(04)
  output outParam1 pic 9(04).
procedure division.
   compute outParam1 = param1 + param2 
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
 input  param1    pic 9(04)
 output outParam1 pic 9(04).
procedure division.
   ...
   .
end-declare.
declare function MyPublic public
 input     param1 9(04)
 returning result type bool.
 procedure division.
   ...
   .
end-declare.
.
END PROGRAM.
```




<a name="codegen"/>
#Code generation
Each TypeCobol function or procedure translate in COBOL 85 into a program.
This program is nested in the same `PROCEDURE DIVISION` as the original function or procedure.

### Example
```cobol
DECLARE FUNCTION MyProcedure PRIVATE
  INPUT  param1    PIC 9(04)
  OUTPUT outParam1 PIC 9(04).
  PROCEDURE DIVISION.
   ...
   .
END-DECLARE.
DECLARE FUNCTION MyPublic PUBLIC
  INPUT param1 PIC 9(04)
  RETURNING result TYPE bool.
  PROCEDURE DIVISION.
   ...
   .
end-declare.
```
is translated into this COBOL 85 code:
```cobol
PROGRAM-ID. MyProcedure.
  DATA DIVISION.
  LINKAGE SECTION.
    01 param1    PIC 9(04).
    01 outParam1 PIC 9(04).
  PROCEDURE DIVISION
    USING BY REFERENCE param1 outParam1
  .
   ...
END PROGRAM.
PROGRAM-ID. function-name.
  DATA DIVISION.
  LINKAGE SECTION.
    01 param1 PIC 9(04).
    01 result-value PIC X VALUE LOW-VALUE.
      88 result       VALUE 'T'.
      88 result-false VALUE 'F'.
  PROCEDURE DIVISION
    USING param1
    RETURNING BY REFERENCE result-value
  .
    ...
END PROGRAM.
```


* __TCRFUN_CODEGEN_AS_NESTED_PROGRAM__ The procedure or function declaration header becomes a program identification header with neither `INITIAL`, `RECURSIVE` or `COMMON` phrase, nor authoring properties. The information regarding the procedure or function access modifier is not translatable and is therefore lost.
* __TCRFUN_CODEGEN_NO_ADDITIONAL_DATA_SECTION__ Each section of the `DATA DIVISION` will only be present in the generated code if it was present in the original code.
* __TCRFUN_CODEGEN_PARAMETERS_IN_LINKAGE_SECTION__ Each `INPUT`, `OUTPUT`, `INOUT` or `RETURNING` parameter is generated as an entry of the `LINKAGE SECTION` of the generated nested program, if a data description entry with the same name is not already present.
* __TCRFUN_CODEGEN_DATA_SECTION_AS_IS__ Each entry in a section of the `DATA DIVISION` already present in the TypeCobol source code is translated with no additional consideration than what is described in [TypeCobol Types codegen](Cobol02TYPEDEF#codegen).
* __TCRFUN_CODEGEN_PARAMETERS_ORDER__ All `input`, `inout`and `output` parameters are translated using the `USING` phrase, in the following order: `USING input-parameter* inout-parameters* output-parameter* return-code`
* __TCRFUN_CODEGEN_RETURNING_PARAMETER__ The returning parameter is translated using the `RETURNING` phrase.
