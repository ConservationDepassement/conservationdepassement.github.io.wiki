Génère récursivement les fichiers PDF correpondants aux fichiers MD trouvés grâce à `pandoc`.

Quelques règles pour que cela fonctionne bien:
* éviter les blocks HTML
* pas de caractères Unicode chelous (accents bizarres, etc.)
* [À TESTER] on peut prévoir une TOC dans les fichiers PDF en précisant `toc: true` dans le header YAML du MD?