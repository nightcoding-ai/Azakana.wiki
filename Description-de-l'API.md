## API
Pour développer notre API, nous allons utiliser Postman. Celui-ci nous aidera à mettre en place notre API en la détaillant et la testant rapidement.
Voici un lien vers un workspace Postman public. Dans celui-ci nous avons détaillé l'API un maximum : https://www.postman.com/docking-module-candidate-67543766/workspace/azakana/collection/15544167-bb3b7ade-9a9a-4003-813e-21881194d9bc

Voici les différents endpoints de l'API.

| Méthode | Paramètres |     URL     | Description|
| ------- | ----------- | ---------- | ---------- |
| POST |  username, password |    api/rest-auth/   |   Renvoie un token d'authentification pour l'utilisateur    | 
| POST    |username, password1,password2, email|    api/rest-auth/registration/     |   Ajoute un utilisateur dans la base de données.     | 
| GET | / |    /api/Champions/     |   Renvoie la liste des champions de league of legends of leurs caractéristiques     | 
| GET     | str:server,  str:pseudo|    /api/profile/**{server}/{pseudo}**    |   Renvoie les données d'un utilisateur (son nom, niveau, l'id de son icone ainsi que différents id cryptés utilisables pour les prochaines requêtes).    | 
| GET     |   str:server,  str:summonerId|  /api/ranks/**{server}/{summonerId}** |   Renvoie les stats globales de parties classées d'un utilisateur (son nombre de parties, les victoires/défaites et le mode dans lequel il a joué).    | 
| GET     |    str:server,  str:summonerId| /api/masteries/**{server}/{summonerId}**     |   Renvoie les points de maitrises de tous les champions joués par un utilisateur.   | 
| GET     |    str:fullserver,  str:summonerPuuid| /api/history/**{fullserver}/{summonerPuuid}**  |  Renvoie un tableau de string contenant les ID des 10 dernières parties. |
| GET     |    str:server,  str:idGame | /api/details/**{server}/{idGame}** |  Renvoie un objet JSON avec TOUTES les informations de la partie sur base de l'id passé en paramètre.