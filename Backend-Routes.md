# Api Endpoints
### Users
* `POST` `/api/users/register` - sign up and log in a user
* `GET` `/api/users/login` - log in an existing user
* `GET` `/api/users/current` - information about the current user

### UserFoods
* `GET` `/api/userFoods` - receive all foods currently in a user's digifrige
* `POST` `/api/userFoods` - add a new food to the user's digifridge
* `DELETE` `/api/userFoods/:user_food_id` - remove a food from user's digifridge

### UserRecipes
* `GET` `/api/userRecipes` - receive all recipes saved by a user
* `POST` `/api/userRecipes` - save a new recipe 
* `DELETE` `/api/userRecipes/:user_recipe_id` - remove a saved recipe