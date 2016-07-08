## Common rules for all types of function and procedure declaration
Rules:
* No identification division
* No environment division
* Inside Data division:
 * No File section
 * Restricted linkage section:
   - No redefines
    - No renames
    - No filler or unnamed variables
    - No global or external  
* List of input parameters can be empty.
* Input parameters can be received `by reference` or `by value`.
* A function have exactly one *ReturnParameter*. The declaration of return parameter is mandatory, but it can be omitted.
* A procedure can't have a return parameter.
* A function can't have any output parameters.
* A procedure can have a list of output parameters. This list can be empty
* return parameter and output parameters are always received `by reference`.
* Procedure division itself is equivalent to Cobol 85 program


What dataDescriptionEntry may look like:
dataDescriptionEntry:
	( { CurrentToken.Text != "66" && CurrentToken.Text != "88" }? 
	
	levelNumber dataNameDefinition
	( pictureClause
	| blankWhenZeroClause
	| justifiedClause
	| groupUsageClause
	| occursClause
	| signClause
	| synchronizedClause
	| usageClause
	| valueClause
	)* PeriodSeparator
	
	)
	| dataConditionEntry;


## Common rules for all types of function and procedure call
* input parameters can passed `by reference`, `by value` or `by content`.
 * `By value` can only be used to call private functions or procedure.
 * These *by phrases* are transitive across the parameters
* output parameters can only be passed by reference. `By reference` can't be specified, it's implied.