## Préambule
### Dictature du prolétariat numérique

Nous affirmons ici-même et sans détour que **l'universalisme numérique du logiciel libre constitue le premier grand acte de communisation à l'échelle mondiale**.  
C'est donc tout naturellement que nous vous exhortons de n'utiliser que des systèmes d'exploitation et des logiciels libres. Ni MacOS, ni Windaube (aussi appelé par erreur "Windows") ne sont des options viables et sérieuses.  

**Ubuntu** est un très bon point de départ : <https://ubuntu-fr.org>.

### Outils nécessaires

Le travail direct sur le site s'effectue par l'intermédiaire de **git** et de la plateforme **GitHub**. Il n'est pas nécessaire de connaître *git* en profondeur, il faut simplement en connaître les bases.

1) Guide de démarrage très accessible : <https://rogerdudler.github.io/git-guide/><sup>1</sup>
2) Allez plus loin : <https://git-scm.com/book/en/v2>

---

_1._ C'est avec ça que votre serviteur (qui écrit ses lignes) a appris *git* sur le tas.

### Terminologie

*Article*
: 	Se dit d'une page publiée sous le dossier `_posts/`	

*Texte*
: 	Se dit d'une page publiée sous le dossier `textes/`

*Post*
: 	Se dit à la fois d'un article et d'un texte.

# Comment fonctionne le site

Notre site utilise **jekyll**<sup>2</sup>, un programme permettant de générer des pages web HTML (*.html*) à partir de simples fichiers texte formatés en Markdown (*.md*).  
Le site est construit par *jekyll* dans le dossier **_site/**, qui contient donc effectivement tout ce que l'on voit lorsqu'on se rend à l'adresse <https://aufhebung.fr>.  
Pour ce faire, *jekyll* utilise notamment les templates du dossier **_layouts/** et les bouts de page du dossier **_includes/**.

Lorsque les fichiers sont uploadés (`git push`) dans le répertoire *GitHub*, GitHub se charge de lancer *jekyll* pour générer le site ; il n'y a donc pas besoin d'installer *jekyll* pour créé sa propre page (et tant mieux).

---

*2.* <https://jekyllrb.com/>

## Génération des pages web

Toutes les pages, à l'exception de celles du dossier *_posts/*, sont générés en **index.html** dans un sous-dossier éponyme.    
Les pages du dossier **_posts/** sont générés dans des sous-dossiers à la racine du site.  

La page d'accueil indexe automatiquement tous les fichiers du dossier *_posts/*.

### Exemples 
* `about.md` → `_site/about/index.html` (accessible via <https://aufhebung.fr/about/>).  
* `_posts/2017-07-11-le-fetichisme-de-la-marchandise.md` → `_site/2017-07-11-le-fetichisme-de-la-marchandise/index.html` (accessible via <https://aufhebung.fr/2017-07-le-fetichisme-de-la-marchandise/>).

## Faire sa propre page

**NOTE** : un des administrateurs principaux est un gros maniaque, mais ne vous inquiétez pas, c'est pour le bien de tous !

### Publier un article

Pour publier un article, il suffit donc de mettre votre fichier Markdown dans le dossier *_posts/*.

Voir : [Formatage d'un article](./Formatage-d'un-article).

### Publier un texte

Pour publier un texte, il suffit de mettre votre fichier Markdown dans le dossier *textes/*, nommé selon le format suivant : `textes/{prénom-nom}/{titre-de-l-article}.md`.  
Exemple : `textes/guy-debord/notes-sur-la-question-des-immigrés.md`.  

**NOTE** : il faut mettre à jour manuellement l'index de la bibliothèque (`textes/index.html`) pour que votre texte apparaisse sur la page <https://aufhebung.fr/textes/>.

### Annoncer la publication d'un texte dans un article

Pour qu'un lien vers votre texte apparaisse en page d'accueil, il faut donc publier un post correspondant.

### Chemins d'accès aux images

Voir ["Problème des chemins d'accès aux images" dans *Générer les PDFs*](./Générer-les-PDFs#Problème-des-chemins-daccès-aux-images).

