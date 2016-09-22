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

* __TCERR_IMPLICIT_PARAGRAPH__ An paragraph used to manage error must be present in all programs, functions and procedures. By default, this paragraph is implicit and is always named `TC-STANDARD-ERROR-MANAGEMENT`. If another paragraph have the same name, there must be an error.

* __TCERR_OVERRIDE_IMPLICIT_PARAGRAPH__ The implicit paragraph used to manage error can be changed. The sentence `error procedure is *MY-PARAGRAPH*` must be declared in identification division *TODO specify exactly where*

# __This page is a work in progress__