Tous les messages utilisent le format de données [JSON](http://fr.wikipedia.org/wiki/JavaScript_Object_Notation).

## Requêtes auprès du serveur
Les requêtes ont la même structure de base :
```
{
   "query" : "xxx",
   "data" : "yyyy"
}
```
"xxx" étant le type de requête et "yyy" la structure contenant les informations dépendant du type de requête.

Les différents types de requêtes disponibles sont :
* `register` : enregistrer un module auprès du serveur,
* `unregister` : retirer un module auprès du serveur,
* `list` : lister les modules enregistrés,
* `info` : afficher l'ensemble des informations du module,
* `get` : demander au serveur les données de sortie d'un module,
* `set` : demander au serveur d'émettre les données d'entrée d'un module,
* `throw` : transmettre un événement au serveur.
