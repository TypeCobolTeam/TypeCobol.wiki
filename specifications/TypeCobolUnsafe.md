'MOVE statement' and 'strong typed groups' backgound

```cobol
move identifier-1               to identifier-2
move literal-1                  to identifier-2
move corresponding identifier-1 to identifier-2
```

#Cobol 2002 rules
As a consequence of the Strong property of a receiver group (identifier-2), all sender items needs to be declared as a group-item of the same type as identifier-2. 
In some case it is however necessary to initialize a group item, to do this a new option of the 'MOVE' statement' will be introduced in TypeCobol to authorize the MOVE. This should be used in limited stattements (otherwise it is better to declare identifier-2 without the Strong property).

#TypeCobol rules
## unsafe keyword
```cobol
move unsafe identifier-1               to identifier-2
move unsafe literal-1                  to identifier-2
```
The unsafe keyword inhibit the strong type check. 
* If receiver (identifier-2) of a move references a strongly-typed group item, sender (identifier-1) can be described without a type or with a different type
* If sender (identifier-1) is described as a group-item of the same type or if receiver (identifier-2) is not described as a strongly-typed group item, then a warning should be issued to specify that in this case the **unsafe** keyword is useless
