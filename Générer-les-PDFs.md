S'appuie sur `pdc_gen.sh` (https://github.com/ResponSySS/pdc_gen) pour générer récursivement les fichiers PDF/EPUB/etc. correpondants aux fichiers MD trouvés grâce à `find` et `pandoc`.

Quelques règles pour que cela fonctionne bien:
* éviter les blocks HTML
* pas de caractères Unicode chelous (accents, caractères avec accents, 'ç', etc.)

# Utilisation

Voir `make help`.

# Table des matières

* peut être générée si `toc: true` et `lang: fr` sont précisés dans le header YAML du MD

# Problème des chemins d'accès aux images

*(exemple avec __textes/la-guerre-sociale/misere-du-feminisme.md__)*

Les tags `<img>` des fichiers HTML sont relatifs au répertoire de *index.html*:  
 ```
/textes/la-guerre-sociale/misere-du-feminisme/index.html
/textes/la-guerre-sociale/misere-du-feminisme/img1.jpg
/textes/la-guerre-sociale/misere-du-feminisme/img2.jpg
[...]
```

En revanche, les balises images MD sont relatifs au répertoire du fichier MD:  
```        
textes/la-guerre-sociale/misere-du-feminisme.md
textes/dominique_karamazov/img1.jpg
textes/dominique_karamazov/img2.jpg
[...]
```

Par conséquent, dans `misere-du-feminisme/index.html` :
* `./img1.jpg` renvoit à `/textes/la-guerre-sociale/misere-du-feminisme/img1.jpg`

tandis que dans `misere-du-feminisme.md` :

* `./img1.jpg` renvoit à `/textes/dominique_karamazov/img1.jpg`

Du coup, quand on génère un PDF, `pandoc` cherche les images dans */textes/dominique_karamazov/* tandis que, lorsqu'on génère une page web, *jekyll* cherche les images dans */textes/la-guerre-sociale/misere-du-feminisme/* ; puisque `misere-du-feminisme/` est créé par *jekyll* mais qu'il n'existe pas en dehors de *_site/*, *pandoc* ne trouve pas les images et échoue à créer un PDF complet.

__Solution: faire des liens symboliques entre './misere\_du\_feminisme/\*jpg' et './\*jpg'__ : 
```
cd textes/la-guerre-sociale/
ln -s misere-du-feminisme/* .
```

## De l'utilisation des chemins absolus

Comme l'on se sert des fichiers MD pour générer à la fois la page du site correspondante avec Jekyll et un PDF/EPUB avec `pandoc`, il faut que les chemins d'accès soient valides pour les deux environnement (serveur distant où sera publié le site et système local où seront générés les PDFs/EPUBs), ce qui implique donc de ne pas utiliser des chemins relatifs comme `/textes/la-guerre-sociale/misere-du-feminisme/img1.jpg`, puisque cela reviendrait à dire que `pandoc` doit trouver l'image dans un dossier du système *local* qui s'appelerait `/textes/dominique_karamazov/`.

# Textes qui posent problème

* *textes/la-guerre-sociale/misere-du-feminisme.md* : problème avec les images réglé avec liens symboliques comme décrit dans [*Chemins d'accès aux images*](#problème-des-chemins-daccès-aux-images).
