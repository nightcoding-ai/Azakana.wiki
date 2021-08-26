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