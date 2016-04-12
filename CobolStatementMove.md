# General format
##Format 1 (simple):

##Format 2 (corresponding):


#Syntax rules
##FORMAT 1
1) The class of identifier-1 or identifier-2 shall not be index, object, or pointer.
3) Literal-1 and the data item referenced by identifier-1 are sending operands.
4) Identifier-2 is a receiving operand.
5) The figurative constant SPACE shall not be moved to a numeric or numeric-edited item.
6) The figurative constant ZERO shall not be moved to an alphabetic data item.
7) Any figurative constant for which the associated character or characters are not boolean characters shall not
be moved to a boolean data item.
8) If identifier-1 references a data item described with usage binary-char, binary-short, binary-long, or
binary-double, identifier-2 shall reference a numeric or numeric-edited item.
9) If identifier-1 or identifier-2 references a variable-length group then these groups shall be compatible groups
as specified in 8.5.1.9, Variable-length groups.
10) For all other cases not described in syntax rules 8 and 9, table 17, Validity of types of MOVE statements,
specifies the validity of the move.

##FORMAT 2
11) The words CORR and CORRESPONDING are equivalent.
12) Identifier-3 and identifier-4 shall specify group data items and shall not be reference modified.
13) The corresponding data items within identifier-3 are sending operands. The corresponding data items within
identifier-4 are receiving operands. The corresponding data items are determined according to the rules
specified in 14.7.5, CORRESPONDING phrase.


General rules
FORMAT 1
1) Literal-1 or the content of the data item referenced by identifier-1 is moved to the data item referenced by each
identifier-2 in the order specified.
Item identification for identifier-2 is performed immediately before the data is moved to the respective data
item. If identifier-2 is a zero-length item, the MOVE statement leaves identifier-2 unchanged.
If identifier-1 is reference modified, subscripted, or is a function-identifier, the reference modifier, subscript, or
function-identifier is evaluated only once, immediately before data is moved to the first of the receiving
operands.
The length of the data item referenced by identifier-1 is evaluated only once, immediately before the data is
moved to the first of the receiving operands. If identifier-1 is a zero-length item, it is as if literal-1 were specified
as a zero-length literal.
The evaluation of the length of identifier-1 or identifier-2 may be affected by the DEPENDING ON phrase of the
OCCURS clause.
The result of the statement

MOVE a (b) TO b, c (b)
is equivalent to:
MOVE a (b) TO temp
MOVE temp TO b
MOVE temp to c (b)
where 'temp' is an intermediate result item provided by the implementor.

2) If literal-1 is an alphanumeric or national zero-length literal and the receiving operand is other than a
dynamic-length elementary item, literal-1 is treated as if it were the figurative constant SPACE.
3) If literal-1 is a boolean zero-length literal and the receiving operand is other than a dynamic-length elementary
item, literal-1 is treated as if it were the figurative constant ZERO.
4) Any move in which the sending operand is either a literal or an elementary item and the receiving item is an
elementary item is an elementary move. Bit group items and national group items are treated as elementary
items in the MOVE statement.
Any move that is not an elementary move, and does not reference a variable-length group, is treated exactly
as if it were an alphanumeric to alphanumeric elementary move, except that there is no conversion of data
from one form of internal representation to another. In such a move, the receiving area will be filled without
consideration for the individual elementary or group items contained within either the sending or receiving
area, except as specified in general rule 8 of the OCCURS clause and except as may be required by an
implementation for subordinate items of class object or pointer.
5) De-editing takes place only when the sending operand is a numeric-edited data item and the receiving item is
a numeric or a numeric-edited data item.
6) Any necessary conversion of data from one form of internal representation to another takes place during valid
elementary moves, along with any editing specified for, or de-editing implied by, the receiving data item. When
a national group item is referenced in a MOVE statement, no editing or de-editing takes place.
NOTE Bit group items and national group items are treated as elementary items in the MOVE statement.
Any necessary conversion from alphanumeric character to national character representation shall be
performed, before any alignment, in accordance with a correspondence defined by the implementor. If no
correspondence exists for any given alphanumeric character in the sending item, an implementor-defined
substitution character is used as the corresponding national character in the receiving item and the
EC-DATA-CONVERSION exception condition is set to exist.
The following rules apply:
a) When an alphanumeric, alphanumeric-edited, national, or national-edited data item is a receiving
operand, alignment and any necessary space filling shall take place as defined in 14.6.8, Alignment and
transfer of data into data items. If the sending operand is described as being signed numeric, the
operational sign is not moved; if the operational sign occupies a separate character position, that character
is not moved and the size of the sending operand is considered to be one less than its actual size. (See
13.18.52, SIGN clause.) If the usage of the sending operand is different from that of the receiving operand,
conversion of the sending operand to the internal representation of the receiving operand takes place. If
the sending operand is numeric and contains the picture symbol 'P', all digit positions specified with this
symbol are considered to have the value zero and are counted in the size of the sending operand.
If the sending item is of class boolean, its boolean value shall be moved.
NOTE When the runtime coded character set is the UTF-16 format of the UCS, the COBOL system does not detect
truncation that bisects the two halves of a surrogate pair.

b) When the sending operand and a receiving operand are identified as referencing the same data item, then:
1. If the category of the operand is alphanumeric-edited or national-edited, the result of execution of the
statement is undefined.
2. If the operand is a variable-length data item, the result of execution of the statement is the same as if
the content of the sending operand had been moved to a temporary fixed-length data item of the same
class, category and length as the sending operand, and the content of that temporary data item were
then moved to the receiving operand.
c) When the receiving data item is described with the same usage specification as the sending operand, the
data in the sending operand is transferred to the receiving data item without change. When the usage
specifications of the receiving data item differ from those of the sending operand only in endianness
specifications, the data in the sending operand is transferred to the receiving data item in the endianness
of the receiving operand, but without any other change to the data.
NOTE These provisions allow the preservation of the exact contents of sending operands, such as NaN
representations and infinity representations, as well as finite numeric values, in either the same endianness as, or
a different endianness from, the sending operand.
d) When a numeric or numeric-edited item is the receiving item, and general rule 6c does not apply:
1. If the category of the sending operand is numeric-edited, the content of the sending operand shall be
as specified in 14.6.12.2, Incompatible data, and de-editing establishes the operand's numeric value,
which may be signed.
Otherwise, if the content of the sending operand would result in a false value in a numeric class
condition, the EC-DATA-INCOMPATIBLE exception condition is set to exist, and the results of the
execution of the MOVE statement are undefined.
2. When the sending operand is numeric, or is the numeric value produced by de-editing:
If the sending operand is described with a FLOAT-SHORT, FLOAT-LONG, or FLOAT-EXTENDED usage,
the implementor specifies any exception conditions that might be set to exist during data conversion,
and, for fixed-point numeric and fixed-point numeric-edited receiving data items, specifies alignment
of the data by decimal point.
a. When a signed numeric item is the receiving item, the sign of the numeric value shall be
represented in the receiving operand. If the sending operand is unsigned, the sign shall be
positive.
b. When an unsigned numeric item is the receiving item, the absolute value of the sending value is
used, and no operational sign is generated for the receiving item.
3. When the sending operand is described as alphanumeric or national, the sending operand is treated
as if it were an unsigned integer of category numeric with the following characteristics:
a. If the sending operand is a data item, the number of digits is the number of character positions in
the sending data item unless the number of character positions is greater than 31, in which case
the rightmost 31 character positions are used.
b. If the sending operand is a figurative constant, the number of digits is the same as the number of
digits in the receiving operand and the figurative constant is replicated in this item, from left to
right, as described in the rules for figurative constants. If the receiving item is not an integer, the
number of digits includes both those to the right and the left of the decimal point.
c. If the sending operand is an alphanumeric or national literal, the number of digits is the same as
the number of characters in the literal. If the number of characters exceeds 31, the size of the
sending operand is 31 digits and only the rightmost 31 characters in the literal are used.

4. If the receiving data item is described with a standard floating-point usage or is a floating-point
numeric-edited item:
a. If the algebraic value of the sending operand is farther from zero than is permitted by the usage
specifications of the receiving data item, the EC-DATA-OVERFLOW exception condition is set to
exist, and the content of the receiving data item is undefined.
b. If the algebraic value of the sending operand is nearer to zero than is permitted by the data
description of the receiving operand, the numeric value is treated as zero.
Alignment of the numeric value by decimal point, any necessary zero filling, any truncation of digits, and
transfer of the algebraic data into the receiving data item, take place as defined in 14.6.8, Alignment and
transfer of data into data items.
7) Alphanumeric, boolean, national, and numeric literals belong to the categories alphanumeric, boolean,
national, and numeric, respectively. The category of figurative constants when used in the MOVE statement
depends on the category of the receiving operand as shown in table 18, Category of figurative constants used
in the MOVE statement.
NOTE MOVE of the figurative constant QUOTE or QUOTES to a numeric data item is an obsolete feature and is to be
removed from the next edition of standard COBOL. MOVE of figurative constants that are not numeric, other than
QUOTE or QUOTES, to a numeric item is an archaic feature of standard COBOL and its use should be avoided.

8) If the sending or receiving item is a dynamic-length elementary item, the current content of the dynamic-length
elementary item is moved or changed as specified in 8.5.1.7.3, Operations on dynamic-length elementary
items.
9) If both the sending operand and the receiving data item are group items and one or both is a variable-length
group, the following rules apply:
a) If the groups are of equal length:
The content of each character position that is not occupied by a corresponding table is moved to the
corresponding character position in the receiving group.
Where two tables correspond, as specified in 8.5.1.9.1, Positional correspondence, the table in the sending
group is moved to the corresponding table in the receiving group, as specified in 8.5.1.6.3.5.1, Moving a
table.
b) If the groups are of unequal length:


If the sending group is longer than the receiving group, the character positions that occupy the excess part
are ignored by the operation.
If the sending group is shorter than the receiving group, each location that occupies the excess part is
space filled, according to the following recursive procedure:
1. If the data item to be space-filled is a dynamic-length elementary item, the length of the receiving
operand is set to zero.
2. If the data item to be space filled is a dynamic-capacity table, it is space filled according to 8.5.1.6.3.5.3,
Space filling a dynamic table.
3. All other character positions are filled with space characters.
The common part of the variable-length groups is now moved according to the rules for variable-length
groups of equal length, as defined in general rule 9a above.
NOTE If the receiving table is an occurs-depending table, it is the programmer's responsibility to store an
appropriate value in the data item associated with the DEPENDING phrase independently of the MOVE statement,
because this data item is not changed by the operation.
10) Additional rules and explanations relative to this statement are given in 14.6.9, Overlapping operands.
FORMAT 2
11) Data items within identifier-3 are selected to be moved to selected data items within identifier-4 according to
the rules specified in 14.7.5, CORRESPONDING phrase. The results are the same as if the user had referred to
each pair of corresponding identifiers in separate MOVE statements except that if subscripting is specified for
identifier-3 or identifier-4, the subscript value used is that resulting from the evaluation of the subscript at the
start of the execution of the statement.
NOTE For purposes of MOVE CORRESPONDING, bit group items and national group items are processed as group
items, rather than as elementary items.


#Cobol 2002 rules
1) If identifier-2 references a strongly-typed group item, identifier-1 shall be specified and be described as a group-item of the same type.