"bool" will be an intrinsic type of TypeCobol . A boolean will be limited to two values (TRUE and FALSE); this is not possible with current COBOL 85 syntax.
Format : 	
```cobol
01 Identifier TYPE bool.
```

Main usages are:
```cobol
SET Identifier to TRUE
Set Identifier to false
move true      to identifier
move false     to identifier
if identifier
if identifier = true
if not identifier
if identifier = false
when identifier
```

As content of a boolean should be restricted to values ‘TRUE’ and ‘FALSE’ , TypeCobol parser must include specifics controls for Bool type :
-	TypeCobol parser should prevent usage of Move to the elementary item
-	(except MOVE from another Boolean or, for TypeCOBOL extension, MOVE TRUE or MOVE FALSE)
-	Typecobol should also warn when using a statement that might alter the boolean values 
 -	Move to a group containing a boolean 
 -	Initialize of a group with Booleans



#Translation

##Translation in Cobol 85
It will be translated in COBOL 85 as 
```cobol
01 Identifier-value PIC X value low-value.
88 Identifier value ‘T’.
88 Identifier-false value ‘F’.
```
###Set
```cobol
SET Identifier to TRUE	remains the same in COBOL
SET Identifier to FALSE	will be translated as ‘SET Identifier-false’ to TRUE’
```

##Cobol 2002
Note that in Cobol 2002, you can use "set to false", so type bool will be translated to:
```cobol
01               pic X value low-value.
  88 Identifier        value 'T' false 'F'.
```
 
