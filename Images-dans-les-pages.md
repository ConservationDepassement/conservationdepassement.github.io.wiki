# Problème des chemins d'accès aux images

*(exemple avec __[textes/la-guerre-sociale/](https://github.com/ResponSySS/responsyss.github.io/tree/master/textes/la-guerre-sociale)__ et __[misere-du-feminisme.md](https://raw.githubusercontent.com/ResponSySS/responsyss.github.io/master/textes/la-guerre-sociale/misere-du-feminisme.md)__)*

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

`./img1.jpg` dans `_site/.../misere-du-feminisme/index.html` renvoie à `_site/.../misere-du-feminisme/img1.jpg` qui n'existe pas !  
*Jekyll* ne trouve donc pas les images et la page est incomplète lorsqu'on va consulter le site localement.

__Solution: faire des liens symboliques entre les fichiers du sous-dossier et le présent dossier__ : 
```bash
$ cd textes/la-guerre-sociale/
$ mv *jpg misere-du-feminisme/ 		# mettre les images dans le sous-dossier éponyme
$ ln -s misere-du-feminisme/* . 	# faire des liens dans le présent dossier
```


