Ce module vise à définir les Modèles modifiable dans la section administrateur ainsi que les champs modifiable de ces derniers. Il permet aussi de définir une présentation générale pour les champs de modification.

# Dépendances :

* django.contrib.admin : objet de django assurant la gestion de l'interface administrateur.
* django.utils.text.Truncator : fonction permettant de tronquer un texte à un certain nombre de caractère
* blog.models.Categorie\|blog.models.Article : importe les modèles Categorie et Article depuis le module models.py

# Class : 

* ArticleAdmin : Cette class hérite de la class admin.ModelAdmin, elle défini les champs modifiable et la présentation de ces derniers dans l'interface d'administration. Elle possède une fonction **apercu\_contenu **permettant d'ajouter une colonne personalisée.



