# `TYPEDEF` clause (from Cobol 2002)

`TYPEDEF` can be used to create user-defined data types.
User-defined data types are elementary or group items defined in `WORKING-STORAGE`, `LOCAL-STORAGE`, `LINKAGE` or `FILE` sections.
These type definitions act like templates that can be used, using the `TYPE` clause, to define new data items. 

__Format : `TYPEDEF` clause__
```cobol
type-name (IS) TYPEDEF (STRONG)
```

- `TYPEDEF` clause must immediately follow type-name
- `TYPEDEF` clause can only be used for level `01` entries
- Type-name can be an elementary or group item; for group-items all subordinate items of the group are part of the type declaration
- `TYPEDEF` clause cannot be specified in the same data description entry as following entries
 - `EXTERNAL`
 - `REDEFINES`
- `TYPEDEF` clause can only be specified in the `WORKING-STORAGE`, `LOCAL-STORAGE`, `LINKAGE`, or `FILE` sections of a program.
- If the `TYPEDEF` clause is specified with the `GLOBAL` clause, the scope of the `GLOBAL` clause applies to the type-name, and to any data items subordinate to the type-name. The `GLOBAL` attribute is not acquired by a data item that is defines using a global type-name within a `TYPE` clause
- Group items can be strongly or weakly typed. A typed group item is strongly typed in any of the following cases:
 - The item is described with a `TYPE` clause that references a type declaration specifying the `STRONG` phrase.
 - The item is subordinate to a group item described with the `TYPE` clause that references a type declaration specifying the `STRONG` phrase.
- Elementary items cannot be strongly typed.
