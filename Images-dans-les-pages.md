# Problème des chemins d'accès aux images

*(exemple avec __[textes/la-guerre-sociale/](https://github.com/ResponSySS/responsyss.github.io/tree/master/textes/la-guerre-sociale)__ et __[misere-du-feminisme.md](https://raw.githubusercontent.com/ResponSySS/responsyss.github.io/master/textes/la-guerre-sociale/misere-du-feminisme.md)__)*

Lorsque le site est construit dans **_site/** (`$ bundle exec jekyll build`), *jekyll* convertit tous les liens en lien absolu. Aucun soucis à se faire à priori.  
Lorsque les pages sont hébergés sur le serveur local de *jekyll* (`$ bundle exec jekyll serve`), **les liens vers les images restent les mêmes dans la page *MD* et dans la page *HTML* alors que la page *HTML* est déplacé dans un sous-dossier** par rapport aux images.

(1) `textes/la-guerre-sociale/misere-du-feminisme.md`  
devient  
(2) `_site/textes/la-guerre-sociale/misere-du-feminisme/index.html`

Par conséquent, `./img1.jpg` dans `_site/.../misere-du-feminisme/index.html` renvoie à `_site/.../misere-du-feminisme/img1.jpg` qui n'existe pas !  
*Jekyll* ne trouve donc pas les images et la page est incomplète lorsqu'on va consulter le site localement.

## Solution

### Liens absolus ?

On ne peut pas utiliser des liens absolus car sinon ils deviendraient illisibles pour *pandoc* ; voir [*Générer les PDFs*](./Générer-les-PDFs).

### `ln -s`

Il faut donc :
* créer un sous-dossier éponyme à la page, comme *jekyll* le fait
* mettre les images de la page dans ce dossier
* créer des liens entre les images du dossier et 

__Solution: faire des liens symboliques entre les fichiers du sous-dossier et le présent dossier__ : 
```bash
$ cd textes/la-guerre-sociale/ ;
$ mkdir misere-du-feminisme 		# créer le sous-dossier éponyme
$ mv *jpg misere-du-feminisme/ 		# mettre les images dans le sous-dossier
$ ln -s misere-du-feminisme/* . 	# faire des liens dans le présent dossier
```

TODO: 	- pourquoi les liens doivent rester absolus
	- les liens deviennetn absolus avec jekyll build
