# Serveur

Le site est héberger sur un vps qui est sécurisé au niveau de l'accès de celui-ci.  
Le serveur à un pare-feu fail2ban qui permet de bloquer les adresse ip inconnues qui tentent de rentrer dans le système.  
La sécurité au niveau du serveur se fait via un certificat ssl directement pris sur la plateforme IONOS. Cette plateforme héberge mon vps et donne le nom de domaine Azakana.fr.  
Le certificat ssl permet donc de crypter les données du serveurs grâce à une clé publique et une clé privée. La clé publique est utilisée pour chiffrer n'importe quel message et une clé privée qui permet de déchiffrer le message.  
Le certificat ssl permet aussi de renforcer la confiance vis à vis des utilisateurs du site internet.  
Sinon pour sécuriser le serveur on peut aussi changer le port d'écoute. Ce qui permet d'éviter certaines attaques.  
Et faire des mises à jour régulièrement.  

# Logiciel

Pour la sécurité niveau logiciel, React et Django permettent de mettre en place un premier système sécuriser.  
Par exemple React permet d'éviter les attaques de type XXS grâce à son architecture. Les attaques XSS permettent d'injecter du contenu sur la page web. Ce qui provoque des actions sur le navigateur.  
Django utilise le CSRF middleware et le template tag CSRF qui sont des protections qui évitent les attaques de type CROSS SITE. Ce genre d'attaques consiste à injecter du code malicieux à travers le bouton d'un formulaire ou du javascript.  

 
# Base de données

La base de données est utilisable seulement par les supers utilisateurs. Ceux-ci sont créer directement dans la ligne de commande de django pendant la phase de déploiement.  
Tout les autres utilisateurs qui se connecterons ne pourront pas avoir accès à cette base de données car ceux-ci seront considéré comme des utilisateurs lambda.  
La base de données est dans un premier temps sécurisé sur le vps grâce à fail2ban qui permet de bloquer les intrus. Ensuite, il y a un maximum de tentatives de connexion à la DB.  
Lorsque la base de données à besoin de faire des requêtes POST. Elle fait un requête GET d'un token donnant la permission d'écrite dans la base de données.

# RGPD 

L'utilisateur est averti sur le site web grâce à un footer qui explique que certaines informations sont utilisé pour le bon fonctionnement du site web. 
Mais nous n'utilisons pas les données à des fins commerciales (publicités, revente , etc).  
Nous utilisons des cookies l'utilisateur est donc averties dans le footer que un cookie est utilisé pour l'identifier sur le site web. Le cookie sert qu'a cela.  


# Outils de vérification

https://transparencyreport.google.com/safe-browsing/search

