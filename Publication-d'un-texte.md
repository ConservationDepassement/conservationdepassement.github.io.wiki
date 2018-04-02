* À chaque publication d'un texte, il est nécessaire de publier un post y faisant référence.
    * L'image miniature en page pour la page d'accueil (`thumbnail`) d'un post doit faire environ 200x258px
* À chaque publication, il est nécessaire de rajouter le lien *manuellement* dans *textes/index.html* (index de la bibliothèque)
* Le texte doit suivre les conventions typographiques : voir [section "Conventions typographiques"](./Conventions-typographiques).
    * Dans le cas d'un extrait, le post est formatté comme suit :   
`title:    "{Nom de la Série ou du Chapitre} (partie X)"`    
`subtitle: "Extraits du chapitre X de <i>{Titre de l'Œuvre}</i>."`.  
Toujours mettre la référence bibliographique en bas du post :  
```{Prénom Nom}, *{Titre de l'Œuvre}* [(date d'origine)], {édition}, {date}.    
Extraits du chap. X, "{Nom du Chapitre}", {pages citées}.
```  
Exemple : <http://aufhebung.fr/2018-02-l-entraide-parmi-les-sauvages/>
* Les images dont se sert un texte doivent se trouver dans *./{NOM_DU_TEXTE}/* par rapport à *{NOM_DU_TEXTE}.md*
    * en effet, `jekyll` créé l'*index.html* dans le dossier *{NOM_DU_TEXTE}/*
    * exemple pour *textes/nom_prénom/ce_texte/*
        * `$ ls textes/nom_prénom/` => `ce_texte.md   ce_texte/`
        * `$ ls textes/nom_prénom/ce_texte/` => `img1.jpg   img2.jpg`
        * la page HTML générée sera */textes/nom_prénom/ce_texte/index.html* (http://aufhebung.fr/textes/nom_prénom/ce_texte/)
* Générer les PDF et EPUB du texte en faisant `make ROOT=textes/{NOM_PRÉNOM}/` dans le dossier racine du site (là où il y a la *Makefile*) (voir `make help`)
    * pour résoudre les éventuelles difficultés relatives aux chemins d'accès des images, voir [section "Chemins d'accès..." dans *Générer les PDFs*](./Générer-les-PDFs#problème-des-chemins-daccès-aux-images)
* Personnaliser l'image associée à la page lorsqu'elle sera partagé (image OpenGraph `og:image`) sur les réseaux sociaux en utilisant la variable `image` ou (si le texte n'a pas d'image) `thumbnail` (qui est donc la même variable que pour l'image miniature en page d'accueil)
    * La valeur de `thumbnail` et d'`image` doit être un chemin relatif depuis la racine du site (comme */img/texte_cool/lol.jpg*)
* Mangez du **fromage**

