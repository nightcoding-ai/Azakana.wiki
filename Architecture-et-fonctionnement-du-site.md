# Arborescence des fichiers  

Notre projet est un mélange de 2 technologies disposant chacune d'une arborescence propre.  
Afin de rendre l'ensemble cohérent nous avons utilisé l'infrastructure de Django globalement, et ajouter le dossier frontend contenant la structure optimale de React.  
## 1) Arborescence globale
<details>

![Arborescence globale](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/arborescence_img/arbo_globale.png)  
### Dossiers importants  
- api : il s'agit de notre application django servant de backend
- frontend : l'application React contenant TOUS les fichiers nécessaires au fonctionnement du frontend (css, js, index.html)
- School : le fichier de configuration global du projet

</details>

## 2) Contenu dossier api
<details>

![Arborescence api](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/arborescence_img/app_api.png)  
Tous les fichiers créés par défaut lors d'un ```python manage.py startapp api```.  
Seul le code présent à l'intérieur de chacun d'entre eux a été modifié, les noms sont restés inchangés.

</details>

## 3) Arborescence frontend 
<details>

![Arborescence frontend](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/arborescence_img/frontend_globale.png)  
### Dossiers importants 
- build : la version de production qui est une compilation de la version locale (commande ```npm run build``` dans le dossier frontend).
- node-modules : toutes les dépendances installées et requises pour nos composants
- public : contient 'index.html' qui va se lier lors de la compilation avec nos pages dans le dossier 'src'
- src : la partie principale du développement frontend. C'est ici que nos pages et composants sont créés

</details>

## 4) Arborescence dossier src
<details>

![Arborescence src](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/arborescence_img/frontend_details.png)  
Chaque composant possède un dossier qui lui est propre excepté. Ce dossier contient au minimum :  
- un fichier javascript : il s'agit de la classe du composant avec ses fonctions et son code jsx
- un fichier css lié au fichier javascript

### Fichiers importants 
Tous les fichiers et dossiers ont leur importance, cependant il est important de savoir que les fichiers : ```app.js, global.js et index.js``` sont vitaux au fonctionnement et compilation des scripts lors du build par npm.

</details>

## 5) Contenu dossier pages 
<details>

![Arborescence pages](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/arborescence_img/pages.png)  
Ce dossier est différent de ceux cités plus haut dans l'arborescence car il s'agit des pages principales (utilisées lors du routage avec React/Django) qui vont appeler d'autres composants à l'intérieur d'elles.

</details>

## 6) Contenu dossier School
<details>

![Arborescence School](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/arborescence_img/config_projet.png)  
Le dossier primordial au lancement et l'exécution des services Django.  
le fichier ```settings.py``` contient toutes les informations importantes concernant les paramètres du projet (sécurité, dossier static...).  
```urls.py``` liste les chemins d'accès disponibles parmi l'achitecture du projet Azakana.

</details>

# Fonctionnement du site
Pour pouvoir faire fonctionner notre site, il faut que Django dispose d'un template à utiliser en page d'accueil.  
Vu que nous travaillons avec React, nous avons lié la page 'index.html' dans le dossier ```frontend/build/index.html``` en tant que TemplateView (nécessaire lorsqu'on souhaite se baser sur une autre page que celle fournie par défaut) dans le fichier ```School/urls.py```



# Techniques de déploiement
Pour déployer notre site il faut que les parties frontend et backend soient prêtes à la production.  
### Pour le frontend :  
<details>

on se déplace dans le répertoire frontend avec la console, et on compile via ```npm run build```.  
Si tous les fichiers sont valides, un dossier 'build' sera créé ou mis à jour sur base de cette compilation dans le dossier frontend.  
Si la compilation échoue, il faut analyser la console et regarder les lignes/composants problématiques dans le dossier src.

</details>

### Pour le backend

<details>

Vérifier que les tables soient à jour (fields, data, constraint...) via  
1. ```python manage.py makemigrations```
2. ```python manage.py migrate```  
Si pas de changements en console, alors le projet est prêt à être cloné sur un serveur vps.  

</details>

Dans notre cas, nous servons Django avec NGINX et GUNICORN.  
Voici les différentes étapes à suivre pour servir notre infrastructure sur un serveur Linux (à partir d'un dossier que vous aurez choisi au préalable):  
1. ```sudo apt install nginx```
2. ```sudo apt install -y python3-venv``` : module pour créer un environnement Python
3. ```python3 -m venv django_env``` : création du dossier de l'environnement
4. ```source django_env/bin/activate``` : activation de l'environnement
5. ```pip install django```
6. ```pip install gunicorn```
7. ```git clone https://github.com/nightcoding-ai/Azakana.git``` : on clone notre projet dans le dossier auquel on se situe
8. ```nano Azakana/School/settings.py``` : on va ouvrir un éditeur de texte et afficher les options globales du projet
9. on vient changer la variable ```ALLOWED_HOSTS = []``` par l'addresse IP du serveur  
![allowed_hosts](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/cmd_vps/allowed_hosts.png)
10. ```mkdir conf``` -> ```nano conf/gunicorn_config.py``` : création d'un dossier conf et du fichier de configuration gunicorn  
Voici les informations à écrire (à adapter selon le chemin d'accès et l'IP du serveur)  
![gunicorn config](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/cmd_vps/gunicorn_config.png)
11. ```gunicorn -c conf/gunicorn_config.py School.wsgi``` -> ```CTRL+Z``` -> ```bg``` : lancement des processus gunicorn en arrière-plan  
12. ```sudo service nginx start``` : lancement du service nginx
13. ```sudo nano /etc/nginx/sites-available/Azakana``` : on vient modifier le fichier vierge avec les informations suivantes (à adapter avec votre situation)  
![sites available](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/cmd_vps/sites-available.png)
14. ```cd /etc/nginx/sites-enabled/``` -> ```sudo ln -s /etc/nginx/sites-available/Azakana``` : on créé un lien qui indique à nginx que notre projet est actif
15. ```sudo systemctl restart nginx``` : on rédemarre le service pour prendre en compte les changements
