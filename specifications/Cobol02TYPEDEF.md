# `TYPEDEF` clause (from Cobol 2002)

`TYPEDEF` can be used to create user-defined data types.
User-defined data types are elementary or group items defined in `WORKING-STORAGE`, `LOCAL-STORAGE`, `LINKAGE` or `FILE` sections.
These type definitions act like templates that can be used, using the `TYPE` clause, to define new data items. 

__Format : `TYPEDEF` clause__
```cobol
type-name (IS) TYPEDEF (STRONG)
```

1\.  `TYPEDEF` clause must immediately follow type-name.
*(source page 290 of ISO Cobol 2014)*  

2\. `TYPEDEF` clause can only be used for level `01` entries
*(source page 290 of ISO Cobol 2014)* 

3\. Type-name can be an elementary or group item; for group-items all subordinate items of the group are part of the type declaration

4\. `TYPEDEF` clause cannot be specified in the same data description entry as following entries
 1. `EXTERNAL`
 2. `REDEFINES`

*(source page 289-290 of ISO Cobol 2014)* 


5\. `TYPEDEF` clause can only be specified in the `WORKING-STORAGE`, `LOCAL-STORAGE`, `LINKAGE`, or `FILE` sections of a program.

6\. If the `TYPEDEF` clause is specified with the `GLOBAL` clause, the scope of the `GLOBAL` clause applies to the type-name, and to any data items subordinate to the type-name. The `GLOBAL` attribute is not acquired by a data item that is defined using a global type-name within a `TYPE` clause

7\. Group items can be strongly or weakly typed. A typed group item is strongly typed in any of the following cases:
  1. The item is described with a `TYPE` clause that references a type declaration specifying the `STRONG` phrase.
  2. The item is subordinate to a group item described with the `TYPE` clause that references a type declaration specifying the `STRONG` phrase.

8\. Elementary items cannot be strongly typed.

9\. The data description entry of a strongly-typed group item cannot contain a VALUE clause, nor can the item be
a conditional variable. 

*(source page 807 of ISO Cobol 2014)* 

10\. Strongly-typed group items and elementary items subordinate to strongly-typed group items cannot be any of
the following: 
  1. implicitly or explicitly redefined
  2. renamed in whole or in part
  3. reference modified, except for elementary items of category alphabetic, alphanumeric, boolean and
national. 

  *(source page 807 of ISO Cobol 2014)* 

11\. A strongly-typed group item may be referenced as a receiving operand only in one of the following:
  1. a program, function or method activation as a formal parameter or returning item
  2. an INITIALIZE statement
  3. A MOVE statement
  4. a READ statement
  5. a RELEASE statement with the FROM phrase
  6. a RETURN statement
  7. a REWRITE statement with the FROM phrase
  8. the data item referenced in the DESTINATION clause of an element of the operand of a VALIDATE
statement
  9. the subject of a data description entry that contains a VALIDATE-STATUS clause that references the
element of the operand of a VALIDATE statement.
  10. a WRITE statement with the FROM phrase.

*(source page 807 of ISO Cobol 2014)* 


12\. A strongly-typed group item can be compared only with another strongly-typed group item of the same type. 
*(source page 807 of ISO Cobol 2014)* 
