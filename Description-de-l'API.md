## API
Pour faciliter le développement de l'API, nous avons employé Postman pour effectuer nos requêtes en localhost.  
Voici le lien d'un de nos workspaces avec des exemples de requêtes : https://www.postman.com/spacecraft-pilot-38159284/workspace/azakana-workspace/overview  


| Méthode | Paramètres | Type |     URL     | Description|
| ------- | ---------- | ---- | ----------- | ---------- |
| POST |  username, password |strings dans un formulaire |   ```/api/rest-auth/```   |   Renvoie un token d'authentification pour l'utilisateur    | 
| POST    |  username, password1, password2, email|strings dans un formulaire|    ```/api/rest-auth/registration/```     |   Ajoute un utilisateur dans la base de données en remplissant les champs "username", "password" et "email". (le champ "team" est vide par défaut)    | 
| GET | / | / |    ```/api/Champions/```     |   Renvoie la liste des champions de league of legends of leurs caractéristiques     | 
| GET | / | / | ```/api/teams/``` | Renvoie un tableau d'objets avec tous les noms d'équipes: ```{"id":int, "name":string}``` |
| GET | index | integer | ```/api/teams/{index}/```| Renvoie un objet ```{"name":string}``` comportant le nom de l'équipe sur base de l'index utilisé lors de la requête. Si l'id de l'équipe n'existe pas, un objet JSON error est renvoyé.|
| GET | / | / | ```/api/users/``` | Renvoie une liste d'objets ```{"id":int, "username":string, "email":string}``` contenant tous les utilisateurs inscrits|
| GET | user | string| ```/api/users/user/``` | Renvoie un objet JSON: ```{"id":int, "username":string, "email":string}``` basé sur le nom de la variable "user" dans la requête. s'il n'existe pas, un objet error est renvoyé.|
| GET     |  server,  pseudo|string|    ```/api/profile/{server}/{pseudo}```    |   Renvoie un objet JSON : ```{id":string, "accountId":string, "puuid":string, "name":string, "profileIconId":int, "revisionDate":int, "summonerLevel":int}```.    | 
| GET     |   server,  summonerId|string|  ```/api/ranks/{server}/{summonerId}``` |   Renvoie les stats globales de parties classées d'un utilisateur (son nombre de parties, les victoires/défaites et le mode dans lequel il a joué).    | 
| GET     |    server,  summonerId|string| ```/api/masteries/{server}/{summonerId}```     |   Renvoie les points de maitrises de tous les champions joués par un utilisateur.   | 
| GET     |    fullserver,  summonerPuuid|string| ```/api/history/{fullserver}/{summonerPuuid}```  |  Renvoie un tableau de string contenant les ID des 10 dernières parties. |
| GET     |    server,  idGame |string| ```/api/details/{server}/{idGame}``` |  Renvoie un objet JSON avec TOUTES les informations de la partie sur base de l'id passé en paramètre ainsi que le serveur choisi.|
| GET     | / | / | ```api/members/``` | Renvoie un tableau d'objets JSON ```{"id":int, "team_id":int, "user_id":int}```|
| GET     | user_id | integer | ```api/members/{user_id}``` | Renvoie un tableau d'objets JSON ```{"id":int, "team_id":int, "user_id":int}```|
| POST    | name, user_id | string, integer | ```api/create_team/``` | crée une équipe si elle n'existe pas avec le propriétaire de la requête (sur base de son user_id)|
| POST    | user_id, team_name | integer, string | ```api/add_player/``` | ajoute un utilisateur existant dans l'équipe actuelle|
| GET     | / | / | ```api/csrf_token/``` | permet d'obtenir le token CSRF pour avoir les droits de réaliser une requête POST dans la db|