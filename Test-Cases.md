| Test ID | Name | Description |
|--------|------|-------------|
| TC1 | testAddValidRecipe() | Test adding a valid recipe to CoffeeMaker with no recipe |
| TC2 | testAddTwoValidRecipe() | Test adding 2 valid recipes to CoffeeMaker with no recipe |
| TC3 | testAddThreeValidRecipe() | Test adding 3 valids recipe to CoffeeMaker with no recipe |
| TC4* | testAddExceedValidRecipe() | Test adding a valid recipe to CoffeeMaker that already have 3 recipes |
| TC5 | testAddRecipeSameName() | Test adding a recipe with the same name as existing recipe |
| TC6* | testDeleteRecipe() | Test deleting a recipe from CoffeeMaker with a valid recipe |
| TC7 | testDeleteNullRecipe() | Test deleting a null recipe from CoffeeMaker |
| TC8* | testDeleteNegativeIndexRecipe() | Test deleting a recipe from CoffeeMaker with negative index |
| TC9* | testDeleteOutOfBoundIndexRecipe() | Test deleting a recipe from CoffeeMaker with index out of bound |
| TC10 | testEditRecipe() | Test editing a valid recipe in CoffeeMaker |
| TC11 | testEditNullRecipe() | Test editing a null recipe in CoffeeMaker |
| TC12* | testEditNegativeIndexRecipe() | Test editing a recipe from CoffeeMaker with negative index |
| TC13* | testEditOutOfBoundIndexRecipe() | Test editing a recipe from CoffeeMaker with index out of bound |
| TC14* | testAddInventory() | Test adding inventory with well-formed quantities |
| TC15 | testAddInventoryNegativeCoffee() | Test adding inventory with negative amtCoffee |
| TC16 | testAddInventoryNonNumCoffee() | Test adding inventory with non-numeric amtCoffee |
| TC17 | testAddInventoryNegativeMilk() | Test adding inventory with negative amtMilk |
| TC18 | testAddInventoryNonNumMilk() | Test adding inventory with non-numeric amtMilk |
| TC19* | testAddInventoryNegativeSugar() | Test adding inventory with negative amtSugar |
| TC20 | testAddInventoryNonNumSugar() | Test adding inventory with non-numeric amtSugar |
| TC21 | testAddInventoryNegativeChocolate() | Test adding inventory with negative amtChocolate |
| TC22 | testAddInventoryNonNumChocolate() | Test adding inventory with non-numeric amtChocolate |
| TC23 | testCheckInventory() | Test checking default inventory |
| TC24 | testCheckInventoryAddCoffee() | Test checking inventory after add amtCoffee |
| TC25 | testCheckInventoryAddMilk() | Test checking after add amtMilk |
| TC26* | testCheckInventoryAddSugar() | Test checking after add amtSugar |
| TC27 | testCheckInventoryChocolate() | Test checking after add amtChocolate |
| TC28 | testMakeCoffee() | Test that beverage can be made successfully selecting 1st recipe(with enough ingredients) and return correct change back |
| TC29 | testMakeCoffee1() | Test that beverage can be made successfully selecting 2nd recipe(with enough ingredients) and return correct change back |
| TC30 | testMakeCoffee2() | Test that beverage can be made successfully selecting 3rd recipe(with enough ingredients) and return correct change back |
| TC31 | testMakeCoffeePaidLessThanCost() | Test when paid amount is less than the beverage price, it will return total paid amount back |
| TC32 | testMakeCoffeePaidExactCost() | Test when paid amount is exact as the beverage price, it will return nothing back |
| TC33 | testMakeCoffeeNotEnoughCoffee() | Test that beverage cannot be made with not enough amtCoffee then return total paid amount back |
| TC34 | testMakeCoffeeNotEnoughMilk() | Test that beverage cannot be made with not enough amtMilk then return total paid amount back |
| TC35 | testMakeCoffeeNotEnoughSugar() | Test that beverage cannot be made with not enough amtSugar then return total paid amount back |
| TC36 | testMakeCoffeeNotEnoughChocolate() | Test that beverage cannot be made with not enough amtChocolate then return total paid amount back |
| TC37 | testMakeCoffeeNoRecipe() | Test that beverage cannot be made with no recipe then return total paid amount back |
| TC38* | testMakeCoffeeNegativeIndexRecipe() | Test that beverage cannot be made with negative index recipe then return total paid amount back |
| TC39* | testMakeCoffeeOutOfBoundIndexRecipe() | Test that beverage cannot be made with recipe that index out of bound then return total paid amount back |

