Ce module contient les views néscéssaire au traitement des donnée et à l'affichage des templates HTML.

# Dépendences :

* django.shortcuts
  * render : fonction permetttant l'affichage de template HTML.
  * redirect : fonction permettant de rediriger l'utilisateur vers une autre view.
  * get\_object\_or\_404 : fonction permettant de récupérer une instance d'un modèle et de renvoyer une erreur 404 enc as d'échec.
* django.http
  * HttpResponse : fonction pour renvoyer une réponse HTML à une requète
  * Http404 : fonction permettant de renvoyer une ereur 404



