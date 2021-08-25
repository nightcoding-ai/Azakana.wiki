### Etape 1 Téléchargement de l'ensemble des fichiers

<details>

Rendez vous à l' URL suivante : https://github.com/nightcoding-ai/Azakana.

Via le bouton **Code** :

Soit : Choississez l'option _Open with Github Desktop_ si celle-ci est installée sur votre ordinateur.

![githubdesktop](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/manuel/Manuel_Installation_etape1_choix1.png)

Soit : Choississez l'option _Download zip_ pour télécharger les fichiers sous forme de dossier .Zip. Il suffit alors de l'extraire où vous le souhaitez.

![githubzip](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/manuel/Manuel_Installation_etape1_choix2.png)

</details>

### Etape 2 Installer Django et ses dépendances

<details>

Vous pouvez choisir de suivre le tutoriel de la documentation de Django officielle pour installer Django à l'URL suivante : https://docs.djangoproject.com/fr/3.2/howto/windows/

Sinon, vous pouvez suivre les étapes:

## Sous Windows

1)Cliquez sur l'image Windows en bas à gauche.

![windows](https://github.com/nightcoding-ai/Azakana/blob/main/wiki_IMG/manuel/Manuel_Installation_etape2_cmd.png)

2)Tapez _cmd_ puis sur entrer.

3)Déplacez vous dans le répertoire où se situe le dossier Azakana, rentrez la commande comme ci-dessous:

```
py -m pip install Django

```

4)Rentrez cette suite de commandes (elle permet d'installer les dépendances requises pour que le site web puisse marcher):

```
pip install django-bootstrap4

python -m pip install django-cors-headers

pip install django-rest-auth

pip install djangorestframework

python -m pip install django-allauth

```

</details>

### Etape 3 : Lancer le serveur sur votre machine

<details>

```
py .\manage.py runserver

```

## Sous MacOs

1) Allez dans la barre de recherche et recherchez terminal

2) Suivez les mêmes étapes que pour Windows ( **CAUTION** Les commandes n'ont pas la même forme sous MacOs )

</details>

### Tips

<details>

Si vous décidez de développer:

-Pour tout changement dans le frontend, pour mettre à jour celui-ci, rentrez dans le répertoire _frontend_ : 

```
cd frontend
npm run build

```
-Pour tout changer sur la base de données, rentrez dans le répertoire racine _Azakana_ : (veillez à avoir coupé le serveur de développement)

```
py .\manage.py makemigrations
py .\manage.py migrate
py .\manage.py runserver

```

</details>

















































































