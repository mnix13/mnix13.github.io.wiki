## Model Relationships
This diagram is a physical representation of the relationships between the three pillars, where each pillar (ingredient, recipe, and cuisine) is represented as an entity in a database. We decided to use the name of a component as the primary key in each entity. This ensures that no ingredients, recipes, or cuisines are repeated and that each item has a unique identifier. Further, since some tables have many-to-many relationships, we depicted bridge tables that hold composite primary keys. The ER diagram of this database is shown below: 

[[https://github.com/mnix13/mnix13.github.io/blob/master/static/img/DB_diagram.JPG]]

* Each ingredient can be associated with multiple recipes, and multiple cuisines.
* Each recipe can contain numerous ingredients, but is only related to one cuisine.
* Each cuisine can have multiple recipes, and numerous ingredients associated with it.
* The cuisine-ingredient bridge table contains each unique ingredient-cuisine combination, and is related to exactly one ingredient and one cuisine. This table has a composite primary key of cuisine name and ingredient name.
* The recipe-ingredient bridge table contains each unique recipe-ingredient combinations, and is related to exactly one recipe and one ingredient. This table has a composite primary key of recipe name and ingredient name.