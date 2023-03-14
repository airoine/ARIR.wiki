
Pré-requis : serveur web, mariadb, php > 7.3

Récupérez les sources de l’application sur Git, copiez-les dans votre espace web.

Modifiez les droits sur les fichiers de l’application 

` chown -R www-data:www-data arir`

 `chmod -R 770 arir).`


L’application a besoin d’écrire dans le répertoire arir/require/conf

Connectez-vous ensuite sur l’url du répertoire : localhost/arir. Vous aurez cette vision :

