# Current limitations of TypeCobol parsing

**The following cases are allowed by Cobol reference but will not be accepted:**
* Paragraph and variables identifiers which contains only numeric characters.

`01.` is a valid data description entry but can also be a paragraph name.

* Partial Cobol word
* User defined words of the form 123E-4 or 123-4X are valid according to the spec but will not be supported by this compiler. These cases are considered highly improbable, but we will have to check on a large body of existing programs. Purely numeric aragraph and section names are not supported.  
