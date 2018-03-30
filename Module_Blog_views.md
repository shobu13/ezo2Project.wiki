Ce module contient les views néscéssaire au traitement des donnée et à l'affichage des templates HTML.

# Dépendences :

* django.shortcuts
  * render : fonction permetttant l'affichage de template HTML.
  * redirect : fonction permettant de rediriger l'utilisateur vers une autre view.
  * get\_object\_or\_404 : fonction permettant de récupérer une instance d'un modèle et de renvoyer une erreur 404 en cas d'échec.
* django.http.Http404 : fonction permettant de renvoyer une ereur 404
* blog.models : 
  * Article : Modèle Article permettant de stocker les différents articles du blog.
  * Categorie : Modèle Categorie permettant de stocker les différentes catégorie d'article du blog.
* blog.forms : 
  * ContactForm : formulaire de contact
  * ArticleForm : formulaire d'entréen de nouvel article.
* shobu.slugGenerator : fonction permettant de créer un slug à partire d'une chaîne de caractère.
* globalVar : Fichier de variable globales contenant divers information du site, comme le nom.
* django.db.models.Q : fonction permettant des filtres plus avancé dans les requète de modèles.

# Views :

sauf indication contraire, toutes les views prennent un paramètre **request**

* **home** : view utilisé pour afficher la page d'acceuil, elle renvoie la liste des 4 derniers articles ainsi que les variables globales de la page.
  * output : 
    * 'articleList':articleList
    * 'global':globals\(\)



