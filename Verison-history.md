v1.16.0
* **TSQB-42**: Added validation when combining query.select with dto.set
* **TSQB-49**: Added missing 'notLike' on text restrictions
* **TSQB-51**: Move toFormattedString to the abstract query (to use with subquery)
* **TSQB-56**: Added the 'nullIf' function to TypeSafeValueFunctions
* **TSQB-58**: Improved feedback when wrongly using Collection subselect
* **TSQB-61**: Order by with params didn't include params
* **TSQB-63**: Order by with subquery wasn't allowed
* **TSQB-65**: Added the 'length' function to TypeSafeValueFunctions