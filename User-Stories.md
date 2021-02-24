### User Story 1
En tant que client, joueur ou non joueur du jeu League of legends, je souhaite retrouver des informations PRECISES sur un compte UNIQUE dans une région UNIQUE parmis celles des serveurs de League of legends (Europe de l'Ouest, Europe de l'Est, Amérique de l'Ouest, Amérique de l'Est, Amérique  latine 1, Amérique latine 2, Japon, Russie, Oceanie, Turquie). Les informations recherchées sont le niveau du compte recherché, l'icône du compte recherché, le pourcentage de victoire, le nombre de parties totale, la description détaillée des 20 dernières parties, Les top 3 des personnages les plus joués(nombre de parties jouées avec le personnage ainsi que le KDA(Kills, Death, Assist)). Aussi pouvoir accéder aux informations relatives à tous les champions joués dans toutes les saisons depuis la création du système de classement de League of Legends(2010).

## SCENARIO:
Le client se dirige sur la page principale d'accueil à l'adresse : www.Azakana.com/index.html, Via un choix de bouton pour choisir la bonne région du compte(car le pseudonyme du compte de jeu est seulement UNIQUE par REGION, deux comptes joueurs peuvent avoir le même pseudonyme si ils sont dans des régions distinctes), dans la barre de recherche, il inscrit le pseudonyme du compte à rechercher(si le pseudo est mauvais ou contient une erreur de frappe, il peut: renvoyer vers un profil qui existe avec cette erreur de frappe ou redigérer vers la page : www.Azakana.com/error). Dans le cas où tout s'est bien passé, le client accède à la page relative au compte recherché : www.Azakana.com/nom_joueur/id_joueur/api_key. 
Dans cette page, il retrouvera au centre de la page un historique des parties colorées(vert pour les victoires, rouge pour les défaites), avec les noms de joueurs de chaque parties, les champions qu'ils ont joué, leur KDA, les objets achetés durant la partie. A la droite le client, pourra cliquer sur les onglets des saisons différentes, chacune sera composée de tous les données relatives à la saison. Le client pourra avoir accès via un affichage sur la droite des 3 personnages les plus joués du compte recherché. De plus en haut le nom, le niveau du compte ainsi que son rang et le nombre de partie avec le pourcentage de victoire sera affichée, à cet endroit, le client ne pourra pas cliquer dessus. Le client clique sur l'une des parties de l'historique pour la développer, il verra des informations complémentaires.

### User Story 2
En tant que client , je souhaite m'inscrire sur le site d'Azakana, pour pouvoir profiter de l'avantage à l'accès de création d'équipe et du managament de celle-ci. 

## SCENARIO
Le client arrivé sur la page d'accueil www.Azakana.com/index.html, clique sur le lien en haut à droite "s'inscire". Quand le client a cliqué sur le dit lien, il est redirigé vers la page www.Azakana.com/inscription. Il devra indiquer un nom de compte(respectant certaines restrictions), un mot de passe à vérifier en le tapant une seconde fois et une adresse e-mail pour confirmer la validation de l'inscription. Après s'être inscrit le client est redirigé vers la page d'accueil des utilisateurs connectés, à l'adresse www.Azakana.com/index/connected. 

### User story 3
En tant que client inscrit sur le site, Je souhaite pouvoir me connecter.

## SCENARIO
Le client qui s'est inscrit auparavant, se connecte via l'onglet "se connecter", il est redirigé vers la page www.Azakana.com/connexion. Si le client se trompe dans son compte ou son mot de passe(sans préciser lequel des deux est mauvais pour assurer une sécurité plus avancée), un message d'erreur apparaît : "Wrong username or password". Le client arrive à se connecter et est redirigé à la page wwww.Azakana.com/index/connected.

### User Story 4
En tant que client connecté, je souhaite pouvoir accéder à l'option "team management", qui m'offre l'opportunité de créer ma propre équipe avec d'autres clients inscrits sur le MEME SITE. 

## SCENARIO
Le client connecté auparavant, se trouvant à la page wwww.Azakana.com/index/connected, clique sur le premier onglet dans le menu de gauche, et il est alors redirigé vers la page www.Azakana/tmManagement. Le client n'ayant pas d'équipe aura accès à un bouton "Créer mon équipe", le client est alors directement redirigé vers www.Azakana/tmManagement/nwTeam. Il écrit dans la barre de recherche pour trouver un utilisateur




