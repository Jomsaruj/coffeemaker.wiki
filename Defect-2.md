| Title  | Delete Recipe -> once user delete a recipe, that recipe is still exist |
|:----------:|:-------:|
|    Step to reproduce    |<ul><li>create 1 recipe</li><li>add the recipe to system(Recipe)</li><li>delete recipe</li><li>delete same recipe again</li></ul> |
|    Expected Result    | Deleted recipe should be gone from system and that slot should empty after delete|
|    Actual Result   | Deleted recipe is still in the system after delete, only name of that recipe is deleted|
|    Test Environment  | macOS Catalina version 10.15.7 |
|    Priority   | high|
|    Type   | Functional|