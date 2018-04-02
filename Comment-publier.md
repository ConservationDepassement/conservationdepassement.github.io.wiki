## Préambule
### Dictature du prolétariat numérique

Nous affirmons ici-même et sans détour que **l'universalisme numérique du logiciel libre constitue le premier grand acte de communisation à l'échelle mondiale**.  
C'est donc tout naturellement que nous vous exhortons de n'utiliser que des systèmes d'exploitation et des logiciels libres. Ni MacOS, ni Windaube (aussi appelé par erreur "Windows") ne sont des options viables et sérieuses.  

**Ubuntu** est un très bon point de départ : <https://ubuntu-fr.org>.

### Outils nécessaires

Le travail direct sur le site s'effectue par l'intermédiaire de **git**. Il n'est pas nécessaire de connaître *git* en profondeur, il faut simplement en connaître les bases.

1) Guide de démarrage très accessible : <https://rogerdudler.github.io/git-guide/><sup>0A</sup>
2) Allez plus loin : <https://git-scm.com/book/en/v2>

---

_0A._ C'est avec ça que votre serviteur (qui écrit ses lignes) a appris *git* sur le tas.

### Terminologie

*Post*
: 	Se dit d'un article publié sous le dossier *_posts/*	

*Texte*
: 	Se dit d'une page publiée sous le dossier *textes/*

# Comment fonctionne le site

<!---
## Arborescence

`$ tree aufhebung.fr/`

```
aufhebung.fr/
├── about.md
├── img
│   ├── ...
│   ├── aufhebung_logo.png
│   ├── bibliotheque
│   │   ├── friedrich_engels
│   │   │   └── ...
│   │   └── ...
│   ├── posts
│   │   ├── 2018-03-26-la-guerre-d-espagne-partie-2
│   │   │   ├── header.jpg
│   │   │   └── thumbnail.jpg
│   │   └── ...
│   └── ...
├── _includes
│   ├── footer.html
│   ├── head.html
│   └── ...
├── index.html
├── _layouts
│   ├── page.html
│   └── post.html
├── _posts
│   ├── 2017-07-10-de-l-alienation-des-communautes-primitives.md
│   └── ...
├── _site
│   ├── 2017-07-de-l-alienation-des-communautes-primitives
│   ├── ...
│   ├── about
│   │   └── index.html
│   └── ...
└── textes
    ├── index.html
    ├── friedrich-engels
    │   ├── le-rôle-du-travail-dans-la-transformation-du-singe-en-homme.epub
    │   ├── le-rôle-du-travail-dans-la-transformation-du-singe-en-homme.md
    │   └── le-rôle-du-travail-dans-la-transformation-du-singe-en-homme.pdf
    └── ...

161 directories, 383 files
```

--->

Notre site utilise **jekyll**<sup>1A</sup>, un programme permettant de générer des pages web HTML (*.html*) à partir de simples fichiers texte formatés en Markdown (*.md*).  
Le site est construit par *jekyll* dans le dossier **_site/**, qui contient donc effectivement tout ce que l'on voit lorsqu'on se rend à l'adresse <https://aufhebung.fr>.  
Pour ce faire, *jekyll* utilise notamment les templates du dossier **_layouts/** et les bouts de page du dossier **_includes/**.

## Génération des pages web

Toutes les pages, à l'exception de celles du dossier *_posts/*, sont générés en **index.html** dans un sous-dossier éponyme.    
Les pages du dossier **_posts/** sont générés dans des sous-dossiers à la racine du site.  

La page d'accueil indexe automatiquement tous les fichiers du dossier *_posts/*.

### Exemples 
* `about.md` → `_site/about/index.html` (accessible via <https://aufhebung.fr/about/>).  
* `_posts/2017-07-11-le-fetichisme-de-la-marchandise.md` → `_site/2017-07-11-le-fetichisme-de-la-marchandise/index.html` (accessible via <https://aufhebung.fr/2017-07-le-fetichisme-de-la-marchandise/>).

## Faire sa propre page

### Publier un article

Pour publier un article, il suffit donc de mettre votre fichier Markdown dans le dossier *_posts/*, nommé selon le format suivant : `_post/{année}-{mois}-{jour}-{titre-de-l-article}.md`.  
Exemple : `_posts/2017-09-17-livre-audio-la-guerre-civile-en-france-chapitre-1.md`.

### Publier un texte

Pour publier un texte, il suffit donc de mettre votre fichier Markdown dans le dossier **. 

### Chemins d'accès aux images

Voir [*Générer les PDFs*](./Générer-les-PDFs#Problème-des-chemins-daccès-aux-images).

---

*1A.* <https://jekyllrb.com/>
