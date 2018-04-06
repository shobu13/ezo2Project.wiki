Module utilisé par django afin de lance rle serveur de test et effectuer les migrations sur la base de donnée. S'exécute via la **cmd**/**terminal.**

### Commandes principales :

* **python manage.py runserver** _\[XXX.XXX.XXX.XXX:YYYY\]_: lance le serveur de test à l'adresse ip et au port préciser, si rien de préciser, lance par défaut en _localhost:8000 _
* **python manage.py makemigrations** : génère les fichiers de migrations si il y a des migrations non générée.
* **python manage.py migrate** : effectue les migrations vers la abse de donnée si il y en a à faire.



