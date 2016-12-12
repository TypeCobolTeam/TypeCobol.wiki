Work in progress to explain all cases that CodeGen must handle


|Term   |Antlr | What should be done for Alpha|
|---	|--- |---    |
|Blank line | No | Create a Node and a CodeElement for the whole line |
|Debug line | No | Currently Debugging mode is not possible. Create a Node and a CodeElement for the whole line |
|Compiler directive on a single line with no other CE | Yes | Parsed by Antlr but no matching CE or Node. Create a Node and a CodeElement for the whole line. |
|Compiler directive on a multiple line with no other CE | Yes | Parsed by Antlr but no matching CE or Node. Create a Node and a CodeElement for all lines. |


##Blank line
```cobol
* This is a comment line
```
Generate exactly as input
```cobol
* This is a comment line
```

##Debug line
```cobol
D This is a Debug line
```
Generate exactly as input
```cobol
* This is a Debug line
```

##Compiler directive

###Compiler directive on a single line with no other Cobol code
```cobol
  replace ==:a:== by ==b==.
```
Generate exactly as input
```cobol
  replace ==:a:== by ==b==.
```
###Compiler directive on multiple lines with no other Cobol code
```cobol
  replace ==:a:== 
          by ==b==.
```
Generate exactly as input
```cobol
  replace ==:a:== 
          by ==b==.
```

###Compiler directive on a single with other Cobol code
```cobol
  01 MyData. COPY MyCopy.
```
Generate exactly as input
```cobol
  01 MyData. COPY MyCopy.
```


###Compiler directive on multiple lines with other Cobol code
```cobol
  01 MyData. COPY 
     MyCopy.
```
Generate exactly as input
```cobol
  01 MyData. COPY 
     MyCopy.
```