# Serveur

Le site est héberger sur un vps qui est sécurisé au niveau de l'accès de celui-ci.  
La sécurité au niveau du serveur se fait via un certificat ssl directement pris sur la plateforme IONOS. Cette plateforme héberge mon vps et donne le nom de domaine Azakana.fr.  
Le certificat ssl permet donc de crypter les données du serveurs grâce à une clé publique et une clé privée. La clé publique est utilisée pour chiffrer n'importe quel message et une clé privée qui permet de déchiffrer le message.  
Le certificat ssl permet aussi de renforcer la confiance vis à vis des utilisateurs du site internet.  
Sinon pour sécuriser le serveur on peut aussi changer le port d'écoute. Ce qui permet d'éviter certaine attaque.  
Et faire des mises à jour régulièrement.  

# Logiciel

Sécurisation de base grâce à Django qui fournit un panel de protection contre les attaques malveillantes.  
 
# Base de données

La base de données est utilisable seulement par les supers utilisateurs. Ceux-ci sont créer directement dans la ligne de commande de django pendant la phase de déploiement.  
Tout les autres utilisateurs qui se connecterons ne pourront pas avoir accès à cette base de données car ceux-ci seront considérer comme des utilisateurs lambda. 

# Outils de vérification

https://transparencyreport.google.com/safe-browsing/search

