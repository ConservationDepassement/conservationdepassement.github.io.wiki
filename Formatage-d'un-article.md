La meilleure technique pour ne rien oublier est de partir de la copie d'un fichier déjà existant.

## Article classique

(exemple avec [**_posts/2017-10-09-l-heure-la-plus-sombre-87.md**](https://raw.githubusercontent.com/ResponSySS/responsyss.github.io/master/_posts/2017-10-09-l-heure-la-plus-sombre-87.md))

```
---
title: "L'Heure la Plus Sombre n° 87 – Émission du 9 octobre 2017"
subtitle: "Vincent Lapierre reçoit Francis Cousin afin d’analyser le film Le Jeune Karl Marx réalisé par Raoul Peck."
author: ERFM
year: 2017
month: 10
day: 06
layout: post
nav: blog
content_type: video
thumbnail: /img/posts/2017-10-09-l-heure-la-plus-sombre-87/thumbnail.jpg
---

[contenu de l'article]
```

Doit être nommé selon le format suivant : `_posts/{année}-{mois}-{jour}-{titre-de-l-article}.md`  
Exemple :`_posts/2017-09-17-livre-audio-la-guerre-civile-en-france-chapitre-1.md`.

### Type d'article

Il y a 4 types d'article, caractérisé par la variable `content_type` :
* `book` : texte de la bibliothèque ;
* `event` : annonce d'une conférence, d'une rencontre, etc...
* `video` : publication d'une vidéo ;
* `article` : article classique.

### Extraits d'une œuvre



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
`internal_custom_url` renvoie à la page du texte ; ici, ça renvoie à <https://aufhebung.fr/textes/la-guerre-sociale/misere-du-feminisme/>.
