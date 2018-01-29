Rules:
- [ ] **POINTER_SET_UP_BY** standard pointer of Cobol 85 declared in level 01 to 49 can be use in instruction `SET UP BY` and `SET DOWN BY` like index.
   -  Forbird this syntax with pointer declared in level 77
- [ ] **POINTER_CGEN_DECLARATION** if a pointer is used in a `SET UP/DOWN BY`, then it's declaration is redefined. 
   - The name of the redefines, is the 22 first characters of the pointer followed by a hash of 8 characters of the unique name of the pointer.
   - The picture clause is `pic 9(05) comp-5`
- [ ] **POINTER_CGEN_USAGE** the instruction `SET UP/DOWN BY` must use the redefined name