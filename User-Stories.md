##  _User Story 1 : page d'accueil et recherche_

<details>
 
### Description 
En tant que visiteur, joueur ou non joueur du jeu League of legends, je souhaite retrouver des informations PRECISES sur un compte UNIQUE dans une région UNIQUE parmi celles des serveurs de League of legends (Europe de l'Ouest, Europe de l'Est, Amérique de l'Ouest, Amérique de l'Est, Amérique  latine 1, Amérique latine 2, Japon, Russie, Oceanie, Turquie).  
Les informations recherchées sont : 
- le niveau du compte,
- l'icône du compte, 
- le pourcentage de victoire de la saison actuelle, 
- le nombre de parties totale (toutes saisons confondues), 
- la description détaillée des 20 dernières parties, 
- les top 3 des personnages les plus joués (nombre de parties jouées avec le personnage ainsi que le KDA (Kill, Death, Assist)).

### Scenario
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

<details>

### Description
En tant que client , je souhaite m'inscrire sur le site d'Azakana, pour pouvoir profiter de l'avantage à l'accès de création d'équipe et du management de celle-ci.

### Scenario
Le client arrivé sur la page d'accueil _www.Azakana.com/index_ clique sur le lien en haut à droite "s'inscrire". Quand le visiteur a cliqué sur ledit lien, il est redirigé vers la page _www.Azakana.com/inscription_.  
Maquette :  
![login](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/Azakana.png)
Il devra indiquer un nom de compte (respectant certaines restrictions), un mot de passe à vérifier en le tapant une seconde fois et une adresse e-mail pour valider l'inscription. Après s'être inscrit le client est redirigé vers la page d'accueil des utilisateurs connectés, à l'adresse www.Azakana.com/index/connected.
</details>

***

## _User story 3 : connexion_

<details>

### Description 
En tant que client inscrit sur le site, Je souhaite pouvoir me connecter.

### Scenario
Le client qui s'est inscrit auparavant, se connecte via l'onglet "connexion", il est redirigé vers la page www.Azakana.com/connexion. 
![login](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/Azakana.png)
Si le client se trompe dans son compte ou son mot de passe(sans préciser lequel des deux est mauvais pour assurer une sécurité plus avancée), un message d'erreur apparaît : "Wrong username or password". Le client arrive à se connecter et est redirigé à la page www.Azakana.com/index/connected.
</details>

***

## _User Story 4 : création d'équipe_

<details>

## User story 4.0 : pouvoir créer une équipe
### Estimation de temps : 3 jours
### Description
En tant que client connecté, je souhaite pouvoir accéder à l'option "team management", qui m'offre l'opportunité de créer ma propre équipe avec d'autres utilisateurs inscrits. Je souhaite pouvoir donner un nom personnalisé pour mon équipe ainsi qu'un icône d'avatar pour celle-ci.

### Scenario
Dans le cas d'un client connecté, créé le nom de l'équipe ainsi qu'un icône pour celle-ci. Si le nom se trouve déjà dans la base de données, un message affiche "Name already used". Une barre de recherche apparaît, il pourra  rechercher l'utilisateur qu'il veut rajouter dans son équipe. Si cet utilisateur n'existe pas, rien ne s'affiche tant que le nom entré n'est pas le nom d'un utilisateur existant. L'équipe est alors validée quand les 4 invités ont rejoint ladite équipe.  
Dans le cas d'un client non-connecté, il aura besoin de passer par l'étape de connexion/inscription. Ensuite il pourra accéder à l'onglet de création d'équipe.  
Dans le cas d'un joueur invité, celui-ci recevra une notification lors de la connexion sur le site afin de lui indiquer qu'il peut rejoindre une équipe.  

### Tâches 
- Le client doit savoir créer un nom d'équipe via un champ texte.
- Si le nom de son équipe est déjà utilisé il faudra afficher un message d'erreur "Name already used".
- Une fois que l'équipe est crée il pourra ajouter des utilisateurs via une barre de recherche, ce sont les pseudos dans le jeu qui seront la lien pour ajouter un joueur. C'est le même fonctionnement que la recherche de profil de la US1.
- En cas d'utilisateur introuvable, aucun message d'erreur s'affiche, il faut simplement que l'utilisateur entre un pseudo existant.
- Si un utilisateur est invité dans une équipe il devra créer un compte lié à son compte league of legends, il recevra une notification qu'il est invité.
- Le créateur de l'équipe aura la possibilité d'ajouter une image.

### Où puis-je créer mon équipe?
Le mode création d'équipe sera disponible via le nom "Equipe" dans la barre de menu de la page, l'utilisateur sera redirigé vers une page avec les différentes fonctionnalités cités dans la section tâchés.  

### Arborescence de fichier
Cette partie sera faite dans un fichier equipe.js, on doit utiliser du react pour la mise en forme ainsi que du css. Cela se trouvera dans le dossier "Azakana/gui/src/components/pages".  

### Critères d'acceptation
- La totalité des fonctionnalités citées doivent être fonctionnel entièrement.
- La partie visuelle doit respecter les codes couleurs de la page Home.
- Le code est bien fait avec les mêmes langages (Django, React).

## User story 4.1 : rejoindre une équipe (modifié par Simon Périquet le 14/08)
###Estimation de temps : 3 jours
###Description
En tant que joueur connecté je souhaite pouvoir rejoindre une équipe qui existe sur Azakana.

###Scénario
L'utilisateur connecté se dirige sur l'onglet "Equipe", de là il peut cliquer sur le bouton rejoindre une équipe. La liste des équipes s'afficher, l'utilisateur peut alors cliquer sur celle qui désire rejoindre.

###Tâches 
-L'utilisateur ne doit pas pouvoir rejoindre une équipe qui est déjà pleine.
-Si l'utilisateur rejoint une équipe déjà pleine, un message d'erreur s'affiche.



## User story 4.2 : ajouter des membres tant que chef d'équipe (modifié par Simon Périquet le 14/08)
###Estimation de temps : 1 jour
###Description
En tant que chef de ma propre équipe je souhaite rajouter des membres dans mon équipe.

###Scénario
L'utilisateur connecté se rend dans l'onglet équipe où il peut modifier son équipe, de là selon la place disponible dans son équipe, il peut rajouter des joueurs dans celle-ci.

###Tâches 
-L'utilisateur ne peut pas rajouter plus de 4 joueurs.
-Le joueur recherché doit exister dans la base de donnée d'Azakana.



</details>

***

## _User story 5 : planning d'équipe_

<details>

### Durée prévue : 1 à 2 jours

### Description
En tant qu'utilisateur connecté ET membre d'une équipe, je souhaite pouvoir organiser/prévoir des séances de jeu avec le groupe, sur un agenda visible par les membres afin de disposer d'un support commun pour faciliter la communication.

### Scenario 1: L'utilisateur est membre d'une équipe
Etant donné que l'utilisateur est membre d'une équipe et qu'il ne s'est pas fait retirer les droits d'écriture sur le planning,
lorsqu'il cliquera sur le lien du planning, il pourra voir et modifier les horaires notées.

### Scenario 2: L'utilisateur est chef d'une équipe
Etant donné que l'utilisateur est chef de l'équipe, il peut accéder au planning pour y écrire ou modifier le contenu des autres utilisateurs.

### Pré-requis:  
- Avant de pouvoir faire un planning d'équipe, il faut que la création d'équipe soit implémentée et fonctionnelle.
- Un lien depuis la page de team management doit rediriger sur le planning.

### Tâches:
Le calendrier est disposé comme tel :  
- une semaine est affichée
- on peut écrire dans les blocs (taille responsive en fonction de la longueur du texte)
- un bouton "réinitialiser" (en blanc) doit pouvoir remettre à zéro tous les blocs
- afficher message de vérification avant la réinitialisation !
- un bouton "sauvegarder" (en vert) qui valide le calendrier avec ses informations
- lorsqu'on sauvegarde, on doit être redirigé vers la page d'accueil de l'équipe avec une notification de validation

### Arborescence dans le projet
Cette fonctionnalité sera créée dans le dossier ```Azakana/gui/src/components/pages``` sous le nom "planning.js" et emploiera du react.  
Si nécessaire, créer une feuille css dans le même répertoire en tant que "planning.css".

### Critères d'acceptation
Pour que la User Story soit validée, il faut que:
- le calendrier soit utilisable par plusieurs personnes
- pouvoir stocker les infos des blocs dans la database
- avoir un affichage commun avec tous les membres de l'équipe (pas d'erreurs de synchronisation ou instances individuelles)
- les boutons soient fonctionnels
- seul le chef d'équipe puisse changer les droits d'écriture

</details>

***

## _User Story 6 : accéder aux notes de patch officielles_

<details>

### Durée prévue: très rapide (moins d'une heure)

### Description
En tant que client je souhaite pouvoir me renseigner sur les changements récents implémentés dans le jeu League of Legends ainsi que les précédents patchs.

### Scenario
Le client clique sur l'onglet "Patch notes" , Il apparait sur une page avec un bouton central le redirigeant dans un nouvel onglet sur la page officielle des notes de patch de League of Legends.
 
</details>

***

## User Story 7 : Liste des Champions

<details>

### Description
En tant que client je souhaite pouvoir voir l'INTEGRALITE des champions de League of Legends disponibles, ainsi que leurs statistiques.

### Scenario
Le client clique sur l'onglet "Champions", il est redirigé sur la page _www.Azakana.com/champions. Il peut voir chacun des champions afficher chacun dans un bouton. En cliquant sur le bouton du champion voulu, la page sera rafraichi et l'utilisateur pourra donc voir les stats de ce champion.
### EXPLICATION
Acceptation: La us est validé si le client arrive sur une page et qu'il puisse accéder aux informations des statistiques pour chaque champion en cliquant sur le bouton du champion souhaité. 
Prérequis: Il faut que l'api de riot et django puisse communiquer ensemble.  
Lien d'accès: www.Azakana/champions. 
Input: il n'y a aucun champs à remplir, les textes afficher sur la page seront les informations traitées par l'api et mis en page grâce à react.  
API: L'api sera django qui va envoyer les données récupérer sur riot vers react.  /api/champions 
Réussite: Il se passe rien de spécial juste l'utilisateur pourra voir ses différents taux de victoire avec les champions.  
Erreur: Afficher un message d'erreur.  
</details>

***

## _User Story 8 : accéder à la plateforme de diffusion de flux officielle_

<details>

### Description
En tant que client je souhaite pouvoir voir les matchs compétitifs du jeu League of Legends.

### Scenario
Le client clique sur l'onglet "E-sport", arrivé sur cette page il peut choisir 4 streamers différents dont leurs noms seront affiché dans des boutons. En cliquant sur le bouton, un stream se lancera avec le streamer sélectionné. Par défaut il y a déjà un stream qui est lancé sur le premier streamer de la liste.
</details>

## User Story 9 : Images Champions:  
<details>  

### Description  
En tant qu'admin je peux ajouter ou supprimer une photo pour un champion sur la page de celui-ci.

### Scenario  
Je suis sur la page du champion, en cliquant sur un bouton afficher à l'écran je peux ajouter une photo pour un champion. Dans le cas ou il y a déjà une photo je peux alors décider de supprimer la photo.
</details>
