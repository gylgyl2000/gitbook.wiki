[https://git-scm.com/book/fr/v2/D%C3%A9marrage-rapide-%C3%80-propos-de-la-gestion-de-version](https://git-scm.com/book/fr/v2/D%C3%A9marrage-rapide-%C3%80-propos-de-la-gestion-de-version)

# Les bases de Git

## Démarrer un dépôt Git

### Initialisation d’un dépôt Git dans un répertoire existant

`$ git init`


### Cloner un dépôt existant

`$ git clone https://github.com/libgit2/libgit2`

`$ git clone https://github.com/libgit2/libgit2 monlibgit2`


## Enregistrer des modifications dans le dépôt

### Vérifier l’état des fichiers

`$ git status`


### Placer de nouveaux fichiers sous suivi de version

`$ git add LISEZMOI`


### Ignorer des fichiers

Le fichier `.gitignore` :

`# pas de fichier .a`
`*.a`

`# mais suivre lib.a malgré la règle précédente`
`!lib.a`

`# ignorer uniquement le fichier TODO à la racine du projet`
`/TODO`

`# ignorer tous les fichiers dans le répertoire build`
`build/`

`# ignorer doc/notes.txt, mais pas doc/server/arch.txt`
`doc/*.txt`

`# ignorer tous les fichiers .txt sous le répertoire doc/`
`doc/**/*.txt`


### Valider vos modifications

`$ git commit -m "Story 182: Fix benchmarks for speed"`


### Effacer des fichiers

`$ rm PROJECTS.md`


### Déplacer des fichiers

`$ git mv nom_origine nom_cible`


## Visualiser l’historique des validations

`$ git log`

