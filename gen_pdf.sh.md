Génère récursivement les fichiers PDF correpondants aux fichiers MD trouvés grâce à `pandoc`.

Quelques règles pour que cela fonctionne bien:
* éviter les blocks HTML
* pas de caractères Unicode chelous (accents bizarres, etc.)
* TABLE DES MATIÈRES:
    * peut être générer si `toc: true` (et `lang: fr`) sont précisées dans le header YAML du MD
    * *TODO: éditer la template de façon à pouvoir choisir la position de la TOC (à la fin?)*