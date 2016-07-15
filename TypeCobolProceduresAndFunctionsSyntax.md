**NOTE: this page is a work in progress. The content can still change entirely at any time **

#### Table of Contents
* [How to call a function or procedure](#call)
* [How to declare a function or procedure](#declaration)
* [Code generation](#codegen)

<a name="call"/>
#How to call a function or procedure

## Procedure
[[http://pokemon-revolution-online.net/Forum/ext/rmcgirr83/genders/images/icon_gender_x.png]] **TODO need to decide between:**
```cobol
CALL procedure-name input (input-param1, input-param2, input-paramN)
                    inout (inoutParam1, inoutParam2, inoutParamN)
                    output(outParam1, outParam2, outParamN)
```

```cobol
CALL procedure-name(input: input-param1, input-param2, input-paramN, inout: inoutParam1, inoutParam2, inoutParamN,
                    output: outParam1, outParam2, outParamN)
```

```cobol
CALL procedure-name(input-param1, input-param2, input-paramN, inout: inoutParam1, inout: inoutParam2, inout: inoutParamN,
                    output: outParam1, output: outParam2, output: outParamN)
```

## Functions
```cobol
FUNCTION function-name (param1, param2, param3, xxx, paramN)
```
Note that `FUNCTION` if optional. **TODO: we first need to clarify how namespaces and imports works**
This syntax is the same as the syntax for COBOL intrinsic functions and can be used in the same contexts (in particular as part of any statement where an intrinsic function would be acceptable).
**TODO: see if we can allow intrinsic functions in more contexts than Cobol 85.**


##Common rules for functions and procedures calls
### Return code
Each function should have the return code as an output parameter. Note that TypeCobol doesn't enforce that.
*TODO: see if we can enforce that.*


##Parameters
* You need to separate parameters with commas (`,`).
* input parameters can passed `by reference`, or `by content`.
 * `By value` can't be used.
 * These *by phrases* are transitive across the parameters like standard Cobol 85.
* output parameters can only be passed by reference. `By reference` can't be specified, it's implied.



<a name="declaration"/>
#How to declare a function or procedure
**TC_PF_R01** A procedure or a function is declared like a nested program. The declaration is inside the `procedure division` and outside of any `section`or `paragraph`

##Procedure declaration
```cobol
DECLARE PROCEDURE procedure-name PRIVATE|PUBLIC
  input       **list of parameter description**
  intout      **list of parameter description**
  output      **list of parameter description**
  return-code **list of return-code**.

DATA DIVISION.
    working-storage section.
        your data.
PROCEDURE DIVISION.
        (type)cobol statements*
END-DECLARE.
```

##Function declaration
```cobol
DECLARE FUNCTION function-name PRIVATE|PUBLIC
  input     **list of parameter descriptione**
  returning **parameter-name**.

DATA DIVISION.
    working-storage section.
        your data.
PROCEDURE DIVISION.
        (type)cobol statements*
END-DECLARE.
```

## Common rules for procedure and function declaration
The declaration of a procedure or a function in TypeCobol follows the same rules as the declaration of a nested program in Cobol 85, with the following differences:

* **TC_PF_R02** There must be exactly one of the `PRIVATE` or `PUBLIC` phrases. There is no « default » access modifier.
  * The `PUBLIC` phrases gives a public visibility to the procedure or function.
    * **TC_PF_R03** If you declare a `PUBLIC` procedure or function, then you can't write any section or paragraph inside the same `PROCEDURE DIVISION`. Instead, all the code inside this `PROCEDURE DIVISION` must be put inside procedures or functions declaration. This ensures the only way to use your code is through a `PUBLIC` procedure or function. **TODO Explain why/document it, make a link to the page that explains why** 
  * The `PRIVATE` phrases gives a private visibility to the procedure or function. Only the enclosing program or others procedures and functions inside the same program can call it.

### Parameters description (input, inout, output and returning):
**TC_PF_R05** Parameters are always declared in this order: input, inout, output, returning

**TC_PF_R06** A parameter description must contains the following:
* a parameter name (ex: `dateToConvert`)
* a picture description (ex: `pic X`, `pic 9(05)`)
* Restrictions:
   - No level descriptor, except for level 88.
    - No redefines
    - No renames
    - No filler or unnamed variables
    - No global or external 
    - No `by reference` or `by value` clause
       * `by reference` is implied for all parameters. (*Note that the caller can use `by content`*)

* **TC_PF_R07** List of input, inout and output parameters can contains 0 to N parameters.
* **TC_PF_R08** A function can't have inout or output parameters.
* **TC_PF_R09** A procedure can't have a returning parameter.

* **TC_PF_R10** List of input parameters can be empty. In this case the function/procedure takes no input parameters and the `input` keyword can be omitted.
* **TC_PF_R11** List of inout parameters can be empty. In this case the procedure takes no inout parameters and `inout` keyword can be omitted.
* **TC_PF_R12** List of output parameters can be empty. In this case the procedure takes no output parameters and `output` keyword can be omitted.

* **TC_PF_R13** A function have exactly one *returning parameter*. The declaration of returning parameter is mandatory, but it can be omitted (`returning omitted`)



#### Level 88 parameter description
**TC_PF_R14** Level 88 parameters are declared like a standard Cobol 85 parameters:
**TODO: see if we can provide enum grammar, instead of levels 88 **
```cobol
DECLARE FUNCTION function-name PRIVATE
  input     typeOfTransportpic X.
              88 typeOfTransport-Car  value 'C'.
              88 typeOfTransport-Bike value 'B'.
``` 

###return code
* [[http://pokemon-revolution-online.net/Forum/ext/rmcgirr83/genders/images/icon_gender_x.png]] **TC_PF_R20**  Return codes are treated as a special output parameter.
* **TC_PF_R21**  return codes are always declared after input, inout, output and returning parameters.
* **TC_PF_R22** This is mandatory for procedure.
* **TC_PF_R23** A function can have return codes?

*TODO: need to clarify of return codes works.*

### Other Rules:
* **TC_PF_R30** There is no `IDENTIFICATION DIVISION`
* **TC_PF_R31** There is no `ENVIRONMENT DIVISION`
* Inside the `DATA DIVISION`:
  * **TC_PF_R32**  There is no `FILE SECTION`
  * [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]] Restricted data declaration inside `working-storage`, `local-storage` and `linkage section`:
    * **TC_PF_R33**  `REDEFINES` are not allowed
    * **TC_PF_R34**  `RENAMES` are not allowed
    * **TC_PF_R35**  `FILLER` are not allowed
    * **TC_PF_R36**  Unnamed variables are not allowed
    * **TC_PF_R37**  `GLOBAL` are not allowed
    * **TC_PF_R38**  `EXTERNAL` are not allowed 
* `Procedure division` is equivalent to Cobol 85 program, except:
    * **TC_PF_R41**  you can't use `using` phrase.
    * **TC_PF_R42**  [[http://www.teamtown.com/happinesslocator/images/qm_icon.gif]]
`DECLARATIVES` are not allowed.
* **TC_PF_R45**  The `END-DECLARE.` phrase is mandatory.

####Data description inside procedures and functions
Data description inside `working-storage`, `local-storage` and `linkage section` have the following grammar:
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



##Where to put this declaration?
It depends on the procedure visibility: *private* or *public*

#### Private procedure 
Private procedure declaration must be put outside paragraph and section declaration.

```Cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. TypeCobol.
PROCEDURE DIVISION.
   move a to b
   perform MyParagraph
.
MyParagraph.
   CALL MyProcedure(a, b, output: c)
.
declare procedure MyProcedure private
 data division.
  linkage section.
    01 param1 pic 9(04).
    01 param2 pic 9(04).
    01 outParam1 pic 9(04).
    01 outParam2 pic 9(04).
    01 outParam3 pic 9(04).
procedure division input  param1
                          param2
		   output outParam1 
                          outParam2 
                          outParam3.
   move 1 to outParam1
   move 2 to outParam2
   move 3 to outParam2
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
 data division.                       
  linkage section.
    01 param1    pic 9(04).
    01 outParam1 pic 9(04).
procedure division input  param1
		   output outParam1.
   ...
   .
end-declare.
declare function MyPublic Procedure public
 data division.
  linkage section.
    01 param1pic 9(04).
 procedure division input param1.
   ...
   .
end-declare.
.
END PROGRAM.
```
