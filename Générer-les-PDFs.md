S'appuie sur `pdc-gen.sh` (https://github.com/ResponSySS/pdc-gen) pour générer récursivement les fichiers PDF/EPUB/etc. correpondants aux fichiers MD trouvés grâce à `find` et `pandoc`.

Quelques règles pour que cela fonctionne bien:
* éviter les blocks HTML
* pas de caractères Unicode chelous (accents, caractères avec accents, 'ç', etc.)

# Utilisation

Voir `$ make help`.

# Table des matières

Peut être générée si `toc: true` et `lang: fr` sont précisés dans le header YAML.

# Problème des chemins d'accès aux images

*(exemple avec __textes/la-guerre-sociale/misere-du-feminisme.md__)*

Lorsque les pages sont hébergés sur le serveur local de *jekyll* (`$ bundle exec jekyll serve`), **les liens vers les images restent les mêmes** que dans la page MD d'origine, **alors que le page (*MD* devenue *HTML*) est déplacé dans un sous-dossier** par rapport aux images.

(1) `textes/la-guerre-sociale/misere-du-feminisme.md` → (2) `_site/textes/la-guerre-sociale/misere-du-feminisme/index.html`

Par conséquent, dans une configuration comme celle-ci :
`$ ls textes/la-guerre-sociale/`
```        
textes/la-guerre-sociale/misere-du-feminisme.md
textes/la-guerre-sociale/img1.jpg
textes/la-guerre-sociale/img2.jpg
[...]
```

Dans `_site/.../misere-du-feminisme/index.html` :
* `./img1.jpg` renvoie à `_site/.../misere-du-feminisme/img1.jpg`

tandis que dans `misere-du-feminisme.md` :
* `./img1.jpg` renvoie à `textes/la-guerre-sociale/img1.jpg`

Les tags `<img>` des fichiers HTML sont relatifs au répertoire de *index.html* :  
 ```
textes/la-guerre-sociale/misere-du-feminisme/index.html
textes/la-guerre-sociale/misere-du-feminisme/img1.jpg
textes/la-guerre-sociale/misere-du-feminisme/img2.jpg
[...]
```

En revanche, les balises images MD sont relatifs au répertoire du fichier MD :  
```        
textes/la-guerre-sociale/misere-du-feminisme.md
textes/la-guerre-sociale/img1.jpg
textes/la-guerre-sociale/img2.jpg
[...]
```

Par conséquent, dans `misere-du-feminisme/index.html` :
* `./img1.jpg` renvoie à `/textes/la-guerre-sociale/misere-du-feminisme/img1.jpg`


Lorsqu'on génère un PDF, *pandoc* cherche les images dans `/textes/la-guerre-sociale/` ; tandis que, lorsqu'on génère une page web, *jekyll* cherche les images dans `/textes/la-guerre-sociale/misere-du-feminisme/` ; puisque le dossier `misere-du-feminisme/` est créé par *jekyll* dans `_site/` mais n'existe pas en dehors, *pandoc* ne trouve pas les images et échoue à créer un PDF complet.

__Solution: faire des liens symboliques entre './misere\_du\_feminisme/\*jpg' et './\*jpg'__ : 
```
$ cd textes/la-guerre-sociale/
$ ln -s misere-du-feminisme/* .
```

## De l'utilisation des chemins absolus

Comme on se sert des fichiers MD pour générer à la fois une page web (*jekyll*) et un PDF/EPUB (*pandoc*), **les chemins d'accès doivent être valides pour les deux environnement** (**serveur distant** où sera publié le site **et système local** où seront générés les PDFs/EPUBs).  
Cela implique donc de ne pas utiliser des chemins comme `/textes/la-guerre-sociale/misere-du-feminisme/img1.jpg`. Car, s'il est valide pour le serveur web et *jekyll*, il n'est pas valide pour *pandoc*  puisque cela revient à dire que l'image se trouve dans un dossier du système **local** qui s'appelerait `/textes/la-guerre-sociale/`.

# Textes qui posent problème

* *textes/la-guerre-sociale/misere-du-feminisme.md* : problème avec les images réglé avec liens symboliques comme décrit dans ["Problème des chemins d'accès aux images"](#problème-des-chemins-daccès-aux-images).
