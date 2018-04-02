## Préambule
### Dictature du prolétariat numérique

Nous affirmons ici-même et sans détour que **l'universalisme numérique du logiciel libre constitue le premier grand acte de communisation à l'échelle mondiale**.  
C'est donc tout naturellement que nous vous exhortons de n'utiliser que des systèmes d'exploitation et des logiciels libres. Ni MacOS, ni Windaube (aussi appelé par erreur "Windows") ne sont des options viables et sérieuses.

### Outils

Le travail direct sur le site s'effectue par l'intermédiaire de **git**. Il n'est pas nécessaire de connaître *git* en profondeur, il faut simplement en connaître les bases.

1) Guide de démarrage très accessible : <https://rogerdudler.github.io/git-guide/><sup>1</sup>
2) Allez plus loin : <https://git-scm.com/book/en/v2>

---

_1._ C'est avec ça que votre serviteur (qui écrit ses lignes) a appris *git* sur le tas.

### Terminologie

*Post*
: 	Se dit d'un article publié sous le dossier *_posts/*	

*Texte*
: 	Se dit d'une page publiée sous le dossier *textes/*

# Comment fonctionne le site

## Arborescence

`$ tree aufhebung.fr/`

```
aufhebung.fr/
├── about.md
├── build_aux
│   └── ...
├── _config.yml
├── contribuer.md
├── css
│   └── ...
├── drive
│   └── ...
├── img
│   ├── ...
│   ├── aufhebung_logo.png
│   ├── bibliotheque
│   │   ├── dominique_karamazov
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
│   ├── navbar-about.html
│   └── ...
├── index.html
├── _layouts
│   ├── page.html
│   └── post.html
├── Makefile
├── _plugins
│   └── ...
├── _posts
│   ├── 2017-07-10-de-l-alienation-des-communautes-primitives.md
│   ├── ...
│   └── 2018-03-29-a-propos-du-collectif-aufhebung.md
├── README.md
├── _site
│   ├── 2017-07-de-l-alienation-des-communautes-primitives
│   ├── ...
│   ├── about
│   │   └── index.html
│   ├── contribuer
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

