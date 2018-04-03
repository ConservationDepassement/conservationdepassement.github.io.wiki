* À chaque publication d'un texte, il est nécessaire de publier un post y faisant référence.
    * L'image miniature en page pour la page d'accueil (`thumbnail`) d'un post doit faire environ 200x258px
* À chaque publication, il est nécessaire de rajouter le lien *manuellement* dans `textes/index.html` (index de la bibliothèque)
* Le texte doit suivre les conventions typographiques : voir [section "Conventions typographiques"](./Conventions-typographiques).
    * Dans le cas d'un extrait, le post est formaté comme suit :   
`title:    "{Nom de la Série ou du Chapitre} (partie X)"`    
`subtitle: "Extraits du chapitre X de <i>{Titre de l'Œuvre}</i>."`.  
Toujours mettre la référence bibliographique en bas du post :  
`{Prénom Nom}, *{Titre de l'Œuvre}* [(date d'origine)], {édition}, {date}.    
Extraits du chap. X, "{Nom du Chapitre}", {pages citées}.`  
Exemple : <http://aufhebung.fr/2018-02-l-entraide-parmi-les-sauvages/>
* Les images dont se sert une page doivent se trouver dans `./{titre-de-la-page}/` par rapport à `{titre-de-la-page}.md`
    * Les raisons à cela sont expliqués dans [*Images dans les pages*](./Images-dans-les-pages)
* Personnaliser l'image associée à la page lorsqu'elle sera partagé (image OpenGraph `og:image`) sur les réseaux sociaux en utilisant la variable `image` ou (si le texte n'a pas d'image) `thumbnail` (qui est donc la même variable que pour l'image-vignette de page d'accueil)
    * La valeur de `thumbnail` et d'`image` doit être un chemin relatif depuis la racine du site (comme `/img/texte-cool/lol.jpg`)
* Mangez du **fromage**

