S'appuie sur `pdc_gen.sh` (https://github.com/ResponSySS/pdc_gen) pour générer récursivement les fichiers PDF/EPUB/etc. correpondants aux fichiers MD trouvés grâce à `pandoc`.

Quelques règles pour que cela fonctionne bien:
* éviter les blocks HTML
* pas de caractères Unicode chelous (accents bizarres, etc.)

# Utilisation

Utilisation : voir `./make_pdf.sh --help`.

# Table des matières

* peut être générée si `toc: true` et `lang: fr` sont précisés dans le header YAML du MD

# Chemins d'accès aux images

*(exemple avec _textes/dominique_karamazov/misere_du_feminisme.md_)*

Les tags `<img>` des fichiers HTML sont relatifs au répertoire de *index.html*:  
 ```
/textes/dominique_karamazov/misere_du_feminisme/index.html
/textes/dominique_karamazov/misere_du_feminisme/img1.jpg
/textes/dominique_karamazov/misere_du_feminisme/img2.jpg
[etc.]
```
tandis que les balises images MD sont relatifs au répertoire du fichier MD:  
```        
textes/dominique_karamazov/misere_du_feminisme.md
textes/dominique_karamazov/img1.jpg
textes/dominique_karamazov/img2.jpg
[etc.]
```
Du coup, quand on génère un PDF, `pandoc` cherche les images dans *textes/dominique_karamazov/misere_du_feminisme/* ; puisque ce dossier est généré par `jekyll` pour le site mais qu'il n'existe pas en dehors de *_site/*, `pandoc` ne trouve pas les images et échoue à créer un PDF complet.  
__Solution: faire des liens symboliques entre './misere\_du\_feminisme/\*jpg' et './\*jpg'__

# Textes qui posent problème

* *textes/ojtr/le_militantisme_stade_supreme_de_l_alienation.md* : problème de caractère Unicode
* *textes/dominique_karamazov/misere_du_feminisme.md* : problème avec les images réglé avec liens symboliques comme décrit dans *Chemins d'accès aux images*
