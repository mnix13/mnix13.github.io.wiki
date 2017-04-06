## Website Overview

### Use Cases
This website is intended to act as a cookbook for users, providing information on different ingredients, recipes, and cuisines. If a user has a specific cuisine in mind, they can navigate to the 'cuisine' page to find their preferred cuisine, look at recipes from that cuisine, and gain more information on each ingredient from any recipe. Similarly, if a user has certain ingredients available to them, they can browse the 'ingredients' tab to see which recipes the ingredient is featured in. Beyond being a cookbook, however, the website provides additional information (such as seasonality, locations, and properties) of all three pillars. 

Further, each main page (ingredients.html, recipes.html, and cuisines.html) has a table with instances of the model. The user can sort this table by any of the attributes, choose how many components to see per page, and search the entire table to easily find information. For example, if the user is on the recipe page and wants to see which recipes are Cajun, they can simply type "Cajun" in the search box. 

### Splash page (pg. 1) 
This page has a table of contents for navigating through the website, along with some design elements relating to the theme.

### About Page (pg. 2)
This page has information about each of the contributors in this project. Further, this page contains statistics about activity of the GitHub repository (commits, issues, etc).  

### Pillar Pages (pg. 3-14)
* Each main page with a table can be sorted, searched, and customized to help the user more easily find information.
* Ingredients Pages (overview, individual ingredient pages) - These pages contain tables with information about food ingredients.
* Recipe Pages (overview, individual recipe pages) - These pages contain tables with information about recipes.
* Cuisine Pages (overview, individual cuisine pages) - These pages contain tables with information about cuisines.

## Pillars
For our three pillars, we chose ingredients, recipes, and cuisines, since those are the primary components in each cookbook. However, since there are many components that go into a cookbook, our data model can easily be expanded to include more details.

### Ingredients 
The attributes for each ingredient are as follows: name, seasonal availability, purpose, and additional properties. Further, each ingredient has a column for recipes it is used in, and cuisines that it is associated with. The ingredients we decided to use for Phase II of this project are Bell Peppers, Carrots, Celery, Chicken, Onions, and Parsley.

### Recipes
The attributes for each recipe are as follows: appearance, name, description, calories, and cuisine. Further, each recipe has information regarding what ingredients are needed for it. The recipes we decided to use for Phase I of this project are Chicken Alfredo, Chimichurri, Holy Trinity, Mirepoix, Pico de Gallo, and Salad.

### Cuisines
Each cuisine has the following attributes: name, description, famous chefs, and locations. Further, each cuisine has a column for associated recipes and common ingredients. The cuisines we decided to use for Phase I are American, Argentinian, Cajun, French, Italian, and Mexican.

## Model Relationships
This diagram is a physical representation of the relationships between the three pillars, where each pillar (ingredient, recipe, and cuisine) is represented as an entity in a database. We decided to use the name of a component as the primary key in each entity. This ensures that no ingredients, recipes, or cuisines are repeated and that each item has a unique identifier. Further, since some tables have many-to-many relationships, we depicted bridge tables that hold composite primary keys. The ER diagram of this database is shown below: 

[[https://github.com/mnix13/mnix13.github.io/blob/master/static/img/DB_diagram.JPG]]

* Each ingredient can be associated with multiple recipes, and multiple cuisines.
* Each recipe can contain numerous ingredients, but is only related to one cuisine.
* Each cuisine can have multiple recipes, and numerous ingredients associated with it.
* The cuisine-ingredient bridge table contains each unique ingredient-cuisine combination, and is related to exactly one ingredient and one cuisine. This table has a composite primary key of cuisine name and ingredient name.
* The recipe-ingredient bridge table contains each unique recipe-ingredient combinations, and is related to exactly one recipe and one ingredient. This table has a composite primary key of recipe name and ingredient name.