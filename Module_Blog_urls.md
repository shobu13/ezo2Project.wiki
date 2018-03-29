Ce module sert au routage des url vers les vues relative au blog.

# Dépendences :

* django.contrib.admin : module gérant l'interface d'administration.
* django.urls.path : fonction permettant de définir les routages d'url.
* blog.views : module contenant les views relatif au blog.

# URL Patterns

* /_blog_ : renvoie vers la view affichant la page d'acceuil de l'application blog.
  * view : **home**
  * name : _blog_
* blog/article/&lt;int:id&gt;-&lt;slug:slug&gt; : renvoie vers la view affichant un article en particulier, prend en paramètre l'**id** de l'article et son **slug**.
  * paramètres : 
    * id : entier, identifie chaque article par un numéro unique autoincrémentiel
    * slug : titre de l'article avec ponctuation remplaçée par des tiret.
  * view : **lire**
  * name : _lire_



