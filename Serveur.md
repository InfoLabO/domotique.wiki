Tous les messages utilisent le format de données [JSON](http://json.org/).

Les messages ont la même structure de base :
```
{
   "id": "xxx",
   "type": "yyy",
   "data": "zzz"
}
```
"xxx" étant un identifiant unique commençant par le `name` du module qui à initié la frame, "yyy" le type de message et "yyy" la structure contenant les informations associées.

## Requêtes auprès du serveur

Les différents types de requêtes disponibles sont :
* `register` : enregistrer un module auprès du serveur,
* `unregister` : retirer un module auprès du serveur,
* `list` : lister les modules enregistrés,
* `info` : afficher l'ensemble des informations du module,
* `get` : demander au serveur les données de sortie d'un module,
* `set` : demander au serveur d'émettre les données d'entrée d'un module,
* `result` : retourner la réponse à message émis par le serveur,
* `throw` : transmettre un événement au serveur.

Les requêtes `list`, `info`, `get`, `set` sont réservées aux modules de scripting / interface.

### `register`

`register` attend dans le champ data les informations suivantes :
* `name` : identifiant unique du module (fourni pas le module et défini par l'utilisateur),
* `out` : contient l'ensemble des données de sortie du module (valeur issue d'un capteur, état interne du module, ...),
* `in` : contient l'ensemble des données d'entrée du module (commande, paramétrage interne, ...),
* `event` : contient l'ensemble des événements que le module peut émettre,
* `listener` : est à `true` si le module souhaite être notifié des événements (tous, le serveur transmettra tous les `throw` qu'il reçoit par des `NOTIFY`).

`listener` est réservé aux modules de scripting / interface.

le format d'une donnée est le suivant :
```
{"name":"temperature", "type":"float"}
```

Exemple : enregistrer un capteur de température avec seuil
```
{
   "id": "tempJardin0",
   "type": "register",
   "data": {
      "name": "tempJardin"
      "out": [ {"temperature": "float"},
               {"seuil": "float"} ],
      "in": [ {"seuil" : "float"} ],
      "event" : [ "over", "under" ]
   }
}
```

Le serveur répond à `register` par `ANSWER` indiquant le succès ou non de la requête.

### `unregister`
Le `"data"` de cette requête doit contenir le `"name"` du module à retirer.

Le serveur répond par `ANSWER`.
Si l'opération c'est déroulé normale le champ `status` vaudra `valid`.
Sinon il  ou `fail`

### `list`
pas de data.

## Messages émis par le serveur

Les différents types de messages émis disponibles sont :
* `READ` : demander des données de sortie d'un module (suit typiquement un `get`),
* `WRITE` : envoyer des données d'entrée à un module (suit typiquement un `set`),
* `ANSWER` : répondre à la requête d'un module (suit typiquement `register`, `list`, `info`, `result`),
* `NOTIFY` : notifier un module d'un événement (suit typiquement une requête `throw`).

## Événements

Les événements suivants sont émis par le serveur :
* `registration` : un module vient de s'enregistrer sur le serveur (suit typiquement un `register`),
* `unregistration` : un module vient de se retirer du serveur (suit typiquement un `unregister` ou une fermeture sauvage de socket).

# TODO
* Ajouter description de chaque message
