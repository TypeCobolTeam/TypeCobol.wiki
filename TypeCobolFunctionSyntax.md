##### Return code
Each function should have the return code as an output parameter. Note that TypeCobol doesn't enforce that.
*TODO: need to clarify. Technically we could allow one special output parameter for return code.
This could be the only output parameter.*




Where to put this declaration?
It depends on the function visibility: *private* or *public*

#### Private functions
Private functions declaration must be put outside paragraph and section declaration.

```Cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. TypeCobol.
PROCEDURE DIVISION.
   move a to b
   perform MyParagraph
.
MyParagraph.
   move MyFunction(c) to e
.
declare function MyFunction private
 data division.
  linkage section.
    01 param1 pic 9(04).
    01 param2 pic 9(04).
    01 returnParam pic 9(04).
procedure division input param1
                         param2
		   returning returnParam.
   if param1 = 0
      move 2      to returnParam
   else
      move param1 to returnParam
   end-if
   .
end-declare.
.
 END PROGRAM.
```

#### Public functions
If you want to declare at least one public function, then you can't write section or paragraph inside procedure division.
All code inside procedure division must be put inside functions or procedures declaration.
The only way to call your program is through a public function or procedure.

Technically all functions and procedure will be generated into a sub-programs and your procedure division will contains code to call theses sub-programs.

```Cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. TypeCobol.
PROCEDURE DIVISION.
declare function MyFunction private
 data division.                       
  linkage section.
    01 param1 pic 9(04).
    01 returnParam pic 9(04).
procedure division input param1
		   returning returnParam.
   if param1 = 0
      move 2      to returnParam
   else
      move param1 to returnParam
   end-if
   .
end-declare.
declare function MyPublicFunction public
 data division.
  linkage section.
    01 returnParam pic 9(04).
 procedure division returning returnParam.
   goback returning 3
   .
end-declare.
.
END PROGRAM.
```


## Code generation
Function are translated into sub-programs.
Each input parameters and the returning parameter will be standard pamareters.

As the returning parameter is expected as a parameter by function, it must be passed as a parameter Inside the call.