# Dépendances :

* django.db.models : objet servant de base aux autres modèles.
* django.utils.timezone : class contenant diverse méthode lié à la gestion du temps.

# Class :

* ##### Article : Ce modèle permet le stockage des articles du blog, il se compose de différent champs :

  * titre : permet de stocker le titre de chaque article, d'une longueure de 100 caractère maximum.
    * type : CharField
    * max\_length : 100
  * sousTitre : permet de stocker un sous titre pour chaque article, d'une longueur de 200 caractère maximum, il ne peut être null, peut ne pas être rempli par l'utilisateur et à une string vide comme valeur par défaut.
    * type : CharField
    * max\_length : 200
    * null=False
    * blank=True
    * default=""
  * slug : permet de stocker le slug propre à chaque article, le slug est le nom de l'article sans les espaces et la ponctuation.
    * type : SlugField
    * max\_length : 100
  * auteur : permet de contenir le nom de l'auteur de l'article, taille maximal de 42 caractères.
    * type : CharField
    * max\_length : 42
  * contenu : stock le contenu de chaque article, ne possède pas de taille maximal.
    * type : TextField
  * date : stock la date de création de l"article, peut ne pas être remplie car remplie automatiquement avec la date de création de l'objet. Contient aussi l'heure.

    * type : DateTimeField

    * default : timezone.now

    * verbose\_name : _date de parution_

  * header : stock l'url de l'header de chaque article, si aucun header n'est précisé, celui par défaut sera une image indiquant les dimention du header.

    * Type : ImageField

    * upload\_to : _upload/_

    * null : False

    * blank : True

    * default : _750x300.png_

  * categorie : clé étrangère en référence au modèle Categorie, référence la catégorie de chaque article.

    * Type : ForeignKey

    * en référence à : Categorie

    * on\_delete : models.PROTECT

  * class Meta : sous classe du modèle, définis diverse information sur son comportement général.

    * return : self.titre
* ##### Categorie : ce modèle permet le stockage des différente catégorie d'article sur le blog.

  * nom : défini le nom de la catégorie, longueur max de 30 caractères

    * type : CharField

    * max\_length : 30

  * class Meta : sous classe du modèle, définis diverse informations sur son comportment général.

    * return : self.nom



