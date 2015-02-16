### Requête :
Toutes les requêtes utilisent le format de données JSON. Elles ont la même structure de base :
```
{
   "query" : "xxx",
   "info" : "yyyy"
}
```
"xxx" étant le type de requête et "yyy" la structure contenant les informations dépendant du type de requête.

Les différents types de requêtes disponibles sont :
* `register`
* `unregister`
* `list`
* `info`
* `send`
* `recv`
* `throw`
