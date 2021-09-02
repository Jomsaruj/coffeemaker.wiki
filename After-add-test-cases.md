The following JaCoCo test report is generated `AFTER` add more test cases

<img width="961" alt="cov2" src="https://user-images.githubusercontent.com/59832457/131864137-30f22abc-c8b2-4737-bcb8-0d4336805d13.png">

As you can see now my unit test cover `100%` of instructions and branches for both `CoffeeMaker` and `Inventory` class

Here is the list of added test cases  testSetInventoryToZero

| Test ID   | Test Case Name| Description|Expected Result|Actual Result|Status|
|:----------:|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|
|    56     | testPurchaseEmptyRecipe | involk method makeCoffee with non-exist recipe number and amount of money as parameters |return full amount of money that user input to the system|Same as expected result|pass|
|    57     | testSetInventoryToNegative | set all inventory to -1 |throws InventoryException|Same as expected result|pass|