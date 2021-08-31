| Title  | Edit Recipe -> user can edit deleted recipe |
|:----------:|:-------:|
|    Step to reproduce    | <ul><li>create 1 recipe</li><li>add the recipe to the system</li><li>delete the recipe</li><li>call editRecipe and pick that deleted recipe to edit</li></ul>|
|    Expected Result    | user should only edit exits recipe |
|    Actual Result   | user can edit recipe that already delete|
|    Test Environment  | macOS Catalina version 10.15.7 |
|    Priority   | high |
|    Type   | Functional|