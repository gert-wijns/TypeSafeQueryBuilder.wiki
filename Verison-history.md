### v1.16.0
* _TSQB-42_: Added validation when combining query.select with dto.set
* _TSQB-49_: Added missing 'notLike' on text restrictions
* _TSQB-51_: Move toFormattedString to the abstract query (to use with subquery)
* _TSQB-56_: Added the 'nullIf' function to TypeSafeValueFunctions
* _TSQB-58_: Improved feedback when wrongly using Collection subselect
* _TSQB-61_: Order by with params didn't include params
* _TSQB-63_: Order by with subquery wasn't allowed
* _TSQB-65_: Added the 'length' function to TypeSafeValueFunctions