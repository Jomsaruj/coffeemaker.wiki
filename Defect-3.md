| Title  | Edit Recipe -> recipe name change to empty string after edit |
|:----------:|:-------:|
|    Step to reproduce    | <ul><li>create 2 recipe</li><li>add one recipe to the system</li><li>call method editRecipe() with another recipe as a parameter</li><li>call getRecipe to see name of recipe that have been edited</li></ul>|
|    Expected Result    | recipe name should not change after edit |
|    Actual Result   | recipe name change to "" after edit|
|    Test Environment  | macOS Catalina version 10.15.7 |
|    Priority   | high|
|    Type   | Functional|