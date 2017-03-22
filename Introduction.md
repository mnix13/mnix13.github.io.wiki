## Website Overview
This website is intended to act as a cookbook for users, providing information on different ingredients, recipes, and cuisines. If a user has a specific cuisine in mind, they can navigate to the 'cuisine' page to find their preferred cuisine, look at recipes from that cuisine, and gain more information on each ingredient from any recipe. Similarly, if a user has certain ingredients available to them, they can browse the 'ingredients' tab to see which recipes the ingredient is featured in. Beyond being a cookbook, however, the website provides additional information (such as seasonality, locations, and properties) of all three pillars.

## Pillars

### Ingredients 
The attributes for each ingredient are as follows: name, seasonal availability, purpose, locations of production, and additional properties. Further, each ingredient has a column for recipes it is used in, and cuisines that it is associated with. The ingredients we decided to use for Phase I of this project are Yellow Onions, Carrots, and Celery.

### Recipes
The attributes for each recipe are as follows: name, seasonal availability, purpose, locations of production, and additional properties. Further, each recipe has a column for ingredients needed and cuisine type. The recipes we decided to use for Phase I of this projects are Mirepoix, Pico de Gallo, and Salad.

### Cuisines
Each cuisine has five attributes: name, seasonal availability, purpose, locations of production, and additional properties. Further, each cuisines has a column for ingredients needed and associated recipes. The cuisines we decided to use for Phase I are American, French, and Mexican.

## Model Relationships
* Each ingredient can be associated with multiple recipes, and multiple cuisines 
* Each recipe can contain numerous ingredients, but is only related to one cuisine
* Each cuisine can have multiple recipes, and numerous recipes associated with it