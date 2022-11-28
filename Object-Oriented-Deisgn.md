# CRC Cards
[Object-Oriented CRC Cards.pdf](https://github.com/CMPUT301F22T31/FoodCart/files/10088518/Object-Oriented.CRC.Cards.pdf)

# Complete UML
![](https://github.com/CMPUT301F22T31/FoodCart/blob/f0023d839766618b503e7efb737387227ab5453c/doc/diagrams/fullUML.png)
Red is Recipe, Green is Ingredient, Blue is ShoppingList, and purple is MealPlan.

## Overview
Each part of the project utilizes very similar design patterns which are explained in this section. For more info on a specific part, look in the respective section headers below.
- All Firebase interactions are accessed through a single instance that all classes access which is a singleton pattern. Firebase data manipulation is designed with command pattern as every possible way to manipulate the database is encapsulated in a single separate method for the respective fragment.
- All activities use an Object Adapter Structure to interact with their respective fragments; fragments use them to manipulate the activity's data-list. The adapters are called OnFragmentInteractionListner().
- All activities use an Object Adapter design in the form of the CustomArrayAdaptor which allows the activity to display the list of Food items in a ListView.
- All parts use an Activity & Fragment pairing implementing the View/Delete & Add/Edit functionality respectively.
- Deleting takes place in the CustomArrayAdaptor since it will detect if the image button for a Food item is clicked.

## Notes
1. I didn't add an aggregate relationship between the CustomArrayAdaptor for MealPlan and Firebase, because I hasn't able to do that without the diagram becoming unreadable; it has the same relationship as every other CustomArrayAdapter does, deleting Food Items from Firebase.
2. I use the term ___Food Items___ to generalize all the ___Ingredient, Recipe, Meal, ShoppingItem___ classes  
3. The UML diagrams and source code can be found in docs/diagrams and docs/source respectively. 

## Ingredient Storage
![](https://github.com/CMPUT301F22T31/FoodCart/blob/f0023d839766618b503e7efb737387227ab5453c/doc/diagrams/IngredientUML.png)
- The ActivityResultLanucher class is used to open the calender activity to allow user to enter a date for the bestBeforeDate member in Food item. It then returns to the Fragment.

## Recipe
![](https://github.com/CMPUT301F22T31/FoodCart/blob/f0023d839766618b503e7efb737387227ab5453c/doc/diagrams/RecipeUML.png)
- The Object Adaptor design is in addition to being used between Fragment/Activity, also used for Activity/RecipeIngredientActivity to allow users to select an Ingredient from Ingredient Storage for a Recipe.
- The ActivtityResultLauncher is used to launch the camera activity for the picture and RecipeIngredientActivity to select ingredient to add to Recipe

## Meal Plan
![](https://github.com/CMPUT301F22T31/FoodCart/blob/f0023d839766618b503e7efb737387227ab5453c/doc/diagrams/MealPlanUML.png)
- Fragment and Activity don't communicate using the  OnFragmentListner() Adaptor instead, MealPlanScaleFragment and Activity use it.
- Changes in Fragment are reflected in Activity through the Firestore database which acts as an Adapter between both classes.

## Shopping List
![](https://github.com/CMPUT301F22T31/FoodCart/blob/f0023d839766618b503e7efb737387227ab5453c/doc/diagrams/ShoppingUML.png)
- Shopping List adds Ingredients to Ingredient Storage via updates in the firestore database, utilizing an Object Adapter Structure in addition to the internal OnFragmentListner() Adapter.