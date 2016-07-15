# Procedure

__Format : procedure__
```cobol
CALL procedure-name(param1, param2, param3, xxx, paramN) output(outParam1, outParam2, outParam3, outXxx, outParamN)
```

##### Return code
Each function should have the return code as an output parameter. Note that TypeCobol doesn't enforce that.
*TODO: see if we can enforce that.*




 you need to separate parameters with commas (`,`).



Where to put this declaration?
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
