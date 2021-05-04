## API
Pour développer notre API, nous allons utiliser Postman. Celui-ci nous aidera à mettre en place notre API en la détaillant et la testant rapidement.
Voici un lien vers un workspace Postman public. Dans celui-ci nous avons détaillé l'API un maximum : https://www.postman.com/docking-module-candidate-67543766/workspace/azakana/collection/15544167-bb3b7ade-9a9a-4003-813e-21881194d9bc

Voici les différents endpoints de l'API.

| Méthode | Paramètres |     URL     | Description|
| ------- | ----------- | ---------- | ---------- |
| GET|  / |    /users     |   Renvoie les utilisateurs    | 
| POST     |username, password, email|     /users     |   Ajoute un utilisateur dans la base de données     | 
| POST | usnermane, password|   /auth|   Crée une connexion de l'utilisateur en renvoyant un token d'authentification     | 
| POST     | name |    /summoner     |   Renvoie les données d'un utilisateur     | 
| POST     |   Id_RIOT|  /stats |   Renvoie les stats d'un utilisateur    | 
| POST     |    Id_RIOT| /mastery     |   Renvoie les maitrises de champion pour un utilisateur     | 
