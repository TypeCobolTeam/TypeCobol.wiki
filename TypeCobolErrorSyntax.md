# __This page is a work in progress__

# Error code in TypeCobol
* __TCERR_INTRINSIC_TYPE__ Error are represented with the intrinsic type _ErrorCode_. This type is defined like this:
```cobol
01 ErrorCode TYPEDEF STRONG.
   05 code pic X(04).
```

* __TCERR_IMPLICIT_ERRORCODE_VAR__ All functions, procedures and procedure division of a program can access an implicit variable always named "ErrorCode". This variable is declared with a private scope (not GLOBAL or EXTERNAL). This variable is for internal use and to call other functions/procedure/program. This variable can't be received as a parameter.

* __TCERR_IMPLICIT_ERRORCODE_PARAM__ All functions and procedures have a special parameter named ErrorCode. If another parameter is also named "ErrorCode", there must be an error.
All call to a function or procedure must pass this ErroCode variable.
After the call to a function or procedure, you can then use the syntax:
```cobol
Call getCurrentDate returning xxx
If getCurrentDate::ErrorCode not = OK
    error, by default call the paragraph used to manage error.
Else
    Ok, continue
End-if
```

* __TCERR_IMPLICIT_PARAGRAPH__ An paragraph used to manage error must be present in all programs, functions and procedures. By default, this paragraph is implicit and is always named `TC-STANDARD-ERROR-MANAGEMENT`. If another paragraph have the same name, there must be an error.

* __TCERR_OVERRIDE_IMPLICIT_PARAGRAPH__ The implicit paragraph used to manage error can be changed. The sentence `error procedure is *MY-PARAGRAPH*` must be declared in identification division *TODO specify exactly where*

* __TCERR_ERROR_AFTER_FUNCTION__ When a function is called an there is an error, the paragraph used to manage error must be called.

* __TCERR_DECLARE_EXPECTED_ERRORS__ Function and procedure can declare ErrorCode that the caller should test.
These are the errors the callee knows that will probably happen.
Syntax to declare there ErrorCode is:
```cobol
declare function MyFunction PUBLIC
     input 
     returning
     error ErrorCode::Code-NotFound ErrorCode::Code-DatabaseNotAvailable '7894'

end-declare
```
`Error` keyword must be followed by either:
* ErrorCode::Code 88 level values
* Literal of length 4 


# __This page is a work in progress__