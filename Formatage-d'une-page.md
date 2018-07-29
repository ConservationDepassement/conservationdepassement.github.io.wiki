La meilleure technique pour ne rien oublier est de partir de la copie d'un fichier déjà existant.

## Variables du header

Chaque page comporte un header qui instruit *jekyll* afin de générer la page selon les bons paramètres.

* `subtitle` : **sous-titre** de la page et **description de page d'accueil**
* `layout` : définit le type de page web ; **toujours `post` pour les articles et les textes**
* `nav` : définit la position dans la **bar de navigation** ; **toujours `blog` pour les articles, toujours `textes` pour les textes**
* `content_type` : **type** d'article :
	* `book` : texte de la bibliothèque
	* `event` : annonce d'une conférence, d'une rencontre, etc...
	* `video` : publication d'une vidéo
	* `article` : article classique
* `thumbnail` : lien vers l'**image-vignette qui s'affiche en page d'accueil** ; doit faire (idéalement) environ 200×258px
* `image` : lien vers l'**image d'en-tête** de l'article
* `internal_custom_url` : **lien de redirection** vers une autre page ; le post renvoie alors à cette page lorsqu'on clique dessus en page d'accueil

## Article

* Doit être nommé selon le format suivant :  
`_posts/{année}-{mois}-{jour}-{titre-de-l-article}.md`  
Exemple :`_posts/2017-09-17-livre-audio-la-guerre-civile-en-france-chapitre-1.md`.

### Article classique

Voir par exemple **[_posts/2017-10-09-l-heure-la-plus-sombre-87.md](https://raw.githubusercontent.com/ConservationDepassement/conservationdepassement.github.io/master/_posts/2017-10-09-l-heure-la-plus-sombre-87.md)**.

* Variables obligatoires :
	* `title`, `subtitle`, `author`, `content_type`
	* `thumbnail: {lien-vers-l-image-vignette}` (toujours dans le dossier `img/posts/{année}-{mois}-{jour}-{titre-de-l-article}/` correspondant)
	* `layout: post`
	* `nav: blog`

#### Extraits d'une œuvre

Voir par exemple **[_posts/2018-01-11-la-guerre-d-espagne-partie-1.md](https://raw.githubusercontent.com/ConservationDepassement/conservationdepassement.github.io/master/_posts/2018-01-11-la-guerre-d-espagne-partie-1.md)**.

* Dans le cas d'un extrait, le post est formaté comme suit :   
`title:    "{Nom de la Série ou du Chapitre} (partie X)"`    
`subtitle: "Extraits du chapitre X de <i>{Titre de l'Œuvre}</i>."`  
Toujours mettre la référence bibliographique en bas du post :  
`{Prénom Nom}, *{Titre de l'Œuvre}* [(date d'origine)], {édition}, {date}.    
Extraits du chap. X, "{Nom du Chapitre}", {pages citées}.`  

### Post renvoyant à un texte

Voir par exemple **[_posts/2017-12-03-misere-du-feminisme.md](https://raw.githubusercontent.com/ConservationDepassement/conservationdepassement.github.io/master/_posts/2017-12-03-misere-du-feminisme.md)**.

* Variables obligatoires :
	* `title`, `subtitle`
	* `content_type: book`
	* `thumbnail: {lien-vers-l-image-vignette}` (toujours dans le dossier `img/posts/{année}-{mois}-{jour}-{titre-de-l-article}/` correspondant)
	* `internal_custom_url: {lien-vers-la-page-du-texte}` (dans l'exemple, ça renvoie vers <https://aufhebung.fr/textes/la-guerre-sociale/misere-du-feminisme/>)

## Texte

Voir par exemple **[textes/internationale-situationniste/de-la-misère-en-milieu-étudiant.md](https://raw.githubusercontent.com/ConservationDepassement/conservationdepassement.github.io/master/textes/internationale-situationniste/de-la-misère-en-milieu-étudiant.md)**.

* Doit être nommé selon le format suivant :  
`textes/{groupe-ou-auteur}/{titre-du-texte}.md`  
* Variables obligatoires :
	* `title`, `author`, `year`
	* `layout: post`
	* `nav: textes`
* Il faut **mettre à jour manuellement l'index de la bibliothèque** (`textes/index.html`) pour que votre texte apparaisse sur la page <https://aufhebung.fr/textes/> (n'hésitez pas à demander aux admins si vous avez peur de faire une bétise).

