## Préambule
### Dictature du prolétariat numérique

Nous affirmons ici-même et sans détour que **l'universalisme numérique du logiciel libre constitue le premier grand acte de communisation à l'échelle mondiale**.  
C'est donc tout naturellement que nous vous exhortons de n'utiliser que des systèmes d'exploitation et des logiciels libres. Ni MacOS, ni Windaube (aussi appelé par erreur "Windows") ne sont des options viables et sérieuses.  

* **Ubuntu** est un très bon point de départ : <https://ubuntu-fr.org>.
* **Fedora** est une bonne alternative, plus "libre", à Ubuntu : <https://www.fedora-fr.org/>.
* **Antergos**, distribution légère, rapide et accessible : <https://antergos.com>.

<p align="center">
<strong>Le premier acte de cohérence est l'abandon des logiciels propriétaires.<br/>
À bas Windows !<br/> 
À bas MacOS !<br/> 
Vive la communauté humaine open-source !</strong>
</p>

### Outils nécessaires

Le travail direct sur le site s'effectue par l'intermédiaire de **git** et de la plateforme **GitHub**. Il n'est pas nécessaire de connaître *git* en profondeur, il faut simplement en connaître les bases.

1) Guide de démarrage très accessible : <https://rogerdudler.github.io/git-guide/><sup> 1</sup>
2) Allez plus loin : <https://git-scm.com/book/en/v2>

---

_1._ C'est avec ça que votre serviteur (qui écrit ses lignes) a appris *git* sur le tas.

### Terminologie

*Article*
: 	Se dit d'une page publiée sous le dossier **_posts/**

*Texte*
: 	Se dit d'une page publiée sous le dossier **textes/**

*Post*
: 	Se dit à la fois d'un article et d'un texte.

# Comment fonctionne le site

Notre site utilise **jekyll**<sup> 2</sup>, un programme permettant de générer des pages web HTML (*.html*) à partir de simples fichiers texte formatés en Markdown (*.md*).  
Le site est construit par *jekyll* dans le dossier **_site/**, qui contient donc effectivement tout ce que l'on voit lorsqu'on se rend à l'adresse <https://aufhebung.fr>.  
Pour ce faire, *jekyll* utilise notamment les templates du dossier **_layouts/** et les bouts de page du dossier **_includes/**.

Lorsque les fichiers sont uploadés (commande `$ git push`) dans le répertoire GitHub, GitHub se charge de lancer *jekyll* sur ses serveurs pour générer le site ; il n'y a donc pas besoin d'installer *jekyll* pour créé sa propre page (et tant mieux).

---

*2.* <https://jekyllrb.com/>

## Génération des pages web

Toutes les pages, à l'exception de celles du dossier *_posts/*, sont générés en **index.html** dans un sous-dossier éponyme.    
Les pages du dossier **_posts/** sont générés dans des sous-dossiers à la racine du site.  

La page d'accueil indexe automatiquement tous les fichiers du dossier *_posts/*.

### Exemples 

* `about.md` → `_site/about/index.html` (accessible via <https://aufhebung.fr/about/>).  
* `_posts/2017-07-11-le-fetichisme-de-la-marchandise.md` → `_site/2017-07-11-le-fetichisme-de-la-marchandise/index.html` (accessible via <https://aufhebung.fr/2017-07-le-fetichisme-de-la-marchandise/>).

# Faire sa propre page

**NOTE** : un des administrateurs principaux est un gros maniaque, mais ne vous inquiétez pas, c'est pour le bien de tous !

**Direction [Formatage d'une page](./Formatage-d'une-page)** !

## Annoncer une nouvelle publication en page d'accueil

Pour qu'un lien vers votre texte apparaisse en page d'accueil, il faut publier un post correspondant. Voir ["Post renvoyant à un texte" dans *Formatage d'une page*](./Formatage-d'une-page#post-renvoyant-à-un-texte).

## Inclure des images

Les images associés à un article doivent être dans le dossier :  
`img/posts/{année}-{mois}-{jour}-{titre-de-l-article}/`  
Exemple : `img/posts/2018-01-11-la-guerre-d-espagne-partie-1/header.jpg` pour l'article `_posts/2018-01-11-la-guerre-d-espagne-partie-1.md`.

Les images associés à un texte doivent être dans le dossier :  
`textes/{groupe-ou-auteur}/`  
Exemple : `textes/la-guerre-sociale/godzilla.jpg` pour le texte `textes/la-guerre-sociale/le-retour-d-un-iguanodon.md`.

L'hébergement local avec *jekyll* créé cependant quelques problèmes. Pour plus de détails, voir ["Problème des chemins d'accès aux images" dans *Images dans les pages*](./Images-dans-les-pages#problème-des-chemins-daccès-aux-images).

# Avant de publier

* Faire un tour vers le [pense-bête](./Pense-bête-:-nouvelle-publication) !
* Dans le doute, toujours copier jusque dans les moindres détails ce qui existe déjà.

# Utiliser GitHub/*git*

Voici comment nous soummettre votre travail via GitHub et *git*.

## La première fois 

1) Créer un fork du respository du site (<https://github.com/ConservationDepassement/conservationdepassement.github.io>) via l'interface GitHub
2) Cloner le repository de votre fork sur votre ordinateur local : `git clone https://github.com/ConservationDepassement/conservationdepassement.github.io`
3) Renseigner les adresses du repository source (`upstream`) et de votre fork (`origin`) :
	* `git remote add upstream https://github.com/ConservationDepassement/conservationdepassement.github.io`
	* `git remote add origin   https://github.com/MON_GITHUB/responsyss.github.io`
4) Ajouter et faire un commit de vos changements : `git add *` et `git commit -m "{Description de votre travai}"`
5) Uploader le changement sur votre repository : `git push origin master`
6) Nous soumettre vos changements en créant une pull request via GitHub
	1) Aller sur la page de votre repository (<https://github.com/ConservationDepassement/conservationdepassement.github.io>)
	2) Appuyer sur "New pull request"

## Les fois d'après

<!--- TODO: plutôt 'git pull -rebase' que fetch upstream non? --->

1) Mettre à jour votre repository pour qu'il inclut les dernières modifications faites : `git fetch upstream`
2) Fusionner ces changements avec les vôtres : `git merge upstream/master`

## Aide GitHub

N'hésitez pas à parcourir l'aide de GitHub, qui est bien faite.  
Quelques pages utiles :
* Mettre à jour le repo : <https://help.github.com/articles/syncing-a-fork/>
* Uploader (`push`) vos changements : <https://help.github.com/articles/pushing-to-a-remote/>
