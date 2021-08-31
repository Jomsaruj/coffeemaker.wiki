| Test ID   | Test Case Name| Description|Expected Result|Actual Result|Status|
|:----------:|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|
|    5     | testDeleteValidRecipe | Add a new valid recipe to the system|The recipe is added to the system and addRecipe(Recipe r) return True|Same as expected result|pass|
|    6     | testDeleteEmptySlotRecipe | Add 3 valid recipes to the system| Those 3 recipes is added to the system and addRecipe(Recipe r) return True|Same as expected result|pass|
|    7     | testDeleteDeletedRecipe | Add 4 valid recipes to the system| First 3 recipes is added to the system but the fourth recipe is not add and addRecipe(Recipe r) return True|Fourth recipe is added and addRecipe(Recipe r) return True|Fail|