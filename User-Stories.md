##  _User Story 1 : page d'accueil et recherche_
En tant que visiteur, joueur ou non joueur du jeu League of legends, je souhaite retrouver des informations PRECISES sur un compte UNIQUE dans une région UNIQUE parmi celles des serveurs de League of legends (Europe de l'Ouest, Europe de l'Est, Amérique de l'Ouest, Amérique de l'Est, Amérique  latine 1, Amérique latine 2, Japon, Russie, Oceanie, Turquie).  
Les informations recherchées sont : 
- le niveau du compte,
- l'icône du compte, 
- le pourcentage de victoire de la saison actuelle, 
- le nombre de parties totale (toutes saisons confondues), 
- la description détaillée des 20 dernières parties, 
- les top 3 des personnages les plus joués (nombre de parties jouées avec le personnage ainsi que le KDA (Kill, Death, Assist)).

Aussi pouvoir accéder aux informations relatives à tous les champions joués dans toutes les saisons depuis la création du système de classement de League of Legends (2010).

<details>

### SCENARIO
Le client arrive sur la page d'accueil à l'adresse : _www.Azakana.com/index_. Celle-ci se présente sous cette forme :  

![index](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/Azakana_Index.png)
Dans la barre de recherche, il inscrit le pseudonyme du compte à rechercher (si le pseudo n'existe pas, une erreur sera affichée). Dans le cas où tout s'est bien passé, le client accède à la page relative au compte recherché : _www.Azakana.com/nom_joueur/id_joueur/api_key_.  
Sur cette page, il retrouvera au centre un historique des parties coloré (vert pour les victoires, rouge pour les défaites), avec les noms de joueurs de chaque partie, les champions qu'ils ont joués, leur KDA, les objets achetés durant la partie.  
Exemple :  
![search](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/Azakana-SearchSummoner.png)
A droite un volet de navigation avec le choix des différentes saisons, chacune sera composée de toutes les données relatives à la saison. Le client pourra avoir accès via un affichage sur la droite des 3 personnages les plus joués du compte recherché. Le nom, le niveau du compte ainsi que son rang et le nombre de partie avec le pourcentage de victoire seront affichés au-dessus de l'historique. Ce dernier (l'historique) sera cliquable afin de développer les informations qui y sont liées.
</details>

***

## _User Story 2 : création d'un compte sur Azakana_
En tant que client , je souhaite m'inscrire sur le site d'Azakana, pour pouvoir profiter de l'avantage à l'accès de création d'équipe et du management de celle-ci. 

<details>

### SCENARIO
Le client arrivé sur la page d'accueil _www.Azakana.com/index_ clique sur le lien en haut à droite "s'inscrire". Quand le visiteur a cliqué sur ledit lien, il est redirigé vers la page _www.Azakana.com/inscription_.  
Maquette :  
![login](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/Azakana.png)
Il devra indiquer un nom de compte (respectant certaines restrictions), un mot de passe à vérifier en le tapant une seconde fois et une adresse e-mail pour valider l'inscription. Après s'être inscrit le client est redirigé vers la page d'accueil des utilisateurs connectés, à l'adresse www.Azakana.com/index/connected.
</details>

***

## _User story 3 : connexion_
En tant que client inscrit sur le site, Je souhaite pouvoir me connecter.

<details>

### SCENARIO
Le client qui s'est inscrit auparavant, se connecte via l'onglet "connexion", il est redirigé vers la page www.Azakana.com/connexion. 
![login](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/Azakana.png)
Si le client se trompe dans son compte ou son mot de passe(sans préciser lequel des deux est mauvais pour assurer une sécurité plus avancée), un message d'erreur apparaît : "Wrong username or password". Le client arrive à se connecter et est redirigé à la page www.Azakana.com/index/connected.
</details>

***

## _User Story 4 : création d'équipe_
En tant que client connecté, je souhaite pouvoir accéder à l'option "team management", qui m'offre l'opportunité de créer ma propre équipe avec d'autres utilisateurs inscrits. Je souhaite pouvoir donner un nom personnalisé pour mon équipe ainsi qu'un icône d'avatar pour celle-ci.

<details>

### SCENARIO
Le client connecté auparavant, se trouvant à la page _www.Azakana.com/index/connected_, clique sur le premier onglet dans le menu, et il est alors redirigé vers la page _www.Azakana/tmManagement_. Le client n'ayant pas d'équipe aura accès à un bouton "Créer mon équipe", le client est alors directement redirigé vers _www.Azakana/tmManagement/nwTeam_.  
Le client créé le nom de l'équipe ainsi qu'un icône pour celle-ci. Si le nom se trouve déjà dans la base de données, un message affiche "Name already used". La page se rafraichit, une barre de recherche apparaît. Il écrit dedans pour rechercher l'utilisateur qu'il veut rajouter dans son équipe, si cet utilisateur n'existe pas, rien ne s'affiche tant que le nom entré n'est pas le nom d'un utilisateur existant. L'équipe est alors validée quand les 4 invités ont rejoint ladite équipe.  

### Tâches 
- Le client doit savoir créer un nom d'équipe via un champ texte.
- Si le nom de son équipe est déjà utilisé il faudra afficher un message d'erreur "Name already used".
- Une fois que l'équipe est crée il pourra ajouter des utilisateurs via une barre de recherche, ce sont les pseudos dans le jeu qui seront la lien pour ajouter un joueur. 
- En cas d'utilisateur introuvable, aucun message d'erreur s'affiche, il faut simplement que l'utilisateur entre un pseudo existant.
- Si un utilisateur est invité dans une équipe il devra créer un compte lié à son compte league of legends, il recevra une notification qu'il est invité.
- Le créateur de l'équipe aura la possibilité d'ajouter une image.

### Où puis-je créer mon équipe?
Le mode création d'équipe sera disponible via le nom "Equipe" dans la barre de menu de la page, l'utilisateur sera redirigé vers une page avec les différentes fonctionnalités cités dans la section tâchés.  

### Arborescence de fichier
Cette partie sera faite dans un fichier equipe.js, on doit utiliser du react pour la mise en forme ainsi que du css. Cela se trouvera dans le dossier "Azakana/gui/src/components/pages".  

### Critères d'acceptation
- La totalité des fonctionnalités citées doivent être fonctionnel entièrement.
- La partie visuel doit respecter les codes couleurs de la page Home.
- Le code est bien fait avec les mêmes langages (Django, React).
</details>

***

## _User story 5 : planning d'équipe_
En tant que client et fondateur d'une nouvelle équipe je souhaite pouvoir planifier via l'onglet "Team Management", des rendez-vous avec tous les joueurs.

<details>

### SCENARIO
Un utilisateur connecté étant membre d'une équipe doit pouvoir écrire dans un calendrier/agenda les jours où il y a entrainement. Cette fonctionnalité doit être utilisable par tous les membres mais le créateur de l'équipe peut choisir de retirer les droits d'accès en écriture aux membres.  
La planification sur un outil commun facilite la communication du groupe et permet de prévoir du temps libre.

### Pré-requis:  
- Avant de pouvoir faire un planning d'équipe, il faut que la création d'équipe soit implémentée et fonctionnelle.
- Se renseigner sur  l'ajout de calendrier/agenda dans une page web (comment faire)
- Un lien/onglet (à définir lors de la création d'équipe) doit pouvoir rediriger sur cette US  

Comment atteindre le planificateur ?  
Il faut être connecté et appartenir à une équipe (peu importe sa taille) et aller dans l'onglet Team management dans la navbar. Une fois dedans, l'équipe s'affiche avec les membres et leurs informations et un onglet/box/lien (sera déterminé avec la US4) doit amener sur cette page.

### Tâches:
Le calendrier amène vers une page qui lui est destiné, il est disposé comme tel :  
- une semaine est affichée (pas un mois ou un jour détaillé)
- les jours sont sous forme de colonne (Lundi, Mardi...Dimanche)
- chaque jour commence à minuit et se termine à 23:59
- les colonnes sont divisées en bloc de 2h (=12 blocs de 2h)
- on peut écrire dans les blocs (taille responsive en fonction de la longueur du texte)
- les blocs peuvent être remplis avec une palette de couleur
- un bouton "réinitialiser" (en blanc) doit pouvoir remettre à zéro tous les blocs
- afficher message de vérification avant la réinitialisation
- un bouton "sauvegarder" (en vert) qui valide le calendrier avec ses informations
- lorsqu'on sauvegarde, on doit être redirigé vers la page d'accueil de l'équipe avec une notification de validation

Le calendrier doit être lié à l'équipe -> on effectue une requête avec le nom de l'équipe avant de l'afficher pour voir s'il ne contient pas des données précédentes.  
### Arborescence dans le projet
Cette fonctionnalité sera créée dans le dossier ```Azakana/gui/src/components/pages``` sous le nom "planning.js" et emploiera du react.  
Si nécessaire, créer une feuille css dans le même répertoire en tant que "planning.css".

### Critères d'acceptation
Pour que la User Story soit validée, il faut que:
- le calendrier soit utilisable par plusieurs personnes
- pouvoir stocker les infos des blocs dans la database
- avoir un affichage commun avec tous les membres de l'équipe
- effectuer une requête api lorsqu'on accède au planning pour récupérer les données présentes
- les boutons soient fonctionnelles

</details>

***

## _User Story 6 : accéder aux notes de patch officielles_
En tant que client je souhaite pouvoir lire le dernière PATCH mis en jeu dans le jeu League Of Legends.

<details>

### SCENARIO
Le client clique sur l'onglet "Patch notes" , Il apparait sur une page ou il pourra ouvrir les différents patch qui ont été mis sur league of legend cela.
### EXPLICATION
Acceptation: La us est validé si le client arrive sur une page et qu'il puisse accéder aux information que chacun des différents patch.  
Prérequis: Il faut que l'api de riot et django puisse communiquer ensemble.  
Lien d'accès: www.Azakana/patch  
Input: il n'y a aucun champs à remplir, les textes afficher sur la page seront les informations traité par l'api et mis en page grâce à react.  
API: L'api sera django qui va envoyer les données récupérer sur riot vers react.  
Réussite: Il se passe rien de spécial juste l'utilisateur pourra voir les différents patch.  
Erreur: Afficher un message d'erreur.  
</details>

***

## _User Story 7 : taux de victoire par champion_
En tant que client je souhaite pouvoir voir l'INTEGRALITE  des champions de League of Legends disponibles, ainsi que le pourcentage de victoire de chacun d'entre eux.

<details>

### SCENARIO
Le client clique sur l'onglet "Champions", il est redirigé sur la page _www.Azakana.com/champs_. Il peut voir chacun des champions dans une liste de 10 champions par ligne. Il peut voir le pourcentage de victoire d'un champions en cliquant sur son icône.
</details>

***

## _User Story 8 : accéder à la plateforme de diffusion de flux officielle_
En tant que client je souhaite pouvoir voir les matchs compétitifs du jeu League of Legends.

<details>

### SCENARIO
Le client clique sur l'onglet "E-sport", il est redirigé sur le site officiel de League of Legends, dans la partie E-sport, dans la langue Anglais.
</details>