### Cobol parsing known limitations

**The following cases are allowed by Cobol reference but will not be accepted:**
* Paragraph and variables identifiers which contains only numeric characters. For example, `01.` is a valid data description entry but can also be a paragraph name.

* Partial Cobol word
* User defined words of the form 123E-4, 123-4X or 266-24HOURS are valid according to the spec but will not be supported by this compiler. These cases are considered highly improbable, but we will have to check on a large body of existing programs. Purely numeric aragraph and section names are not supported.  

**Additional limitations:** (as discussed in [#59](https://github.com/TypeCobolTeam/TypeCobol/issues/59))
* Because of the internal conversion of the program text to Unicode characters in .Net or Java, we do not support alphanumeric literals containing non printable EBCDIC characters
* Because of the feature allowing free text format and variable line length, we do not support alphanumeric literals containing line ending characters
* __TCLIMITATION_NO_CE_ACROSS_SOURCES__  A cobol statement (Cobol85, 2002, 2014 or TypeCobol) can't be written across more than 1 source file because it'll be too complicated to generate the code across theses source files.


### Potential problems with TypeCobol
* Do not declare the same literal replaced twice. See an example here: https://github.com/TypeCobolTeam/TypeCobol/issues/320