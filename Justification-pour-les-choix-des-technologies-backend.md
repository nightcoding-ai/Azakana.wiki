## Technologies choisies :
Langage : Python  
Web development : Django

## Justifications
Langage :  
Nous avons opté pour Python en tant que langage de programmation car l'équipe est plus familière avec celui-ci qu'avec JavaScript. La simplicité de lecture et d'écriture du langage nous a intéressé ainsi que son framework : Django.  


Web development :  
Django est un framework ayant fait ses preuves depuis sa création en 2005. Pourquoi l'avoir choisi plutôt que Flask ? Pour diverses raisons :  
- il impose une structure/arborescence à respecter, ce qui le rend ordonné.
- les migrations de db dans Django sont efficaces grâce à un ORM pré-fait qui facilite les db relationnelles.
- Django fournit la gestion de compte et de support de session nativement là où Flask aura besoin d'extensions.
- on peut accéder à un panneau de contrôle pour effectuer des opérations CRUD rapidement sur notre base de données.
- Django emploie un système d'applications plus difficiles à mettre en place mais plus simple de réutiliser par la suite contrairement à Flask qui a des blueprints plus simple à faire et à lancer.
- Flask est plus flexible : son but est de s'étendre. Cette liberté peut freiner le développement des équipes car bcp de décisions à prendre par rapport aux nombreuses extensions disponibles.
- Django supporte les requêtes asynchrones et possède une protection contre les attaques communes telles que : CSRF, XSS et SQL injection.