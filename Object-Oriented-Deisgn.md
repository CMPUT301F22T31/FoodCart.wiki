## CRC Cards
[Object-Oriented CRC Cards.pdf](https://github.com/CMPUT301F22T31/FoodCart/files/10088518/Object-Oriented.CRC.Cards.pdf)

## Complete UML
The UML diagrams and source code can be found in docs. This is the full connected diagram.
![](https://github.com/CMPUT301F22T31/FoodCart/blob/2de45dc741d5305c644c4e62762bc357b0a267d8/doc/diagrams/fullUML.png)
### Notes
For the diagrams, I didn't add an aggregate relation with the object class and its respective activities/fragments since it makes the diagram borderline unreadable and I think it's obvious where these relationships are.
### Overview
Each part of the project use very similar design patterns which are explained in this section. For more info on a specific part, look in the respective section header.
- All Firebase interactions are accessed through a single instance that all classes access which is a singleton pattern. Firebase data manipulation is designed with command pattern as every possible way to manipulate the database is encapsulated in a single separate method for the respective fragment.
- All activities use an Object Adapter Structure to interact with their respective fragments; fragments use them to manipulate the activity's data-list. The adapters are called OnFragmentInteractionListner().

## Ingredients
![](https://github.com/CMPUT301F22T31/FoodCart/blob/2de45dc741d5305c644c4e62762bc357b0a267d8/doc/diagrams/IngredientUML.png)

## Recipe
![](https://github.com/CMPUT301F22T31/FoodCart/blob/2de45dc741d5305c644c4e62762bc357b0a267d8/doc/diagrams/RecipeUML.png)

## MealPlan
![](https://github.com/CMPUT301F22T31/FoodCart/blob/2de45dc741d5305c644c4e62762bc357b0a267d8/doc/diagrams/MealPlanUML.png)

## ShoppingList
![](https://github.com/CMPUT301F22T31/FoodCart/blob/2de45dc741d5305c644c4e62762bc357b0a267d8/doc/diagrams/ShoppingUML.png)