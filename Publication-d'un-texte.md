* À chaque publication, il est nécessaire de publier un post y faisant référence.
    * L'image miniature d'un post doit faire environ 200x258px
* À chaque publication, il est nécessaire de rajouter le lien *manuellement* dans *textes/index.html*
* Les images dont se sert un texte doivent se trouver dans *./{NOM_DU_TEXTE}/* par rapport à *{NOM_DU_TEXTE}.md*
    * en effet, `jekyll` créé l'*index.html* dans le dossier *{NOM_DU_TEXTE}/*
    * exemple pour *textes/nom_prénom/ce_texte/*
        * `$ ls textes/nom_prénom/` => `ce_texte.md   ce_texte/`
        * `$ ls textes/nom_prénom/ce_texte/` => `img1.jpg   img2.jpg`
        * la page HTML générée sera */textes/nom_prénom/ce_texte/index.html* (http://aufhebung.fr/textes/nom_prénom/ce_texte/)
* Générer les PDF et EPUB du texte avec `./make_pdf.sh textes/{NOM_PRÉNOM}/` (voir `./make_pdf.sh --help`)
    * pour résoudre les éventuelles difficultés relatives aux chemins d'accès des images, voir: [make_pdf.sh](make_pdf.sh#chemins-daccès-aux-images)
* Mangez du fromage

