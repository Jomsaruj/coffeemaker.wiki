| Test ID   | Test Case Name| Description|Expected Result|Actual Result|Status|
|:----------:|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|
|    1     | testAddSingleValidRecipe | Add a new valid recipe to the system|
|    2     | testAddThreeValidRecipe | Add 3 valid recipes to the system|
|    3     | testAddTooMuchValidRecipe | Add 4 valid recipes to the system|
|    4     | testAddDuplicateNameRecipe | Given 1 recipe with name "Coffee" in the system, then add another recipe that also name "Coffee" to the same system|Second recipe should not be added to the system and addRecipe(Recipe r) return False|Same as expected result|pass|
