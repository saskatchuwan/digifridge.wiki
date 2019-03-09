## Component hierarchy
The components are organized as follows:
+ `Root`
  + `App`
    + `TopNav`
    + Main component goes here
    + `Footer`

## Frontend Routes
The following routes will be defined in `App`. The main components (including splash and the signup/login components) will be render between the TopNav and the footer.

### Splash Page & Frontend User Auth
Described below will be the routes & components associated with splash & frontend user signup/login:

+ `/`
  + `Splash`
---
+ `/login`
  + `SessionForm`
  + Redirect to `/home` once logged in
+ `/signup`
  + `SessionForm`
  + Redirect to `/home` once signed up & logged in

---
### Main Navigational Routes
+ `/home` (default page once user is logged in)
  + `HomeContainer`
    + `RecipeResultsContainer`
      + `RecipeResultsIndex`
        + `RecipeResultsIndexItem`
    + `UserFridgeContainer`
      + `UserFridgeIndex`
        + `UserFridgeIndexItem`
      + `UserFridgeAddItemsContainer` (might not be necessary to have a container)
        + `UserFridgeAddFoods` (takes in user input for new food items)

+ `/saved` (optional: will host index page for user saved recipes)
  + `SavedContainer`
    + `SavedRecipesContainer`
      + `SavedRecipesIndex`
        + `SavedRecipesIndexItem`
---