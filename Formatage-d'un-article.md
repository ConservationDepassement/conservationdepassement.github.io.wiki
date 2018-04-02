La meilleure technique pour ne rien oublier est de partir de la copie d'un fichier déjà existant.

## Article classique

```

```

### Nom du fichier

Doit être nommé selon le format suivant :  
```
_posts/{année}-{mois}-{jour}-{titre-de-l-article}.md
```

Exemple :
```
_posts/2017-09-17-livre-audio-la-guerre-civile-en-france-chapitre-1.md
```
### Type d'article

Il y a 4 types d'article, caractérisé par la variable `content_type` :
* `book` : texte de la bibliothèque ;
* `event` : annonce d'une conférence, d'une rencontre, etc...
* `video` : publication d'une vidéo ;
* `article` : article classique.

## Article renvoyant à un texte

(exemple avec [**_posts/2017-12-03-misere-du-feminisme.md**](https://raw.githubusercontent.com/ResponSySS/responsyss.github.io/master/_posts/2017-12-03-misere-du-feminisme.md))

```
---
title: "Misère du Féminisme"
subtitle: "publié dans <i>La Guerre Sociale</i> n° 2, 1978"
author: "Dominique Karamazov"
year: 2017
month: 12
day: 03
content_type: book
thumbnail: /img/posts/2017-12-03-misere-du-feminisme/thumbnail.jpg
internal_custom_url: /textes/la-guerre-sociale/misere-du-feminisme/
---
```

L'article doit être de type `book` : `content_type: book`.  
`internal_custom_url` renvoie à la page du texte ; ici, ça renvoie à <https://aufhebung.fr/textes/la-guerre-sociale/misere-du-feminisme/>
