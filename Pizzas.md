6 méthodes disponibles : 

* Récupération de la liste : /pizza en GET
* Mise-à-jour d'une pizza : /pizza en PUT avec la pizza en paramètre
* Suppression d'une pizza : /pizza/{id} en DELETE ou /product/{id}
* Ajout d'une pizza : /pizza en POST avec les paramètres nécessaires à la création d'une pizza (voir l'entité correspondante)
* recherche d'une pizza suivant son id : /pizza/{id} en GET
* recherche d'une ou plusieurs pizzas suivant une liste d'ingrédients (3 maximum) et/ou un nom : /pizza/search en POST
  en passant dans le POST le nom et/ou la liste d'ingrédients souhaités
