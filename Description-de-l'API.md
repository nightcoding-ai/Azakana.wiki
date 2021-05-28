## API
Pour développer notre API, nous allons utiliser Postman. Celui-ci nous aidera à mettre en place notre API en la détaillant et la testant rapidement.
Voici un lien vers un workspace Postman public. Dans celui-ci nous avons détaillé l'API un maximum :  
https://www.postman.com/docking-module-candidate-67543766/workspace/azakana/collection/15544167-bb3b7ade-9a9a-4003-813e-21881194d9bc

Voici les différents endpoints de l'API.

| Méthode | Paramètres | Type |     URL     | Description|
| ------- | ---------- | ---- | ----------- | ---------- |
| POST |  username, password |strings dans un formulaire |   ```/api/rest-auth/```   |   Renvoie un token d'authentification pour l'utilisateur    | 
| POST    |  username, password1, password2, email|strings dans un formulaire|    ```/api/rest-auth/registration/```     |   Ajoute un utilisateur dans la base de données en remplissant les champs "username", "password" et "email". (le champ "team" est vide par défaut)    | 
| GET | / | / |    ```/api/Champions/```     |   Renvoie la liste des champions de league of legends of leurs caractéristiques     | 
| GET | / | / | ```/api/teams/``` | Renvoie un tableau d'objets contenant l'id et le nom de chaque équipe dans la base de données en JSON. Les objets sont composés ainsi:  ```{"id":int, "name":string}``` |
| GET | index | integer | ```/api/teams/{index}/```| Renvoie un objet comportant le nom de l'équipe sur base de l'index utilisé lors de la requête. Objet JSON:```{"name":string}```. Si l'id de l'équipe n'existe pas, un objet JSON error est renvoyé.|
| GET | / | / | ```/api/users/``` | Renvoie une liste d'objets contenant TOUS les utilisateurs inscrits ainsi que l'id de l'équipe à laquelle ils appartiennent (s'ils n'ont pas d'équipe, le champ est ```null```. L'objet ressemble à ceci: ```{"username":string, "team":int}```|
| GET | user | string| ```/api/users/user/``` | Renvoie un objet JSON: ```{"username":string, "team":int}``` basé sur le nom de la variable "user" dans la requête. s'il n'existe pas, un objet error est renvoyé.|
| GET     |  server,  pseudo|string|    ```/api/profile/{server}/{pseudo}```    |   Renvoie les données d'un utilisateur (son nom, niveau, l'id de son icone ainsi que différents id cryptés utilisables pour les prochaines requêtes).    | 
| GET     |   server,  summonerId|string|  ```/api/ranks/{server}/{summonerId}``` |   Renvoie les stats globales de parties classées d'un utilisateur (son nombre de parties, les victoires/défaites et le mode dans lequel il a joué).    | 
| GET     |    server,  summonerId|string| ```/api/masteries/{server}/{summonerId}```     |   Renvoie les points de maitrises de tous les champions joués par un utilisateur.   | 
| GET     |    fullserver,  summonerPuuid|string| ```/api/history/{fullserver}/{summonerPuuid}```  |  Renvoie un tableau de string contenant les ID des 10 dernières parties. |
| GET     |    server,  idGame |string| ```/api/details/{server}/{idGame}``` |  Renvoie un objet JSON avec TOUTES les informations de la partie sur base de l'id passé en paramètre ainsi que le serveur choisi.