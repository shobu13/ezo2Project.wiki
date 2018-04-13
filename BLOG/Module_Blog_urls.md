Ce module sert au routage des url vers les vues relative au blog.

# Dépendences :

* django.contrib.admin : module gérant l'interface d'administration.
* django.urls.path : fonction permettant de définir les routages d'url.
* blog.views : module contenant les views relatif au blog.

# URL Patterns

* **/blog** : renvoie vers la view affichant la page d'acceuil de l'application blog.
  * view : **home**
  * name : _blog_
* **blog/article/&lt;int:id&gt;-&lt;slug:slug&gt;**: renvoie vers la view affichant un article en particulier, prend en paramètre l'**id** de l'article et son **slug**.
  * paramètres : 
    * id : entier, identifie chaque article par un numéro unique autoincrémentiel
    * slug : titre de l'article avec ponctuation remplaçée par des tiret.
  * view : **lire**
  * name : _lire_
* **blog/articleliste** : renvoie vers la view affichant la liste des articles par ordre de parution, initialise les mot  clé et la catégorie à _null_ et la page à 0.
  * view : articleListe
  * name : _articleListe_
* **blog/articleliste/&lt;int:page&gt;/&lt;str:keywords&gt;/&lt;str:selectedCat&gt;** : renvoie vers la view affichant la liste des articles par ordre de parution, en précissant la page à laquelle l'on accède ainsi que les mot utilisé pour le filtrage ainsi que la catégorie.
  * paramètres :
    * page : entier, indique l'index que l'on souhaire obtenir dans la liste d'article. La liste est composé d'une ou plusieur sous liste contenant chaqu'une jusqu'à 4 article, chaque sous liste représentant une page de 4 articles \(ou moins\).
    * keywords : mot ou phrase utilisé pour filtrer les articles. Par défaut égal à _null_.
    * selectedCat : catégorie utilisée pour filtrer les articles, par défaut égal à _null_.
  * view : articleListe
  * name : articleListe
* **blog/a\_propos** : renvoie vers la view affichant la page 'a propos', informant sur le site et ses utilisateurs.
  * view : a\_propos
  * name : _a\_propos_



