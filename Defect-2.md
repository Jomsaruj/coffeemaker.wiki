| Title  | Delete Recipe -> once user delete a recipe, that recipe is still exist |
|:----------:|:-------:|
|    Step to reproduce    |<ul><li>create 1 recipe</li><li>add recipe to the system</li><li>delete recipe</li><li>call getRecipe to see that recipe(you will see it still in the system)</li></ul> |
|    Expected Result    | Deleted recipe should be gone from system and that slot should empty after delete|
|    Actual Result   | Deleted recipe is still in the system after delete, only name of that recipe is deleted|
|    Test Environment  | macOS Catalina version 10.15.7 |
|    Priority   | high|
|    Type   | Functional|