# Serveur

Le site est héberger sur un vps qui est sécurisé au niveau de l'accès de celui-ci.  
La sécurité au niveau du serveur se fait via un certificat ssl.  
Ce certificat à été pris sur ce site : https://certbot.eff.org/  

# Logiciel

Sécurisation de base grâce à Django qui fournit un panel de protection contre les attaques malveillantes.  
 
# Base de données

La base de données est utilisable seulement par les supers utilisateurs. Ceux-ci sont créer directement dans la ligne de commande de django pendant la phase de déploiement.  
Tout les autres utilisateurs qui se connecterons ne pourront pas avoir accès à cette base de données car ceux-ci seront considérer comme des utilisateurs lambda. 

# Outils de vérification

https://transparencyreport.google.com/safe-browsing/search

