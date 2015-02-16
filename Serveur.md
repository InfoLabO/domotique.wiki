Tous les messages utilisent le format de données [JSON](http://fr.wikipedia.org/wiki/JavaScript_Object_Notation).

Les messages ont la même structure de base :
```
{
   "type" : "xxx",
   "data" : "yyyy"
}
```
"xxx" étant le type de message et "yyy" la structure contenant les informations associées.

## Requêtes auprès du serveur

Les différents types de requêtes disponibles sont :
* `register` : enregistrer un module auprès du serveur,
* `unregister` : retirer un module auprès du serveur,
* `list` : lister les modules enregistrés,
* `info` : afficher l'ensemble des informations du module,
* `get` : demander au serveur les données de sortie d'un module,
* `set` : demander au serveur d'émettre les données d'entrée d'un module,
* `throw` : transmettre un événement au serveur.

Les requêtes `list`, `info`, `get`, `set` sont réservées aux modules de scripting / interface.

## Messages émis par le serveur

Les différents types de messages émis disponibles sont :
* `READ` : demander des données de sortie d'un module (suit typiquement un `get`),
* `WRITE` : envoyer des données d'entrée à un module (suit typiquement un `set`),
* `NOTIFY` : notifier un module d'un événement (suit typiquement une requête `throw`).
